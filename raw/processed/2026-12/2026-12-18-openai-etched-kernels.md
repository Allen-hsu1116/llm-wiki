---
url: https://openai.com/index/faster-inference-with-etched
source: OpenAI News
published: 2026-12-18
fetched: 2026-12-18
---

## 摘要
OpenAI 與 Etched 合作實驗：讓 OpenAI 模型只靠文件與效能回饋，為訓練資料中不存在的 Etched 新晶片撰寫並調校推論 kernel（底層 GPU／加速器運算程式）。結果自報達到接近硬體理論上限，並加速數個開放模型的推論。

## 詳細筆記
- 目的：驗證模型能否加速新硬體上的 kernel 開發——這類工作通常要資深工程師數週至數月。
- 流程是迴圈：讀文件 → 寫 kernel → 量測效能與準確度 → 依量測修改。未公開用了哪個模型、哪些優化技巧。
- 結果（廠商自報）：(1) 只給文件，28 小時內寫出 Kimi-K3 的 Gated MLA kernel，數值正確（cosine similarity > 0.999），達 roofline（受算力與記憶體頻寬限制的效能上限）的 97%；(2) Kimi-K3-2.8T 的 prefill（處理輸入提示階段）在專家與 agent 已調校過的基礎上，30 小時內每晶片吞吐再提升 14.21%；(3) DeepSeek-V3.1（671B）decode（逐 token 生成階段）加速：並行度 1／16／256 分別 +27%／+49%／+116%，KL divergence ≤ 0.015；(4) Kimi KDA decode kernel 在並行度 8 比工程師基準快 21.25%。
- 雙方將持續合作至 Etched 第一代系統量產。
- 限制：沒有晶片規格、絕對吞吐、基準值；以 cosine similarity／KL 當品質代理，無任務層級品質評測；未計文件準備與人工審查時間；屬早期證據。

## 出現的術語
- kernel：在加速器上執行的底層運算函式
- roofline：算力與記憶體頻寬決定的效能理論上限
- prefill／decode：處理提示與逐 token 生成兩階段

## 可能相關的 wiki 頁面
- [[openai]]、[[inference]]、[[kv-cache]]、[[llm-agent]]、[[deepseek]]、[[kimi]]
