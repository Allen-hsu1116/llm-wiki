---
url: https://magazine.sebastianraschka.com/p/the-state-of-llms-2026
source: Sebastian Raschka (Ahead of AI)
published: 2026-12-31
fetched: 2026-12-31
---

## 摘要
Raschka 的年度回顧（僅細讀前半：開放權重與架構兩節；後段「訓練下一個 LLM」「文字分類器作為決策模型」「2027 預測」僅掃過標題）。他統計 2026 年有 98 個主要開放權重 LLM 發布，12 月最多；最佳開放模型約落後專有模型 3–6 個月；架構上的主要趨勢是 GQA／MLA／遞迴混合三條注意力路線、Latent MoE、looped transformer 與 n-gram 詞嵌入。

## 詳細筆記
開放權重：他依其 LLM Architecture Gallery 計數（同版本多尺寸只算一次，DeepSeek-V4.1-Flash 的 10 月與 12 月版分開算）。新加入者包括 Thinking Machines 的 Inkling、Poolside 的 Laguna XS.2、Amazon 的 Ergo。他把開放模型分為三種用途：本機執行、便宜的 API、以及在最難任務上追專有模型。

開放權重落差：以 Artificial Analysis Progress Index v1 計，Kimi K3.1 Pro（336.8 分）所追平的專有模型是 9/1 的 Claude Fable 5.1，權重釋出時差 64 天，至 12/23 又過 49 天，故落差約 113 天（不到 4 個月）。較便宜的 DeepSeek V4.1 Flash 1214（332.9 分）對應 7/24 的 Claude Opus 5，落差 152 天。Coding Agent Index 兩者同為 49 分，但每任務成本 DeepSeek $0.43 vs Kimi $2.94（約 6 比 1）。本機端引 Epoch AI 約 11 個月的平均落差；Qwen3.8 27B 與 GPT-5 相隔一年一週而分數相近。他估計 2027 年落差維持 3–6 個月；並猜測實驗室內部模型領先公開版 6–9 個月（純猜測）。

架構：110 個架構條目中 72 個（65.5%）用 GQA，其中 34 個再加滑動視窗注意力；Muse Glimmer 1.5 有 32 個 query head 卻只有 2 個 KV head，KV cache 縮為 1/16。MLA 持續緩增，34 個 MLA 模型中 14 個搭配稀疏注意力（如 DeepSeek 的 DSA：lightning indexer 打分、top-k 選 token）。遞迴混合（Gated DeltaNet 類）在下半年翻倍到 40.0%，他預期 2027 成長最多。MoE 占 82 個（74.5%），變化在 Latent MoE（先把輸入向量降維再送專家，Nemotron 3 Super 由 4096 降到 1024）占 15.9%。Looped transformer 是年度最熱：他在 2026 gallery 找到 5 個，全在下半年；Thinking Machines 實驗顯示重複中間 12 層優於重複最後 12 層（27/28 項評測）；他自己在 MATH-500 上以 Inkling 變數迴圈檢查點測試，迴圈越多思考 token 越少、準確率上升（單人實測），並預測 2027 下半年 30–50% 開放權重發布會採用。

## 出現的術語
- GQA：多個 query head 共用一組 key/value，縮小 KV cache。
- MLA：把 key/value 壓成單一低維向量快取。
- Latent MoE：專家運算前先降維。
- 滑動視窗注意力：只看最近 N 個 token。

## 可能相關的 wiki 頁面
- [[open-weights]]、[[kv-cache]]、[[mixture-of-experts]]、[[linear-attention]]、[[looped-transformer]]、[[kimi]]、[[deepseek]]
