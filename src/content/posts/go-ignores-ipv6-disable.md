---
title: "為什麼 Go 程式無視你關掉的 IPv6"
published: 2026-12-07
description: "在沒有 IPv6 的 LXC 裡關掉 IPv6,Go 寫的程式還是照樣去連 IPv6 位址。GODEBUG 能救 Docker,卻救不了靜態編譯的 rclone。最後是在 DNS 層把 AAAA 記錄濾掉才解決。"
tags: ["Homelab", "Go", "DNS", "IPv6", "rclone", "踩坑"]
category: "Homelab"
---

我家的 Proxmox 和 LXC 都沒有 IPv6 路由。照理說,把 IPv6 關掉之後,程式就只會走 IPv4。大部分程式確實如此,但 Go 寫的程式不是。

這個問題我前後遇到兩次:一次是 LXC 裡的 Docker daemon,一次是用 rclone 把相簿備份到 OneDrive。

## 症狀

LXC 裡已經用 sysctl 關掉 IPv6,但 Docker daemon 還是會去連 AAAA 記錄的位址,錯誤訊息是:

```text
network is unreachable
cannot assign requested address
```

rclone 的狀況更糟,連 OneDrive 時**間歇性到幾乎必定失敗**:

```text
dial tcp [ipv6]:443: cannot assign requested address
```

可是用 `getent ahostsv4` 之類走系統解析的指令去查同一個網域,永遠只拿到 IPv4,很穩定。

## 原因:Go 有自己的 DNS resolver

一般 Linux 程式解析網域時,會呼叫 libc 的 `getaddrinfo()`。libc 會參考 `/etc/gai.conf`,而且在系統沒有 IPv6 時(`AI_ADDRCONFIG`)只回 IPv4。所以關掉 IPv6 對它們有效。

Go 為了跨平台和避免依賴 cgo,**內建了一套純 Go 的 DNS resolver**,不呼叫 libc。它只讀 `/etc/resolv.conf`,`gai.conf` 和 kernel 的 IPv6 設定都不管。DNS 回了 AAAA,它就拿去連。

會受影響的不只 Docker,Caddy、Prometheus、Tailscale 這類 Go 寫的服務在沒有 IPv6 路由的環境都可能中。

## 第一招:GODEBUG=netdns=cgo

Go 可以用環境變數強制改走 libc 的 resolver:

```bash
mkdir -p /etc/systemd/system/docker.service.d
cat > /etc/systemd/system/docker.service.d/godebug.conf <<'EOF'
[Service]
Environment="GODEBUG=netdns=cgo"
EOF
systemctl daemon-reload
systemctl restart docker
```

Docker daemon 這樣就好了。改走 libc 之後,系統層的 IPv6 設定才會生效。

## rclone:連這招都沒用

同樣的方法套到 rclone,**完全沒效果**。

原因是官方 `install.sh` 裝的 rclone 是靜態編譯的(`CGO_ENABLED=0`),binary 裡根本沒有 cgo resolver,`GODEBUG=netdns=cgo` 也無從切換。它只能用純 Go 的那套。

接下來我試了幾條路,都失敗了:

### 彎路一:`--bind`

rclone 有 `--bind` 參數可以指定來源位址。我試過綁具體的 IPv4 和 `0.0.0.0`,有改善但不可靠。DNS 偶爾整輪只回 AAAA 時,會變成:

```text
no suitable address found
```

### 彎路二:改裝 apt 版 rclone

Debian 套件庫的 rclone 是動態連結、有 cgo 的版本,確實會走 libc,讀取測試 10 次都成功。

但它是 v1.60,太舊了。對某些 OneDrive 帳號,連小檔案都會硬走 multipart upload session,然後回 `unauthenticated`。更難察覺的是,同一顆 binary 換個帳號又正常。所以這也不是好解法。

### 在 Proxmox host 上也一樣

後來我要在 Proxmox host 本身用 rclone,又遇到同一個問題,這次每個方法都測了 10 次:

| 方法 | 成功次數 |
| --- | --- |
| `--bind` | 1/10 |
| 不加 `--bind` | 6/10 |
| `--low-level-retries` | 1/10 |
| shell 層重試 | 5/10 |
| `resolv.conf` 加 `options no-aaaa` | 0/10 |

sysctl 關 IPv6 一樣沒用。`options no-aaaa` 只有 glibc 會讀,靜態 rclone 不理它。

## 最後的解法:在 DNS 層濾掉 AAAA

既然 rclone 一定會拿 DNS 回傳的 AAAA 去連,那就**讓 DNS 根本不要回 AAAA**。

在 LXC 裡跑一個本地的 dnsmasq,開啟 `filter-AAAA`,Debian 12 的 dnsmasq 有支援這個選項:

```bash
apt-get install -y dnsmasq dnsutils
cat > /etc/dnsmasq.d/noaaaa.conf <<'EOF'
no-resolv
server=<上游 DNS>
listen-address=127.0.0.1
bind-interfaces
filter-AAAA
EOF
systemctl enable --now dnsmasq
```

然後讓容器的 resolver 指向 `127.0.0.1`。Proxmox 會管理 LXC 的 `/etc/resolv.conf`,在容器裡手動改會被蓋掉,所以要從 host 設:

```bash
pct set <CTID> --nameserver "127.0.0.1 <備援 DNS>"
```

驗證:

```bash
dig +short AAAA graph.microsoft.com @127.0.0.1   # 應該沒有 IPv6 位址
for i in $(seq 1 10); do rclone lsd <remote>: >/dev/null && echo OK; done
```

10 次全部成功,上傳也正常。而且可以繼續用新版的靜態 rclone,不用為了 DNS 去降版。

在 Proxmox host 上,我不想為此裝 dnsmasq、也不想動 Proxmox 管的 `resolv.conf`,所以改成「借道」:host 端先加密,再把密文 pipe 進已經設好 `filter-AAAA` 的那台 LXC,由它的 rclone 上傳:

```bash
<加密指令> | pct exec <CTID> -- rclone rcat <remote>:<路徑>
```

資料不落地,host 的網路設定一行都不用改,測試也是 10/10。

## 附帶一個雷:備份檔別放在 `/etc/dnsmasq.d/`

後來我要改這台 dnsmasq 的上游 DNS,習慣性地在同一個資料夾留了一份 `.bak`。結果 dnsmasq 起不來:

```text
illegal repeated keyword
```

dnsmasq 會讀 `/etc/dnsmasq.d/` 裡的**所有檔案**,不管副檔名。`.bak` 裡的設定跟新檔重複,就直接報錯。把備份移到別的資料夾就好了。

## 學到的事

1. **Go 程式不走 libc 解析 DNS**,所以 `gai.conf` 和 kernel 的 IPv6 開關對它無效。
2. **有 cgo 的 Go 程式可以用 `GODEBUG=netdns=cgo` 改走 libc**,systemd 服務用 drop-in 設定。
3. **靜態編譯的 Go 程式連這招都沒用。** 先確認 binary 是不是靜態的,再決定要怎麼修。
4. **跟 resolver 硬碰不如在 DNS 層解決。** dnsmasq 的 `filter-AAAA` 對所有工具都有效。
5. **為了繞過問題去裝舊版套件,可能換來另一個更難查的 bug。**
6. **設定目錄裡不要放備份檔。** 很多服務會讀整個 `.d/` 目錄。
