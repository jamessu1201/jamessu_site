---
title: "cron 的 PATH 讓我的備份變成空檔,還有一次靜默失敗 6 週"
published: 2026-12-07
description: "手動跑備份腳本一切正常,交給 cron 就產出 0 bytes 的檔案。後來異地備份又因為雲端容量滿了,默默失敗了 6 週。兩件事的共同點:失敗的時候沒有人知道。"
tags: ["Homelab", "Proxmox", "cron", "備份", "踩坑"]
category: "Homelab"
---

家裡的 Proxmox 上跑著密碼管理、相簿、監控資料庫等好幾個服務,原本完全沒有備份。所以我把備份架了起來,分成三層:

- **Proxmox 內建的 vzdump**:每天凌晨把所有 LXC 打包備份到另一顆 HDD。
- **應用層 DB dump**:每天跑一支腳本,用 `pct exec` 進各個容器,dump 出密碼庫、相簿的 PostgreSQL、時序資料庫。
- **異地上雲**:再跑一支腳本,把 dump 和部分 vzdump 用 `age` 加密後傳到雲端。

後兩支腳本由 cron 排程。我在 shell 裡手動跑過一次,檔案大小正常、雲端也收到了,就放心交給排程。

## 症狀:手動跑沒事,排程跑就是空檔

隔天去看第一次排程的結果:

- DB dump 的輸出檔**全部是 0 bytes 或空的 gzip**。
- 異地備份整批失敗,`rc=1`,什麼都沒上傳。
- 同一時段 Proxmox 自己排的 vzdump 則完全正常。

腳本內容沒變,手動跑也確實成功過,差別只在「誰來跑」。

## 怎麼查

cron 跑出來的錯誤很直接:

```text
pct: command not found
```

`pct` 是 Proxmox 管理 LXC 的指令,放在 `/usr/sbin`。我登入用的互動 shell PATH 很完整,所以手動跑沒事;但 cron 預設的 PATH 只有:

```text
/usr/bin:/bin
```

不含 `/usr/sbin`,於是腳本裡每一個 `pct exec` 都找不到指令。

vzdump 沒事,是因為它是 Proxmox 自己的 pvescheduler 在跑,環境跟 cron 不同。

## 為什麼是空檔,而不是「沒有檔案」

DB dump 的寫法大致是這樣:

```bash
pct exec <CTID> -- docker exec <容器> pg_dump ... | gzip > "$OUT"
```

shell 處理這行時,**會先開好 `> "$OUT"` 這個輸出檔,再去執行指令**。所以就算 `pct` 根本找不到,輸出檔也已經建立並被截成 0 bytes。結果就是資料夾裡每天都有「新的備份檔」,檔名、日期都對,只是裡面是空的。

如果只看「今天有沒有產生檔案」,會以為一切正常。

## 解法:腳本裡自己設 PATH

兩支腳本都在開頭明確設定 PATH,不依賴呼叫者的環境:

```bash
#!/bin/bash
set -uo pipefail
export PATH=/usr/sbin:/usr/bin:/sbin:/bin
```

驗證的時候也不能再用互動 shell,要模擬 cron 那種精簡的環境:

```bash
env -i PATH=/usr/bin:/bin /usr/local/bin/<備份腳本>.sh
echo $?
```

改完之後 `rc=0`,雲端上的檔案也恢復成正常的大小。

## 第二次:雲端滿了,6 週沒人發現

PATH 修好之後,備份穩定跑了好幾個月。直到 12 月初才發現,**異地上雲已經斷了 6 週**。

原因是我用的 OneDrive 方案停了,容量變得不夠。從那天起,異地備份和相簿的雲端同步兩條都失敗,錯誤是:

```text
quotaLimitReached
```

本機的備份一直都在,只是沒有異地副本。跟上次一樣,腳本失敗了,但**沒有任何東西告訴我它失敗了**。

### 換到 Google Drive

我改用 Google Drive,rclone 新增一個 drive remote,把兩支腳本的目的地換過去。OneDrive 上的舊資料先保留不動。

一開始用 rclone 內建的共用 OAuth client,小的 DB dump 傳得過去,但 573MB 的 vzdump 撞到:

```text
RATE_LIMIT_EXCEEDED
```

共用 client 的額度是大家一起用的,很容易被擠爆。後來我在 Google Cloud 建了自己的專案和 Desktop app 類型的 OAuth client,用它重新授權,異地備份就一次全部成功,傳上去的檔案大小也對得上。

### 相簿改成加密上傳

DB dump 和 vzdump 本來就先用 `age` 加密才上傳,但相簿的同步是明文鏡像。既然換了雲端,我順便把它改成 rclone 的 **crypt** remote:檔名和目錄名也一起加密,雲端上只看得到亂碼。

```ini
# rclone.conf(示意)
[gdrive-crypt]
type = crypt
remote = gdrive:<加密資料夾>
filename_encryption = standard
directory_name_encryption = true
```

上線前先拿 3 個檔案測試:雲端檔名是亂碼、`cryptcheck` 沒有差異、下載回來解密後 md5 一致。確認沒問題,才把原本的明文副本刪掉。

全量上傳結束後,再跑一次完整比對:

```bash
rclone cryptcheck <本機相簿路徑> gdrive-crypt:<路徑> --one-way
```

`cryptcheck` 會用加密後的雜湊比對,不用把整個相簿下載回來就能確認內容一致。

實際跑完的結果:**64,442 個檔案完全一致**,內容不同和讀取錯誤都是 0。另外有 6 個檔案「雲端缺少」,查了一下全是全量上傳開始之後才新增的照片和資料庫備份,隔天晚上的排程就補上了。比對要把整個相簿從硬碟讀一遍,跑了大約 3 個半小時。

## 最重要的修正:失敗要會叫

這兩次問題的根本都不是技術細節,而是**失敗是安靜的**。所以這次把通知補上:

我寫了一個小指令 `homelab-notify`,會推一則手機通知。cron 裡的每一條排程都改成失敗就呼叫它:

```text
# /etc/cron.d/<備份排程>
0 2 * * * root /usr/local/bin/<備份腳本>.sh || /usr/local/bin/homelab-notify "<標題>" "<內容>" high
```

相簿同步是 systemd 的 timer,就用 `OnFailure=` 掛一個通知服務,失敗時把 journal 最後 5 行一起推出來:

```ini
# <服務>.service.d/onfailure.conf(示意)
[Unit]
OnFailure=notify-failure@%n.service
```

三條都實際觸發過一次失敗,確認通知真的會到。目前還沒接上的是 Proxmox vzdump 本身的失敗通知,之後再處理。

## 學到的事

1. **cron 的 PATH 很短。** 會用到 `pct`、`vzdump` 這類 `/usr/sbin` 工具的腳本,一律在腳本裡自己 `export PATH`。
2. **手動測試成功不代表排程會成功。** 驗證要用 `env -i` 模擬精簡環境,不要用自己的互動 shell。
3. **`> file` 會在指令執行前就建立檔案。** 「有產生備份檔」不等於「備份成功」,要檢查大小或內容。
4. **雲端容量滿也是一種靜默失敗。** 本機備份還在,很容易覺得沒事。
5. **用 rclone 搭配 Google Drive 時,建議建自己的 OAuth client**,共用的很容易撞到額度限制。
6. **每一條排程都要有失敗通知。** 這比任何單一 bug 的修法都重要。
