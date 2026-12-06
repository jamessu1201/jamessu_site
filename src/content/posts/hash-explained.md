---
title: "密碼怎麼存才安全"
published: 2026-05-12
description: "從 MD5 到 Argon2id,把該不該用、為什麼、怎麼用一次說清楚。附可以直接在瀏覽器裡試的 Hash Demo。"
tags: ["資安", "密碼", "Argon2", "筆記"]
category: "筆記"
---

> 從 MD5 到 Argon2id,把該不該用、為什麼、怎麼用一次說清楚。

你是工程師,要做一個會員系統。使用者註冊時輸入了密碼。你資料庫該存什麼?

「明文存進去」當然不行 — 資料庫一被偷,所有使用者密碼直接暴露,而且因為很多人在不同網站重複用密碼,你的失誤會連帶讓他們的銀行 / Gmail / 公司帳號全部淪陷。

那「先 hash 一下」呢?「我大學課本教過,SHA-256 嘛,單向不可逆。」 ← 這個直覺對了一半。下面我們一步一步看哪裡對、哪裡錯,怎麼才是 2026 年該用的做法。

> 想邊讀邊試:[Hash Demo 互動頁](/tools/hash/) 同時跑這篇文章提到的所有算法,純前端,輸入的密碼不會送出。

## 為什麼 SHA-256 不夠

SHA-256 本身沒問題 — 它在「檔案完整性檢查」、「Bitcoin」、「TLS 憑證」這些用途都很合適。但「存密碼」這個情境,SHA-256 有兩個致命缺陷。

### 缺陷 1:速度太快

在現代瀏覽器計算 SHA-256 通常 **不到 1 毫秒**。聽起來很棒對吧?但這對攻擊者也一樣快。一張 RTX 4090 顯卡每秒可以計算 **約 200 億次 SHA-256**。意思是攻擊者拿到你的資料庫,可以:

- 把所有 8 字以下的英數密碼 brute force 試一遍 — 幾小時內完成
- 對照「常見密碼字典」(rockyou.txt 約 1400 萬個常見密碼)— 幾秒內完成

### 缺陷 2:Rainbow Table

如果所有人的密碼都用同一個 SHA-256 算,那「`password123` 的 SHA-256 是什麼」這件事 **全世界都一樣**。攻擊者可以預先計算幾百萬個常見密碼的 SHA-256,做成查表 — 拿到你資料庫之後直接 lookup,連算都不用算。這就是 rainbow table。

## Salt:解決一半的問題

Salt 是給每個使用者加一段隨機字串,跟密碼一起 hash。同樣密碼 `password123`,Alice 的 salt 是 `x7f2`,Bob 的 salt 是 `k9m1`:

- `SHA-256("password123x7f2")` = Alice 的 hash
- `SHA-256("password123k9m1")` = Bob 的 hash

Salt 公開存在資料庫(明文)裡也沒關係 — 它的用途不是保密,是 **讓 rainbow table 失效**。攻擊者就算有預先算好的 SHA-256 表,也對不上加了 salt 的 hash。

但缺陷 1(速度)還在。即使每個使用者 salt 不同,攻擊者拿到資料庫後針對 **單一帳號** 暴力破解 — 只要算 200 億次/秒,8 位密碼還是幾小時搞定。

## 真正的解法:故意設計很慢

核心觀念翻轉:hash 速度太快是缺點,那就 **故意設計慢的 hash**。

讓單次 hash 花 100ms,使用者登入感覺不到(等個 0.1 秒沒差),但攻擊者要試 1 億個密碼,單線程就要將近 **4 個月**(本來不到一秒)— 這就是慢 hash 的設計哲學。

主要的 3 個慢 hash 函數:

- **bcrypt**(1999) — 老牌穩定,內建 salt,可調 cost factor。OWASP 仍接受,但有點老
- **scrypt**(2009) — 加上「memory hard」概念(下面解釋),比 bcrypt 抗 GPU
- **Argon2**(2015) — 2015 Password Hashing Competition 冠軍,目前最強

## 為什麼 Argon2 是 2026 首選

bcrypt 的弱點是只「慢」,但 GPU/ASIC 可以平行算很多 bcrypt — 你慢攻擊者可以開 1000 個並行也慢不了多少。

Argon2 多了 **memory hard** 設計:它要求每次 hash 必須佔用一塊 RAM(例如 64 MB),且記憶體存取要照特定順序。GPU 雖然算得快,但每個 thread 都要 64 MB RAM — 一張顯卡 24 GB,最多並行約 370 個,原本能同時跑上萬個 thread 的優勢就被記憶體卡住了。

到 [Hash Demo](/tools/hash/) 把 Argon2 的 memory 拉到 256 MB,瀏覽器會卡一下 — 那個「卡」的代價,攻擊者也會卡,而且攻擊者要試幾億次,你只會試一次。

Argon2 有三個變種(Argon2d、Argon2i、Argon2id),其中 **Argon2id** 是 OWASP / RFC 9106 推薦的版本,混合了前兩者的優點。

## 實務上要怎麼做

如果你在寫新系統,2026 的標準答案是:

1. 用你語言的 **Argon2id** 函式庫(Python 用 `argon2-cffi`、Go 用 `golang.org/x/crypto/argon2`、Node 用 `argon2`、Rust 用 `argon2` crate)
2. OWASP 2024+ 推薦參數:`iterations=2, memory=19 MiB, parallelism=1` 起跳,有資源的話 `iterations=3, memory=64 MiB`(就是 demo 預設)
3. 讓函式庫處理 salt 隨機生成 — 不要自己寫
4. 儲存格式用 PHC string format(`$argon2id$v=19$m=65536,t=3,p=1$...`),參數跟 hash 都在裡面 — 之後升級參數方便

如果你維護的是 **既有系統用 bcrypt**,沒必要急著換 — bcrypt 仍然安全。但每次有使用者登入時,可以順手檢查 cost factor,太低就重新 hash 一次(這時候你有明文密碼,趁機升級)。

## 最後的提醒

不要自己「組合」hash 函數(例如 SHA-256 跑 1000 遍代替 bcrypt)。看似聰明,實際上你重新發明的東西已經被密碼學家研究過、找出弱點過、改良過 20 年。**用既有的、被審計過的函式庫**。

同樣道理,別自己刻 Argon2 — 用 OS 的密碼學函式庫或經過驗證的開源實作。Hash 是密碼學最容易踩雷的領域之一,實作有 timing attack、memory side-channel 等細節,業餘寫的版本基本都不安全。

回到開頭那個會員系統 — 結論:存 **Argon2id 的 PHC string**,使用者登入時用同函式庫的 verify 函數比對,參數寫死在程式裡,定期升級。完。
