---
title: "網站部署靜默壞了 5 週:git 檔案權限與 systemd 203/EXEC"
published: 2026-06-28
updated: 2026-12-07
description: "push 了五週的改動全都沒上線,我卻完全沒發現。兇手是一個 git 記成 644 的部署腳本。順便記錄後來怎麼把每次重建時的 30 秒 404 也一起修掉。"
tags: ["Homelab", "systemd", "Git", "部署", "踩坑"]
category: "Homelab"
---

這個網站是 Astro 產生的靜態站,放在家裡 Proxmox 的一台 LXC 上,由 Caddy 提供。部署流程很單純:systemd timer 每 5 分鐘跑一次 `deploy.sh`,從 Notion 同步文章、重新 build。

有一天我在網站上找不到前幾週加的一張卡片,往回查才發現:**部署已經靜默失敗了整整 5 週**。這段期間寫的文章、改的頁面,全都沒有上線。

## 症狀:沒有任何錯誤,只是什麼都沒變

網站一直能正常打開,只是內容停在 5 週前。沒有 404,沒有錯誤頁,看起來一切正常。

查 systemd 的紀錄才看到端倪:

```bash
journalctl -u jamessu-site-deploy.service -n 20
```

每 5 分鐘一次,整整 5 週,全部都是:

```text
status=203/EXEC
```

## 203/EXEC 是什麼

`203/EXEC` 的意思是 **systemd 連執行檔都啟動不了**,跟腳本的內容完全無關,根本還沒跑到第一行。常見原因是路徑錯誤、沒有執行權限,或 shebang 有問題。

我的 unit 是這樣寫的:

```ini
ExecStart=/srv/jamessu_site/scripts/deploy.sh
```

直接執行腳本,所以它必須有執行權限(`+x`)。檢查之後發現它真的沒有。

## 為什麼權限會不見

關鍵在 git 怎麼記錄這個檔案:

```bash
git ls-files -s scripts/deploy.sh
# 100644 ... scripts/deploy.sh
```

`100644` 代表 git 認為它是一般檔案,**沒有執行權限**。我在 Windows 上開發,這個檔案從一開始就是以 644 進入 git 的。部署機上原本手動 `chmod +x` 過,所以一直能跑;直到某次 `git pull` 或 checkout 更新了這個檔案,權限就被 git 的紀錄打回 644。

所以就算現在 `chmod +x`,下次 git 更新這個檔案時還是會被打回去,治標不治本。

## 根治:不依賴檔案權限

最穩的做法是讓 systemd 明確用 bash 去執行它,這樣檔案有沒有 `+x` 都無所謂:

```ini
ExecStart=/bin/bash /srv/jamessu_site/scripts/deploy.sh
```

如果還想修正 git 端的紀錄,可以在開發機上:

```bash
git update-index --chmod=+x scripts/deploy.sh
```

修好之後,我順便把部署改成 pull-based:`deploy.sh` 一開始先 `git fetch`,有新 commit 就 `git reset --hard origin/main`。之後只要 push 到 GitHub,5 分鐘內就會自動上線,不用再進主機手動 pull。

## 後續:每次重建都會 404 三十秒

部署恢復正常之後,我又發現另一個問題:網站每 5 分鐘重建一次,而每次重建期間,首頁會**回 404 大約 30 秒**。

原因是 build 前會先清空 `dist/`(Astro 不會自己清掉已刪除文章的舊產物),而 Caddy 直接 serve `dist/`。清空到 build 完成之間,網站就是空的。換算下來,大約有 10% 的時間網站是掛的。

解法是**原子切換**:Caddy 不再直接 serve `dist/`,改成 serve 一個 symlink,build 完才一次切換過去。

```bash
# build 完成後
REL="$ROOT/.releases/$(date +%Y%m%d-%H%M%S)"
cp -al "$ROOT/dist" "$REL"                    # hard link,不多佔空間
ln -sfn "$REL" "$ROOT/.live.tmp"
mv -Tf "$ROOT/.live.tmp" "$ROOT/live"         # rename 是原子操作
ls -1d "$ROOT/.releases"/*/ | sort | head -n -3 | xargs -r rm -rf   # 只留 3 版
```

```text
# Caddyfile
root * /srv/jamessu_site/live
```

幾個細節:

- **`cp -al` 用 hard link 複製**,幾乎不花時間也不佔空間。下次 build 清掉 `dist/` 時,已發布的 release 不受影響。
- **`mv -T` 換 symlink 是原子操作**,Caddy 在任何時刻看到的要嘛是舊版、要嘛是新版,不會看到一半。
- **build 失敗時,腳本會在切換前就因為 `set -e` 結束**,線上維持上一版。以前 build 失敗的話,網站會因為 `dist/` 被清空而整個掛掉。

改完之後,我在重建期間每 0.5 秒打一次首頁,90 次全部回 200。

## 學到的事

1. **「線上沒更新」先看 `journalctl`**,不要先懷疑快取。
2. **`203/EXEC` 跟腳本內容無關**,是 systemd 根本起不來,先查路徑和權限。
3. **在 Windows 開發、在 Linux 部署,要特別注意 git 記錄的檔案權限。** 用 `ExecStart=/bin/bash script.sh` 可以完全避開這個問題。
4. **靜默失敗最可怕。** 部署失敗應該要主動通知,而不是等自己發現內容不對。
5. **靜態站也需要原子部署。** 先 build 到別處,再一次切換。
