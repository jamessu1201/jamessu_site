---
title: "OpenAI SDK 被 Cloudflare WAF 擋成 403,以及自架模型冷啟動的 503"
published: 2026-12-07
description: "從零重現 OWL 論文的 Workforce 多智能體架構時,第一個卡住的不是 agent 邏輯,而是連線:SDK 的預設 User-Agent 被 WAF 擋下,模型端點冷啟動又會回 503。順便記下這次重現的幾個設計決定。"
tags: ["LLM", "Multi-Agent", "OpenAI SDK", "Cloudflare", "踩坑"]
category: "LLM"
---

最近我從零手刻了 OWL 論文(arXiv:2505.23885,NeurIPS 2025)裡的 **Workforce** 多智能體架構,不用 LangChain 或 CAMEL 這類框架,只用標準函式庫、`openai` SDK 和搜尋 API。模型接的是一個 OpenAI 相容端點,前面有 Cloudflare。

架構本身照著論文寫就行,真正花時間的反而是兩個連線問題:一個是 403,一個是 503。這篇先講這兩個,最後再記一下重現時的幾個設計決定。

## Workforce 是什麼

簡單說是三個角色加一個共享頻道:

- **Planner**(領域無關):把總任務拆成帶依賴關係的子任務,失敗時帶著失敗原因重新規劃,最後綜合結果。
- **Coordinator**(領域無關):把子任務指派給適合的 worker、找出依賴已滿足的子任務、把結果收進頻道。
- **Worker**(領域相關):帶工具執行子任務,只回傳精簡結果。
- **TaskChannel**:以子任務 id 存放結果和失敗資訊。

Planner 和 Coordinator 之所以能領域無關,是因為每個 worker 的能力會在執行時**當作文字**餵進它們的 prompt(能力註冊表),而不是寫死在邏輯裡。

## 403:SDK 的預設 User-Agent 被擋

第一次用 `openai` SDK 打端點,每個請求都回:

```text
HTTP 403  Your request was blocked.
```

這是 Cloudflare WAF 的擋頁,請求根本沒到模型那邊。實測下來,問題出在 SDK 預設送出的 `User-Agent`。在建立 client 時把它蓋掉就能通:

```python
from openai import OpenAI

client = OpenAI(
    api_key=os.environ["MY_API_KEY"],
    base_url=BASE_URL,
    default_headers={"User-Agent": "curl/8.4.0", "Accept": "*/*"},
)
```

排查時我也確認了兩件不相干的事,省得之後再懷疑一次:

- SDK 會帶一堆 `X-Stainless-*` header,**它們不是原因**,保留也沒關係。
- `temperature=0` 這個端點接受,不需要改成 0.01 之類的值。

因為這行看起來很像「多餘的 hack」,我在程式碼註解、專案規格和 README 都寫明**不能拿掉或簡化**,拿掉整個系統就呼叫不到模型。同時也在 README 註明這是**當前端點專屬**的修法:換成不需要的端點時,可以再調整。

## 503:模型冷啟動 reload

第二個問題是端點偶爾會回:

```text
503 Loading model
```

這是模型端點在冷啟動、重新載入模型,而且可能持續好幾分鐘。多智能體系統一次執行會呼叫模型很多次,如果沒處理,中途撞到一次就會讓整個任務失敗。

所以所有的模型呼叫都集中在一個 `call_llm` 函式,裡面包了指數退避重試:

```python
def _is_retryable(exc) -> bool:
    if isinstance(exc, _RETRYABLE):  # 逾時、連線錯誤、RateLimit、InternalServerError
        return True
    status = getattr(exc, "status_code", None)
    return isinstance(status, int) and (status == 429 or 500 <= status < 600)

def _with_retry(fn):
    for attempt in range(config.RETRIES + 1):
        try:
            return fn()
        except Exception as exc:
            if not _is_retryable(exc) or attempt == config.RETRIES:
                raise
            _sleep(config.RETRY_BASE_DELAY * (2 ** attempt))
```

幾個細節:

- **只重試逾時、連線錯誤、429 和 5xx。** 4xx(例如參數錯)直接拋出,重試也沒用。403 也屬於這一類,所以 WAF 擋下來時會立刻失敗,不會傻傻地重試。
- `_sleep` 是模組層級的變數,測試時可以 patch 掉,單元測試不用真的等。
- 次數和基礎延遲都可以用環境變數 `WORKFORCE_RETRIES` / `WORKFORCE_RETRY_BASE_DELAY` 調整。

要注意的是預設值:重試 3 次、基礎延遲 1 秒,總共只會等 1 + 2 + 4 = 7 秒。如果端點的 reload 要好幾分鐘,就得把這兩個參數調大,不然退避還沒等到模型載完就放棄了。

## 重現時的其他設計決定

**成本護欄**:每次執行有 LLM 呼叫總數上限(預設 30 次),重新規劃也有次數上限(預設 2 次),超過就中止並回報。重規劃迴圈一旦失控就是在燒錢,所以這兩個上限是雙重保護。

**結構化輸出用「假工具法」**:Planner 的子任務清單和 Coordinator 的指派決定,不想靠 regex 解析自由文字。做法是定義一個工具(例如 `submit_plan`),讓它的參數 schema 就是想要的輸出結構,再強制模型呼叫它,從 tool call 的 arguments 取結果。我先寫了一個探測腳本測端點:強制 tool calling 可用,JSON mode 也可用,json_schema 則因為探測時端點不穩,沒有確認。不管走哪條路,同一份回應都保留字串解析當 fallback。

**Worker 的工具迴圈刻意不用原生 tool calling**,而是維持自己定義的 `TOOL` 文字協定。原因是之後模型可能會換,文字協定跟模型無關,換模型不用改程式。

**測試預設不打真 API**:MOCK 模式是預設,89 個單元測試全部走 mock,只有 1 個標記為 integration 的測試會打真端點,預設不跑。

## 學到的事

1. **SDK 被 WAF 擋下時,先從 header 下手。** 這次的差別就在 `User-Agent`。
2. **排除過的可能原因也要寫下來**(像 `X-Stainless-*`、`temperature=0`),下次出事才不會重查一輪。
3. **看起來多餘的 workaround 要在程式碼裡寫明為什麼不能拿掉**,也要寫明它只適用於哪個環境。
4. **重試只針對暫時性錯誤。** 403、參數錯這種重試也不會好的,應該立刻失敗。
5. **退避的預設值要對照實際的故障時間算一次。** 7 秒的總等待撐不過好幾分鐘的冷啟動。
6. **多智能體系統一定要有呼叫次數上限**,而且要在第一次接真 API 之前就做好。
