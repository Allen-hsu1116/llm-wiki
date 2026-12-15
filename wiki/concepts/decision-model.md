---
title: 決策模型 (Decision Model / System One Model)
type: concept
tags: [decision-model, classification, routing, calibration, system-one]
prerequisites: [token, inference, prompting]
sources: [raw/processed/2026-12/2026-12-15-gemini-decision-2.md, https://simonwillison.net/2026/Sep/21/jev/, https://www.techtarget.com/it-infrastructure/news/366650696/Jev-decision-model-touted-as-quicker-cheaper-LLM-alternative, https://arxiv.org/abs/2610.02076, https://github.com/nokia-applied-research/AnyJev, https://huggingface.co/vllm-sr/d3-ultra]
updated: 2026-12-15
---

# 決策模型 (Decision Model)

> 先備知識：[[token]]、[[inference]]、[[prompting]]

## 一句話說明
決策模型**不生成文字**：你給它一段輸入和幾個「有固定選項的問題」，它直接回傳每個選項的**機率**（例：`{"refund": 0.93, "complaint": 0.05, "other": 0.02}`）。可以把它想成一個「回傳型別固定為 `dict[str, float]` 的 LLM 函式」。

## 為什麼需要它（它解決什麼問題）
軟體裡大量的 AI 呼叫其實不是要「寫一段話」，而是要**做一個決定**：這封信是不是要求退款？這個請求該交給哪個模型？這個 agent 動作安全嗎？用一般 LLM 做這件事有三個麻煩：

1. **輸出要解析**：模型回 `"Yes, I think this is a refund request."`，你得寫 parser，還可能遇到格式不符。
2. **沒有可靠的信心值**：模型說「我很確定」不代表真的確定（見 [[hallucination]]）。
3. **慢又貴**：生成文字要一個 token 一個 token 跑（decode），推理模型還會先想很久。

決策模型把這類呼叫改成：**一次讀完輸入（prefill）、直接讀出選項機率、不生成任何文字**。因此快、便宜、輸出型別固定，而且機率本身就是可監控的訊號（見 [[llm-monitoring]]）。

### 名稱之爭
- 2026-09 TypeSafe AI 推出 [[jev]] 時稱它為 **System One model**，借用 Kahneman《快思慢想》的「系統一」（快速直覺判斷）；相對地，[[reasoning-models]] 被類比為「系統二」。
- Simon Willison 引述 Maggie Appleton 的意見，認為 **decision models（決策模型）** 是更好的名稱；學界與開源專案多稱「Jev-style decision models」。

## 怎麼運作

### 呼叫方式（概念上的 API 形狀）
```python
decide(
  state="Please refund my last payment.",          # 輸入：字串、字串陣列或 key-value
  questions={
    "is_refund": {"type": "noul",   "instructions": "Does this explicitly request a refund?"},
    "team":      {"type": "choice", "criteria": {"billing": "...", "tech": "...", "sales": "..."}},
    "urgency":   {"type": "score",  "levels": [1, 2, 3, 4, 5]},
  },
)
# → {"is_refund": 0.97, "team": {"billing": 0.91, ...}, "urgency": 3.4}
```
同一份 `state` 可以一次問很多題，各題平行評估，所以問 10 題的時間接近問 1 題。

### 問題類型
| 類型 | 回傳 | 用途 |
|---|---|---|
| **noul**（yes/no） | 0–1 的機率。名稱取自 Bernoulli（白努利分布） | 是否違規、是否要求退款 |
| **choice** | 各選項的機率分布 | 路由、分類 |
| **score** | 沿著有序等級的一個浮點數 | 評分、嚴重度 |
| **box / track**（僅部分多模態模型） | 圖片上的方框座標或影片中的追蹤軌跡 | 視覺定位，例：[[vllm-semantic-router]] 的 d3-ultra |

### 機率從哪來：讀 next-token 分布
LLM 每一步都會對所有 token 算出一個機率分布（見 [[token]]）。決策模型的技巧是：
1. 把選項標成短標籤（如 `[1] billing [2] tech [3] sales`），放進 prompt。
2. 只跑一次 prefill，看模型「下一個 token」在 `1`、`2`、`3` 這幾個標籤上的機率。
3. 只對這幾個標籤做 softmax（重新正規化成總和為 1），就得到選項機率。

類比：不是叫模型「寫出答案」再 `parse()`，而是直接偷看它「準備寫哪個字」的內部打分表。

### 校準 (calibration)
「校準」指機率說 0.8 的事情，實際上大約 80% 的時候是對的。原始 LLM 的 next-token 機率常有偏差，例如偏好排在前面的選項（位置偏差）。開源實作 AnyJev 的做法是：把選項順序輪換多次再平均，並扣掉模型對各標籤的先驗偏好。作者自報在 Qwen3-8B 的 BANKING77 20 類分類上：選項順序反轉時答案改變的比例從 23.0% 降到 7.3%，準確率從 74.7% 升到 80.3%，校準誤差 ECE（數字越小越準）從 0.240 降到 0.184。

### 不訓練也能做
論文〈LLM-as-Jev〉（arXiv:2610.02076，2026-10）主張：**現成的 LLM 本來就是 Jev 式決策模型**，只要用上面的讀法就行。作者自報：未訓練的 Qwen3.5-4B 已能追平社群在同一底座上訓練的版本；[[fine-tuning]] 主要對小模型與複雜路由有幫助，越強的底座效益越低。

## 優點與代價
**優點**
- 快且便宜：只做 prefill、不 decode。[[jev]] 宣稱只收輸入費、輸出免費（廠商自報）。
- 輸出型別固定：不用寫 parser，可直接寫進 `if p > 0.8:`。
- 自帶信心值：低信心的決定可以轉給人或轉給大模型處理。

**代價與限制**
- **黑箱**：只拿到一個數字，看不到理由。用在招募或審核這類情境，要特別注意偏見。
- **內容仍非確定性**：格式固定，但同樣輸入重跑，機率仍可能略有不同。
- **不擅長數字、日期與對抗性內容**（Jev 官方文件自述）。
- **新的攻擊面**：已有研究（DICE，arXiv:2610.14404）專門攻擊決策模型的輸入介面，概念上類似 [[prompt-injection]]。
- 需要自建評測：因為呼叫很便宜，更容易大量使用，也就更需要 eval 來確認它真的判斷正確（見 [[llm-monitoring]]）。

## 與相似方法的比較
| | 一般 LLM 生成 | [[tool-use]]／structured output | 決策模型 | 傳統分類器（BERT 等） |
|---|---|---|---|---|
| 輸出 | 自由文字 | 符合 JSON schema 的文字 | 選項機率 | 固定類別機率 |
| 需要 decode | 是 | 是 | **否** | 否 |
| 換新問題 | 改 prompt | 改 schema | **改 prompt 即可（zero-shot）** | 要重新訓練 |
| 信心值 | 不可靠 | 不可靠 | 有，可校準 | 有 |

簡單說，決策模型是「LLM 的通用性」加上「分類器的速度與輸出型別」。

## 實例
- 2026-12-15 — Google **Gemini Decision 2**：官方決策模型第二代，自報 Decision Index 79 分、延遲 120–170 ms、輸入 $0.10／百萬 token 且輸出免費；一次問多題、共用輸入只計費一次；建議用於 agent 路由、RAG 排序與 rubric 評分，並支援 LangChain、LiteLLM、OpenRouter（[[gemini]]）。
- 2026-09-15 — TypeSafe AI 推出 [[jev]]，自稱第一個 System One 模型。
- 2026-10-01 — 論文〈LLM-as-Jev〉提出用現成 LLM 做決策模型的訓練免費讀法。
- 2026-10 — Nokia 開源 AnyJev，可把任何 LLM 變成 Jev 式決策模型（Apache-2.0）。
- 2026-10-26 — [[vllm-semantic-router]] 發布 d3-ultra（26B 多模態決策模型，Apache-2.0），用於模型路由與 agent 動作判斷。
- 2026-11-27 — 論文 LightDecision-1（arXiv:2611.37375）：4B／27B 開放詞彙多模態決策模型（Qwen3.5 骨幹）；選項各自成一條分支、以 set-attention（對集合做注意力，不依賴順序）互相比較，單次前向輸出全部選項機率，並以校準導向 RL（RLCD）訓練；選項輪轉下零翻轉，訓練最多 77 選項、測試可達 305（自報）。
- 研究 JevAct（arXiv:2610.38620）用開源 Jev 式模型 Kev，在 [[llm-agent]] 執行動作前先判斷該動作是否安全，相當於「決策閘門」。

- 2026-12-10 — Latent Space 比較三種決策模型當 agent 工具呼叫「守門員」（1,135 筆標註呼叫）：困難層漏掉的攻擊 Gemini 13.8%、Clef 20.7%、Jev 43.1%；但 Jev 中位延遲 199 ms、每百萬次決策約 $23，Gemini 約 $37、Clef 約 $91；相同輸入重跑答案一致率 Jev 僅 33.6%（作者實測，AA 指標半數私有，無法完全重現；見 [[jev]]、[[prompt-injection]]）。
- 2026-12-10 — 論文 Action Decision Models（arXiv:2612.11711）：用小型決策模型從 5 個候選動作中挑一個給電腦操作 agent；以「看過後續幾步」的老師標註訓練，網頁任務成功率 +5.8～7.2 點，4M 參數 head 把決策延遲從 474 ms 降到 15 ms（自報；見 [[llm-agent]]、[[lora]]）。

## 相關頁面
[[jev]]、[[vllm-semantic-router]]、[[llm-monitoring]]、[[llm-as-judge]]、[[llm-agent]]、[[reasoning-models]]、[[hallucination]]、[[prompt-injection]]

## 來源
- https://simonwillison.net/2026/Sep/21/jev/
- https://www.techtarget.com/it-infrastructure/news/366650696/Jev-decision-model-touted-as-quicker-cheaper-LLM-alternative
- https://arxiv.org/abs/2610.02076
- https://github.com/nokia-applied-research/AnyJev
- https://huggingface.co/vllm-sr/d3-ultra
- https://arxiv.org/abs/2610.14404（DICE；僅見標題與摘要）
- https://arxiv.org/abs/2610.38620（JevAct；僅見標題與摘要）
- https://arxiv.org/abs/2611.37375（LightDecision-1）
- raw/processed/2026-12/2026-12-10-decision-models-security.md
- raw/processed/2026-12/2026-12-10-action-decision-models.md
