---
title: "容器 DNS 全死:resolv.conf 被寫死成 127.0.0.53"
published: 2026-12-07
description: "機器重開之後,一個模型服務的容器開始無限重啟,兩萬多次、三天都沒人發現。原因是容器建立時 docker 把主機的 DNS stub 位址烙了進去,而且 restart 修不好。"
tags: ["Lab", "Docker", "DNS", "踩坑"]
category: "Infra"
---

實驗室有一台 worker 節點跑著一個小的多模態模型,用 vLLM 起在 docker 容器裡。今年七月,這個容器在背景 crash 了兩萬多次,持續三天,沒有人發現。八月又發生一次,RestartCount 衝到 36050。

兩次的原因一樣:容器裡的 DNS 全死了。

## 症狀

容器 log 裡反覆出現:

```text
[Errno -3] Temporary failure in name resolution
```

服務一碰到需要解析網域的地方就失敗退出,docker 依 restart policy 再把它拉起來,然後再死一次。

## 先分辨:是網路壞,還是這個容器壞

第一步是確認主機本身的網路正常:

```bash
curl -I https://huggingface.co   # 主機上:200
```

主機正常,那就看容器裡的 DNS 設定:

```bash
docker exec <container> cat /etc/resolv.conf
```

```text
nameserver 127.0.0.53
```

就是它。`127.0.0.53` 是主機上 systemd-resolved 的 stub resolver 位址。在主機上這個位址有東西在聽,但在容器裡,`127.0.0.53` 是**容器自己的 loopback**,上面什麼都沒有,所有查詢都失敗。

為了確認不是 docker 網路本身的問題,在同一個網路開一個新容器對照:

```bash
docker run --rm --network <net> busybox nslookup huggingface.co
```

新容器正常解析,它的 `resolv.conf` 是 `127.0.0.11`(compose 的內建 DNS)或 bridge gateway。所以問題只在那個舊容器身上。

## 成因:docker 比 systemd-resolved 早起

docker 建立容器時,會幫容器產生一份 `resolv.conf`。在用 systemd-resolved 的主機上,它會去讀 `/run/systemd/resolve/resolv.conf`(真正的上游 DNS 清單)。

但如果**容器建立的當下**,這個檔案還沒就緒,docker 就退而求其次,直接複製主機的 `/etc/resolv.conf`,而那裡面寫的就是 stub 位址 `127.0.0.53`。這個值就這樣被烙進容器。

什麼時候會發生?開機時 docker 比 systemd-resolved 早起來,剛好在那個空窗建立容器。這兩次都是 unattended-upgrade 自動重開機之後觸發的。

## 修法:要重建,restart 沒用

一開始直覺是 `docker restart`。沒用。restart 不會重新產生 `resolv.conf`,容器還是帶著那份壞掉的設定。

要整個重建:

```bash
docker compose up -d --force-recreate
```

重建後的容器會重新產生 `resolv.conf`,這時 systemd-resolved 早就起好了,拿到的是正確的 DNS。

## 為什麼兩萬多次都沒人發現

我們每台機器都有 cron 定期跑更新腳本,裡面有一段是 `docker compose up -d`,本來應該有自癒的效果。

但 `docker compose up -d` 看到容器的狀態是 `running`,就判定沒事可做。crash loop 中的容器,大部分時間狀態也是 `running`,只是幾十秒後又死掉、再被拉起。從狀態欄看不出來。

真正的訊號是 `RestartCount`:

```bash
docker inspect --format '{{.State.RestartCount}}' <container>
```

**`status=running` 不等於健康。**

## 補上兩層防護

**第一層:cron 自癒看 RestartCount。** 更新腳本裡多加一個判斷:`RestartCount >= 3` 就 `docker compose up -d --force-recreate`。門檻設 3,是為了避開模型正常首次載入(大約 90 秒,這段期間 RestartCount 是 0)被誤判。這樣類似的 crash loop 會在 cron 一輪(大約 5 到 12 分鐘)內自己修好。

**第二層:主動告警。** 用 blackbox_exporter 去探模型服務的 `/health`,而不是看 Prometheus 的 `up`。因為這次的情況就是「機器 up、服務 crash loop」,機器層級的 `up` 抓不到。告警規則是 `probe_success < 1` 持續 **15 分鐘**才發 Discord 通知,刻意比第一層的自癒視窗長,只有自癒救不回來的才會吵人。

目前第一層只套在這台跑模型的機器上,其他 compose 服務還是舊的「看在不在」邏輯,是之後要補的地方。

## 學到的事

1. **容器 DNS 壞了,先 `cat /etc/resolv.conf`。** 看到 `127.0.0.53` 就是建立時烙進去的 stub 位址。
2. **用新容器對照**,分辨是網路壞還是單一容器壞。
3. **這種問題 restart 修不好,要 `--force-recreate`**,`resolv.conf` 只在建立時產生。
4. **開機順序會影響容器的設定。** 自動重開機(例如 unattended-upgrade)之後,值得檢查一次容器內的 DNS。
5. **`status=running` 不等於健康,要看 `RestartCount`。** 只看狀態的自癒邏輯,對 crash loop 完全無效。
6. **告警的延遲要比自癒的視窗長**,讓自動修得好的問題不要吵人。
