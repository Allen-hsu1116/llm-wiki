---
title: 提示工程與上下文工程 (Prompting & Context Engineering)
type: concept
tags: [prompting, in-context-learning, chain-of-thought, context-engineering]
prerequisites: [token, context-window]
sources: [https://arxiv.org/abs/2307.03172, https://arxiv.org/abs/2005.14165, https://arxiv.org/abs/2201.11903, https://arxiv.org/abs/2203.02155, https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents]
updated: 2026-11-28
---

# 提示工程與上下文工程 (Prompting & Context Engineering)

> 先備知識：[[token]]、[[context-window]]

## 一句話說明
Prompting 是用文字（指令、範例、背景資料）來「程式化」LLM 的行為，不改動模型權重；context engineering 則把範圍擴大到管理模型每次推論時看到的全部內容。

## 為什麼需要它（它解決什麼問題）
同一個模型，輸入寫法不同結果差很多。模型訓練完成後權重固定（[[parameters]] 不變），要讓它做特定任務，最便宜、最快的方法就是改輸入，不必重新 [[fine-tuning]]。

## 怎麼運作
類比：prompt 像是呼叫函式時傳入的參數與設定檔，模型是一個行為由輸入決定的通用執行器。

### 提示的組成
- **System prompt**：放在最前面、定義角色、規則、語氣、輸出格式與限制，像應用程式的設定檔。常搭配 [[fine-tuning]] 階段（如 [[rlhf]]）訓練出的「遵從指令」能力才有效；InstructGPT（2022-03）顯示經人類回饋微調的 1.3B 模型，在人類評比中竟比 175B 的 GPT-3 更受青睞，因為更會照使用者意圖行事。
- **User prompt**：本次任務與資料。
- **範例與輸出格式**：明確指定格式（如 JSON）與邊界情況。

### In-context learning 與 few-shot
GPT-3 論文（2020-05，1750 億參數）顯示：不更新權重，只在提示中放幾個示範，就能讓模型做新任務。這稱為 **in-context learning**（上下文內學習）。
- **Zero-shot**：只給指令。
- **Few-shot**：給 2–10 個輸入輸出範例。類比：給實習生看幾份範本，而不是寫完整規格書。
模型只是在目前的 [[context-window]] 內「看到模式並延續」，對話結束後不會記住。

### Chain-of-thought（思維鏈）
Wei 等人（2022-01）發現，在範例中示範中間推理步驟，能大幅改善算術、常識與符號推理；他們報告 540B 參數模型只用 8 個含推理的範例，就在 GSM8K 數學題上達到當時最佳。論文也指出此能力在夠大的模型才會出現。簡易版是在指令加上「請一步一步思考」。原理直觀：模型每次只能產生下一個 [[token]]，寫出中間步驟等於替它多「打草稿」的運算空間。後來這個概念被訓練進模型本身，成為 [[reasoning-models]]。

### 其他常見技巧
- 把任務拆成多步驟（prompt chaining）。
- 要求引用原文、允許說「不知道」以降低 [[hallucination]]。
- 用分隔符號（XML 標籤、標題）區分指令與資料，降低混淆與提示注入。
- 先擷取證據再回答。
- 用測試集迭代 prompt，像對程式做 regression test（見 [[benchmark]]）。

### 從 prompt engineering 到 context engineering
Anthropic（2025-09-29）把 context engineering 定義為 prompt engineering 的自然延伸：不只寫好指令，而是在每次推論時決定「哪些 token 進入上下文」，包括 system prompt、工具定義、檢索結果、歷史訊息、記憶。對長時間運行的 [[llm-agent]] 尤其重要，因為上下文是有限資源。他們提出的技術：
- **Compaction**：接近上限時摘要對話，用摘要開新視窗，或清掉舊的工具結果。
- **結構化筆記**：agent 把待辦、決定寫到外部檔案（如 NOTES.md），之後再讀回，見 [[agent-memory]]。
- **子 agent**：專職子 agent 在乾淨的上下文中處理子任務，只回傳壓縮摘要。
- **即時檢索**：保留輕量索引，需要時再用 [[tool-use]] 或 [[rag]] 載入。
原則是用最少、訊號最高的 token 取得想要的結果。

## 優點與代價
優點：零訓練成本、立即生效、可逐次調整、非工程師也能用。

代價：
- 脆弱：措辭、範例順序的微小差異可能改變結果；換模型版本後提示可能要重調。
- 長上下文成本與延遲；而且模型對長輸入中段資訊利用不佳（Lost in the Middle，2023）。
- 提示無法教會模型它根本沒有的能力或知識。
- 提示注入：指令與資料混在同一串文字，難以嚴格隔離。
- 技巧會隨模型進步而過時：推理模型不一定需要「一步一步想」的指令。

## 與相似方法的比較
| 方法 | 改什麼 | 成本 | 適合 |
|---|---|---|---|
| Prompting | 輸入 | 最低 | 快速試驗、任務明確 |
| [[rag]] | 輸入（自動帶入資料） | 中 | 需要外部／最新知識 |
| [[fine-tuning]] | 權重 | 高 | 穩定的風格、格式、領域行為 |

## 實例
- 2020-05：GPT-3 的 few-shot in-context learning。
- 2022-01：Chain-of-thought prompting。
- 2022-03：InstructGPT 證明指令遵從訓練的重要性。
- 2025-09-29：Anthropic 提出 context engineering 框架。
- 2026-11-06：Anthropic agent memory 文章，屬 context engineering 的延伸，見 [[agent-memory]]。

## 相關頁面
- [[chain-of-thought]]、[[prompt-injection]]
- [[context-window]]、[[token]]、[[fine-tuning]]、[[rlhf]]、[[rag]]、[[tool-use]]、[[llm-agent]]、[[reasoning-models]]、[[hallucination]]、[[agent-memory]]

## 來源
- https://arxiv.org/abs/2005.14165 （GPT-3）
- https://arxiv.org/abs/2201.11903 （Chain-of-Thought）
- https://arxiv.org/abs/2203.02155 （InstructGPT）
- https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
- https://arxiv.org/abs/2307.03172 （Lost in the Middle）
