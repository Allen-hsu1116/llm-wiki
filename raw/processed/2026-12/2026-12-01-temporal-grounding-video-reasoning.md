---
url: https://arxiv.org/abs/2611.37452
source: Hugging Face Daily Papers
published: 2026-11-26
fetched: 2026-12-01
---

## 摘要
論文檢視「先指出影片證據片段再回答」的 temporally grounded reasoning（TGR）模型，發現答案常不真正依賴所指的片段；提出 ReliaNeedle 基準、ReGAP 指標與 EviCe 認證資料，主張訓練與評測應納入「依賴度」。（讀 arXiv HTML 前 10 萬字）

## 詳細筆記
- 問題：現有指標分開看答案準確率與片段重疊，看不出答案是否依賴片段。刪掉標註證據片段後模型仍保留約 90% 準確率，與隨機刪除差不多；許多題目不看影片也能答。
- ReliaNeedle：725 支影片，把真實動作片段插入無關影片，題目只能靠該片段回答；移除後 Qwen2.5-VL-7B 掉到 30% 以下（隨機 25%）。
- ReGAP：刪除模型自己預測的片段，比較信心下降幅度與等長隨機刪除的下降，再正規化；與獨立評審排名 Spearman 0.917、人類研究 0.943。
- 診斷：10 個開放 TGR 模型多數準確率高於底模，但對自己預測片段的依賴更低（Video-o3 為例外）。訓練集（NExT-GQA、CG-Bench 等）刪證據後仍有 81.9–90.8% 準確率，獎勵「預測片段」而不要求依賴。
- 修正：evidence certification——兩個評審模型須僅憑片段答對且移除後答錯。在認證子集微調使 ReGAP 0.44→0.75；隨機子集無效。RelyGen 管線把大量 VideoQA 轉成候選證據，產出 EviCe（2 萬筆）；訓練 10k/20k 筆使 ReGAP 到 0.85/1.07。
- 訓練配方：只用答案正確獎勵的 GRPO 會侵蝕依賴；建議 SFT 後再以只含 grounding IoU 的獎勵做 GRPO。
- 把錯誤片段換成真實片段，作者模型增加約 21–23 分，Video-Thinker／Video-o3 僅 1.6／3.4。
- 限制：主要為選擇題；僅 Qwen 系底模；EviCe 規模 2 萬。

## 出現的術語
- grounding：指出答案依據的位置（此處為時間區間）
- GRPO：一種強化學習演算法，用組內相對比較取代價值模型
- SFT：監督式微調

## 可能相關的 wiki 頁面
- [[multimodal]]、[[benchmark]]、[[reinforcement-learning]]、[[rlvr]]
