---
title: "路由器 DNS 讓 Cloudflare Tunnel 一重啟就 530"
published: 2026-12-05
description: "同一個 DNS 問題踩了兩次:一次是升級 cloudflared,一次是主機重開機。真正的兇手是路由器,第二次則是 DHCP 偷偷把設定改回去。"
tags: ["Homelab", "Cloudflare Tunnel", "DNS", "踩坑"]
category: "Homelab"
---

我的網站跑在家裡的 Proxmox 上,對外靠一台 LXC 裡的 `cloudflared` 建 Cloudflare Tunnel。這個架構穩定跑了好幾個月,直到某天我只是升級了 `cloudflared`,整個網站就開始回 **530(Error 1033)**。

更麻煩的是,同一個問題在一個多月後又發生一次,而且掛了 9 個小時才被發現。

## 第一次:升級 cloudflared 後全站 530

升級完重啟服務,公開網址全部變成 530。log 裡反覆出現兩句:

```text
there are no free edge addresses left to resolve to
Failed to initialize DNS local resolver
```

直覺是新版有 bug,所以先降回舊版。**結果一樣連不上**,代表不是版本問題。

既然訊息在講「解析不到 edge 位址」,就直接比較兩個 DNS 的回答:

```bash
dig @<路由器 IP> region1.v2.argotunnel.com A
dig @1.1.1.1      region1.v2.argotunnel.com A
```

1.1.1.1 正常回了一串 A 記錄,**路由器卻回了 malformed packet**。再多試幾個網域後發現,路由器平常解析一般網域都沒事,只有遇到「一次回很多筆 A 記錄」的回應才會出錯,而 Cloudflare 的 tunnel edge 正好就是這種。

那為什麼之前好好的?因為舊的 `cloudflared` 程序是很久以前啟動的,當時連線早就建好了,之後不需要再解析。**長連線服務的 DNS 問題,要等到重啟那一刻才會暴露。**

修法很簡單:在 Proxmox 把這台 LXC 的 DNS 改成公共 DNS。

```bash
pct set <CTID> --nameserver "1.1.1.1 8.8.8.8"
```

要注意的是,**對運行中的 CT,`pct set` 不會立刻改掉容器裡的 `/etc/resolv.conf`**,要嘛重開 CT,要嘛手動寫一次。改完重啟 `cloudflared`,網站馬上恢復。

既然確定路由器 DNS 會靜默地壞掉特定回應,我就把主機和所有 CT 都改成不經過路由器解析。

## 第二次:重開機後又 530,而且掛了 9 小時

一個多月後,我為了裝顯示卡把主機重開。開機後確認所有容器都起來了,就去忙別的事。

隔天凌晨才發現網站從重開機那刻起就一直是 530。`cloudflared` 已經自動重啟了 **1,600 多次**,每次都連不上 edge。

檢查容器裡的 `/etc/resolv.conf`,內容又變回了路由器:

```text
nameserver <路由器 IP>
nameserver <路由器 IP>
```

但 `pct config` 裡明明還是 `1.1.1.1 8.8.8.8`。

原因是這台 LXC 是全部容器裡**唯一用 DHCP 拿 IP 的**。容器裡跑著 `dhclient`,它每次開機或續租時,都會用 DHCP 伺服器(也就是路由器)給的 DNS 覆寫 `resolv.conf`,把 Proxmox 寫進去的設定蓋掉。其他固定 IP 的容器都沒事,所以上次全面檢查時沒發現。

這次的 log 也不太一樣:DNS 預檢顯示「解析成功」,但拿到的位址一個都連不上,log 裡全是去連 IPv6 edge 失敗(`network is unreachable`),而這台根本沒有 IPv6 路由。解析「有結果」不代表結果是對的。

根治的方法是告訴 `dhclient` 不要理會 DHCP 給的 DNS:

```bash
# /etc/dhcp/dhclient.conf
supersede domain-name-servers 1.1.1.1, 8.8.8.8;
```

改完寫回 `resolv.conf`、重啟 `cloudflared`,再把整台 CT 重開一次驗證:`resolv.conf` 維持 1.1.1.1,`cloudflared` 一次就連上。

## 為什麼掛了 9 小時沒人發現

其實有通知。我有寫一個開機 10 分鐘後跑的健康檢查,它確實偵測到「cloudflared 沒在跑、三個公開網址回 530」,也推了一則高優先度的手機通知。

問題出在它**只在開機後跑一次**。那則通知沒被注意到,就再也沒有後續提醒。而且之前幾次它都在報同一個已知的小問題,標題長得很像,很容易被當成同一則略過。

所以我又補了一個每 10 分鐘的公開網址監控:

- 連續兩次失敗才通知,避免短暫的抖動造成誤報。
- 恢復時再通知一次,並附上中斷了多久。
- 通知同時發到手機推播和 Discord。

## 學到的事

1. **長連線服務的 DNS 問題會潛伏到重啟才爆。** 升級或重開 `cloudflared` 之前,先確認它用的 DNS 是對的。
2. **出現 DNS 相關錯誤時,先用 `dig` 對比不同 DNS 的回答**,不要先懷疑版本。
3. **Proxmox 的 nameserver 設定擋不住容器裡的 DHCP client。** 用 DHCP 的 CT 要在 `dhclient.conf` 用 `supersede` 鎖住 DNS。
4. **重開機後不要只看服務有沒有起來,要實際打一次公開網址。**
5. **一次性的通知不夠。** 持續性的故障需要持續性的監控,而且要有「恢復」通知,才知道問題真的解決了。
