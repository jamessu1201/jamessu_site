---
title: "GitOps 自動部署的三個坑:自我更新的腳本、單檔 bind mount、開機順序"
published: 2026-10-12
updated: 2026-12-05
description: "實驗室的機器靠 cron 定期 git pull 再跑更新腳本來部署。這套做法很省事,但踩了三種坑,最後的解法都一樣:不要看 git 歷史,要比對現在的狀態。"
tags: ["Lab", "Docker", "GitOps", "踩坑"]
category: "Infra"
---

實驗室 8 台機器的設定都放在一個 git repo 裡。每台機器有一個 cron,定期去 pull,再跑一支更新腳本:更新 agent、重建有變動的容器、修補設定。我只要 push,幾分鐘內全部機器就會跟上。

這套 pull 式的部署用了大半年,大部分時間很順。但有三類問題反覆出現,而且都屬於「壞了但沒有報錯」那種。

## 坑一:腳本會在同一次 pull 裡把自己換掉

更新腳本裡有些段落的觸發邏輯,大致是這個樣子:

```bash
OLD_HEAD=$(git rev-parse HEAD)
git pull
NEW_HEAD=$(git rev-parse HEAD)
if git diff --name-only "$OLD_HEAD" "$NEW_HEAD" | grep -q '^searxng/'; then
    docker compose up -d --force-recreate
fi
```

看起來很合理:這次 pull 有動到某個目錄,就重建對應的容器。

問題在於,**更新腳本本身也在這個 repo 裡**。cron 啟動的是 pull 之前就載入的舊版腳本,pull 是在它執行的過程中發生的。所以:

1. 第一輪:pull 拉到新的設定和新的腳本,diff 看得到變動,但**執行中的是舊腳本**,裡面沒有新的觸發邏輯。
2. 第二輪:新腳本終於上場,但這次 `OLD_HEAD == NEW_HEAD`,diff 是空的。

新邏輯等的觸發條件永遠不會出現。實際踩到的是:我改了 SearXNG 的設定檔,同時在腳本裡加了「設定有變就重建」的段落,結果容器一直沒重建。

另一個相關的現象是:**改更新腳本本身,要跑兩輪 cron 才會生效**。第一輪只是把新版拉下來,第二輪才執行新邏輯。改它讀取的檔案(agent、設定檔、compose 檔)則一輪就生效。

還有一種變動根本不會出現在 diff 裡:secret。密碼是在機器上生成的,不進 git,換了密碼 diff 也是空的。

## 坑二:docker 單檔 bind mount

我們有好幾個服務是把單一檔案 bind mount 進容器的。這裡踩了三種不同的坑。

**目標不存在時,docker 會建一個 root 的目錄。** 如果 compose 啟動時 host 上那個檔案還不存在,docker 不會報錯,而是替你建一個**同名的目錄**,owner 是 root。之後真正要寫那個檔案的程式就寫不進去了。我在部署 log gateway 的 htpasswd 時就遇到:secret 晚了一步生成,結果變成一個目錄,認證全壞。

所以建檔的步驟一定要排在 `docker compose up` 之前。但光排順序不夠,因為坑一會讓順序失效(新的建檔步驟在第一輪根本沒跑)。要寫成**看狀態的修復**:是空目錄就 `rmdir`,owner 不對就 `chown`,每一輪都檢查一次。

**目標從目錄變成檔案之後,`docker restart` 會無聲失敗。** 容器裡的 mountpoint 已經是目錄了,runc 回 `not a directory`。要用:

```bash
docker compose up -d --force-recreate --no-deps <service>
```

十月我把 audit log 搬到新路徑時,這兩個坑一次踩齊。

**git pull 換檔會換 inode。** Prometheus 的設定檔也是單檔 bind mount。git 更新檔案的方式是寫新檔再 rename,inode 變了,容器裡看到的還是舊的那個。連 Prometheus 的 `/-/reload` 都救不了,因為它重讀的還是舊 inode。要 restart 容器重新綁定。相對地,用**目錄** mount 的部分(targets、dashboards)新增檔案會立刻看得到。

## 坑三:docker 比 tailscaled 早起

我們的 log gateway 只綁在 bastion 的 Tailscale IP 上,不對其他介面開。

十二月初 bastion 重開機。docker 比 tailscaled 先起來,那時 Tailscale IP 還不存在,gateway 綁 port 失敗,容器變成 `Exited (128)`,網路也被拆掉。`restart: unless-stopped` 對這種情況不會重試,事後手動 `docker start` 也救不回來。

結果是 worker 節點的 log 斷了大約 8 個小時。

## 共同的解法:冪等的狀態比對

這三個坑的根源都一樣:**觸發條件綁在「發生了什麼事件」上**(這次 pull 改了什麼、容器有沒有啟動過),而事件會錯過、會被吃掉。

改成每一輪都比對「現在的狀態」跟「應該的狀態」,不一致就修:

- **設定檔**:比對「容器內的設定檔」和「repo 裡的」,內容不同就 force-recreate。跟 commit 歷史無關。
- **env / secret**:判斷容器是否過期時,設定檔和 env 都要比。`env_file` 只在容器建立時讀一次,換了密碼但設定沒變,容器永遠不會重建,就一直 401。
- **bind mount 目標**:每輪檢查是不是檔案、owner 對不對。
- **綁定位址**:每輪看 `docker port`,綁的位址不是 Tailscale IP 就只重建那個容器。

這樣寫的好處是**下一輪一定收斂**。不管上一輪是舊腳本、還是機器剛重開、還是有人手動動過,只要現狀不對就會被拉回來。

## 學到的事

1. **pull 式部署的腳本會更新自己。** 用 git diff 當觸發條件,新加的邏輯會永遠等不到觸發。
2. **改更新腳本本身要跑兩輪才生效**,改它讀的檔案只要一輪。
3. **單檔 bind mount 的來源要先存在**,否則 docker 會建一個 root 的目錄;目錄改回檔案後要 force-recreate,restart 會無聲失敗。
4. **git pull 會換 inode**,單檔 mount 的設定要重啟容器才吃得到。能用目錄 mount 就用目錄。
5. **綁特定 IP 的容器要考慮開機順序。** `unless-stopped` 不會幫你重試綁 port 失敗。
6. **自動修復寫成「比對現況」而不是「回應事件」**,才會在任何起點都收斂。
