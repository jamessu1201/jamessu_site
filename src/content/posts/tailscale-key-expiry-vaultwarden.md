---
title: "Bitwarden 讀得到卻存不進去:Tailscale key 180 天過期"
published: 2026-12-07
description: "密碼都看得到,一按儲存就跳 Failed to fetch。看起來像 client 或網路的問題,其實是伺服器那台機器的 Tailscale 身分過期,整台從 tailnet 消失了。"
tags: ["Homelab", "Tailscale", "Vaultwarden", "踩坑"]
category: "Homelab"
---

我的密碼管理是自架的 Vaultwarden,手機和電腦用官方的 Bitwarden client 連過去。它只對 Tailscale 內網開放:Vaultwarden 的 docker port 只綁在 `localhost`,對外完全靠那台 LXC 上的 `tailscale serve` 把 HTTPS 443 轉到本機的 Vaultwarden。

某天我要新增一筆密碼,按下儲存,跳出:

```text
Failed to fetch
```

## 症狀:讀得到,寫不進去

奇怪的是,**既有的密碼都還看得到**。只有新增和修改會失敗。

這個組合很容易誤導人。「讀得到」讓我第一時間覺得伺服器是好的,問題應該在 client 或這台電腦的網路。

但其實 Bitwarden client 會在本機快取整個密碼庫。讀取根本不需要連到伺服器,只有寫入才需要。所以「讀得到」什麼都證明不了。

## 怎麼查

先確認 Vaultwarden 本身:容器是 healthy 的,服務在跑。

接著從桌機直接用瀏覽器打 Vaultwarden 的網址,**逾時**。

既然服務是好的、但從外面連不到,問題就在中間那層 Tailscale。從桌機 ping 那台機器:

```bash
tailscale ping <機器名稱>
```

回的是:

```text
peer's node key has expired
```

再到那台 LXC 裡看:

```bash
tailscale status
```

狀態是 `Logged out`。順便看 `tailscale serve status`,顯示 `No serve config`,轉發設定也跟著不見了。

## 原因:node key 預設 180 天過期

Tailscale 的每台機器有一把 node key,**預設 180 天就會過期**。過期之後,這台機器就被登出 tailnet,其他裝置都連不到它,但機器本身和上面的服務完全正常。

我這台在我發現問題的 3 天前就已經過期了。

這其實在幾天前實驗室那邊就遇過:三台機器同一天斷線,看起來像網路或電源問題,查下去才發現它們是同一天加入 tailnet 的,所以 180 天後同一天一起過期。那次還注意到一點:**`tailscale status` 不會把過期的節點標成 offline**,只看它很容易誤判,要用 `tailscale ping` 才看得出來。

## 解法:重新登入,但不要砍掉 login 程序

修法是在那台機器上重新跑 `tailscale login`,它會印出一個授權網址,用瀏覽器打開授權即可。

我第一次是這樣做的:

```bash
timeout 15 tailscale login
```

想說拿到網址就好,不用讓它一直卡著。結果網址拿到了、也授權了,**機器卻還是沒登入**。

原因是 `tailscale login` 這個 CLI 程序要一直等著,直到你在瀏覽器完成授權。用 `timeout` 拿完網址就把它砍掉,授權完成時已經沒有人在等,登入就不會生效。

正確做法是讓它在背景持續等待,把輸出寫到檔案裡,再去檔案拿網址:

```bash
nohup tailscale login --timeout=10m > /tmp/tslogin.log 2>&1 &
cat /tmp/tslogin.log   # 拿授權網址
```

如果是從 Proxmox host 操作,就包在 `pct exec` 裡:

```bash
pct exec <CTID> -- sh -c "nohup tailscale login --timeout=10m > /tmp/tslogin.log 2>&1 &"
```

授權完成後,`tailscale serve` 的設定**自己回來了**,不用重新設定。Bitwarden 也馬上可以儲存了。

另一個做法是在機器上跑 `tailscale up --force-reauth` 重新授權,效果一樣。

## 根治:關掉 key expiry

重新登入只是把時鐘重設,180 天後還會再來一次。對伺服器這種不會換人用、也不會隨身帶出門的機器,直接在 Tailscale admin console 裡對它選 **Disable key expiry** 就好。

## 學到的事

1. **「讀得到」不代表伺服器連得到。** 有本機快取的 client,要測寫入才知道連線是否正常。
2. **透過 Tailscale 存取的服務突然全部連不到,先查該節點的 Tailscale 狀態**,再懷疑服務本身。
3. **`tailscale status` 不一定會標出過期的節點**,用 `tailscale ping` 看有沒有 `node key has expired`。
4. **`tailscale login` 要讓它一直等到授權完成。** 不要用 `timeout` 砍掉它,改用 `nohup` 丟到背景。
5. **伺服器類的機器都應該關掉 key expiry。** 同一天加入的機器,會在同一天一起斷線。
