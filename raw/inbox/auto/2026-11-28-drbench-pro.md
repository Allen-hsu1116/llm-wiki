---
url: https://arxiv.org/abs/2611.34852
source: Hugging Face Daily Papers
published: 2026-11-24
fetched: 2026-11-28
---

## 摘要
DRBench Pro（浙江大學、騰訊）是評測「深度研究 agent」的基準，不看寫作與引用，而聚焦報告對知識的「廣度」與「深度」覆蓋。144 個案例、44,102 條 rubric，16 個 agent 中 Claude Opus 5 以 57.04% 居首。

## 詳細筆記
動機：既有 deep research 基準多評事實性、引用、文筆，知識覆蓋只是其中一項，且平面計數的 rubric 看不出報告是「面面俱到但淺」還是「單點很深」。建構：從 48 個根實體（24 個主題領域各兩個）出發，沿英文 Wikipedia 連結廣度優先展開三層，每棵知識樹約 1,500 節點，由 LLM（Claude Opus 4.8）挑選相關鄰居。每個案例取一個根與 10 條完整分支，每根抽三組互不重疊分支，共 144 案；LLM 為每案寫一份自然的研究請求，刻意不列出隱藏實體。每條保留的邊成為一條 rubric（報告是否涵蓋兩實體間關係），共 44,102 條，證據只來自 Wikipedia；agent 只看到問題。

評分：LLM 評審判每條 rubric 為滿足／部分／未滿足，僅「滿足」計分。廣度對各研究方向等權平均；深度用依排名遞減的權重，使最強的知識鏈最重要；總覆蓋率為兩者幾何平均，任一弱就拉低。受測 16 個 agent 分三組：深度研究系統（o3 Deep Research、Perplexity、Qwen）、原生搜尋 LLM（Claude Opus 5、Grok 4.5、GPT-5.6 Sol、Gemini 3.1 Pro Preview 等）、以及在固定 Wikipedia 快照與相同工具預算下的 7 個開源／開放權重骨幹。結果：Claude Opus 5 總分 57.04%（廣度 53.09、深度 61.91），Grok 4.5 為 50.98%，o3 Deep Research 49.45%（深度高於廣度），最弱為 Gemma 4 31B 32.00%。廣度與深度排名明顯交錯。同一模型在本地研究框架比原生搜尋廣度高 15.5 點，說明框架影響大。領域上軟體開發最高（53.69%）、工業最低（28.58%）。

驗證：人工審查 144 題研究價值與可回答性皆良好；洩漏率 0.108%；與專家對 72 份報告的 Kendall τb 0.751；評審模型 Gemini 2.5 Pro 二元評分 Macro-F1 0.893。限制：以 Wikipedia 連結結構為標準，偏向 Wikipedia 上有連結的知識；建構與評審都靠 LLM；換建構模型的檢查僅 10 案。

## 出現的術語
- Deep research agent：自動搜尋多來源並寫出研究報告的 agent。
- rubric：評分準則清單。
- Kendall τb／Spearman ρ：衡量兩種排名一致程度的統計量。

## 可能相關的 wiki 頁面
- [[benchmark]]、[[llm-agent]]、[[llm-as-judge]]
