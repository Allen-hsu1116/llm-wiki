---
title: LLM 基礎學習路徑
type: topic
tags: [learning-path, basics]
prerequisites: []
sources: [https://arxiv.org/abs/1706.03762, https://arxiv.org/abs/2005.14165, https://arxiv.org/abs/2203.02155]
updated: 2026-11-28
---

# LLM 基礎學習路徑

## 概觀
這個 wiki 的讀者設定是「會寫程式、但沒系統學過 ML／LLM」的工程師。本頁把基礎概念排成由淺入深的閱讀順序，每個概念一句話說明。建議從上往下讀；每個概念頁都有「先備知識」標示，卡住時可回頭。

整體心智模型（程式類比）：LLM 是一個巨大的函式 `next_token(文字片段) → 下一個片段的機率分佈`。**訓練**是用海量資料調整這個函式的參數；**推論**是反覆呼叫它產生文字；其餘大部分主題都是在讓這個函式更便宜、更準、或接上外部世界。

## 主要內容

### 第 1 階段：模型長什麼樣子
1. [[token]] — 模型讀寫的最小單位：文字先被切成片段再轉成整數編號。
2. [[embedding]] — 把每個 token 變成一串數字（向量），讓「意思相近」變成「距離相近」。
3. [[attention]] — 讓每個 token 決定該「參考」上下文中哪些其他 token 的機制。
4. [[transformer]] — 由 attention 與前饋層堆疊而成的主流架構，幾乎所有現代 LLM 的骨架。
5. [[hidden-state]] — 資料穿過各層時的中間向量表示，模型「理解」的所在。
6. [[parameters]] — 模型學到的數字（權重）；「7B」「70B」指它們的數量，決定記憶體需求。
7. [[context-window]] — 模型一次能讀入的 token 上限，相當於它的「工作記憶」大小。

### 第 2 階段：模型如何被訓練出來
8. [[pretraining]] — 在海量文字上學「預測下一個 token」，產生有廣泛知識的基底模型。
9. [[scaling-laws]] — 模型、資料、算力與表現之間的經驗法則，解釋為什麼「做大」有效。
10. [[fine-tuning]] — 在基底模型上用較小的資料繼續訓練，使其學會遵循指令或專門任務。
11. [[lora]] — 只訓練小型附加矩陣的微調法，讓一般硬體也能客製化大模型。
12. [[reinforcement-learning]] — 用「獎勵」而非標準答案訓練，常用於提升推理與工具使用。
13. [[rlhf]] — 以人類偏好當獎勵來對齊模型行為，是對話助理好用的關鍵步驟之一。
14. [[distillation]] — 讓小模型學大模型的輸出，以較低成本得到接近的能力。

### 第 3 階段：模型如何被執行
15. [[inference]] — 用訓練好的模型生成回答；與訓練的需求與瓶頸完全不同。
16. [[kv-cache]] — 把已算過的 attention 中間結果存起來重用，類似 memoization。
17. [[quantization]] — 用更低位元數表示權重，換取更小記憶體與更快速度。
18. [[mixture-of-experts]] — 模型內有許多「專家」子網路、每次只啟用一部分，用稀疏啟用換容量。
19. [[open-weights]] — 公開下載權重的模型，讓你可在自己的機器上執行與修改。
20. [[multimodal]] — 讓同一個模型處理文字以外的圖片、音訊、影片。

### 第 4 階段：怎麼用、怎麼評估
21. [[prompting]] — 如何寫輸入（指令、範例、上下文）來引導模型輸出。
22. [[hallucination]] — 模型自信地編造不實內容，是使用時最重要的風險。
23. [[rag]] — 先檢索相關資料再交給模型，降低幻覺並引入最新知識。
24. [[tool-use]] — 讓模型輸出結構化呼叫去使用外部函式與 API。
25. [[llm-agent]] — 在迴圈中反覆思考、用工具、觀察結果直到完成任務的系統。
26. [[reasoning-models]] — 先長時間「想」再回答的模型，用更多推論算力換更好結果。
27. [[benchmark]] — 衡量模型能力的標準化測試，以及為什麼要懷疑廠商自報的分數。

### 第 5 階段：進階主題（本 wiki 的新聞與研究常出現）
- [[agent-memory]] — agent 如何跨 session 記住事情。
- [[looped-transformer]] — 權重共享、重複執行的層，用計算換深度。
- [[safety-evaluations]] — 如何嚴謹地評測模型的風險。
- [[adversarial-distillation]] — 未經授權的蒸餾與防禦。

### 接著讀
- 模型系列與工具：[[claude-models]]、[[gpt]]、[[gemini]]、[[glm]]、[[vllm]]、[[llama-cpp]]、[[transformers-library]]
- 近況：[[llm-capability-inflection-points]]、[[updates/2026-11|2026-11 動態]]

## 比較表（如果只有時間讀五頁）
| 目標 | 建議先讀 |
|---|---|
| 想整合 LLM API 到產品 | [[token]]、[[context-window]]、[[prompting]]、[[tool-use]]、[[hallucination]] |
| 想自架模型 | [[parameters]]、[[quantization]]、[[inference]]、[[kv-cache]]、[[open-weights]] |
| 想做 agent | [[llm-agent]]、[[tool-use]]、[[agent-memory]]、[[reasoning-models]]、[[rag]] |
| 想懂訓練 | [[pretraining]]、[[fine-tuning]]、[[rlhf]]、[[reinforcement-learning]]、[[scaling-laws]] |

## 目前的爭議或未解問題
- 概念排序是一種教學安排，並非唯一正確順序；多數概念互相依賴，可跳讀。
- LLM 領域變化快，部分術語（如「agent」「reasoning」）定義尚未統一，各頁會註明本 wiki 採用的用法。

## 相關頁面
- [[llm-capability-inflection-points]]

## 來源
- https://arxiv.org/abs/1706.03762 （Attention Is All You Need）
- https://arxiv.org/abs/2005.14165 （GPT-3）
- https://arxiv.org/abs/2203.02155 （InstructGPT）
