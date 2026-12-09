---
url: https://arxiv.org/abs/2612.09310
source: HF Daily Papers（arXiv 全文 HTML）
published: 2026-12
fetched: 2026-12-09
---

## 摘要
ECOS 針對「on-policy self-distillation（OPSD）加 reward extrapolation」會出現探索崩潰（輸出變短、熵趨近 0）的問題，在每次更新前校準目標分布，限制熵減幅度。在 Qwen3 1.7B/4B/8B 的科學問答與工具使用任務上平均勝過 ExOPSD，且跨 seed 更穩定。

## 詳細筆記
**背景**：OPSD 讓學生模型對自己取樣的輸出學習，由看得到正確答案的老師對每個前綴給 next-token 分布，提供逐 token 的密集監督。ExOPSD 再用「老師-學生對數機率差」乘 ω 外推，讓目標更尖銳。但作者觀察到（Qwen3-1.7B、SciKnowEval Physics）外推會導致 exploration collapse：完成長度與 token 熵同時掉到近零，之後取樣近乎確定、輸出短且退化。

**方法**：不改 loss 與 rollout，只在更新前校準：(1) 外推目標＝softmax(老師 logp + ω·(老師−學生 logp))；(2) 估計 completion 層級熵通量（一階、在 logit 空間，含當前 token 項與未來前綴項，以 microbatch 留一基準降變異）；(3) 以老師目標自己的通量當參照，允許的熵降為老師的 (1+ω) 倍，老師若會增熵則預算為 0；(4) 超預算則找 KL 最近且滿足限制的目標（指數傾斜，每軌跡一個純量，二分法求解）。不增加前向／反向／rollout。

**實驗**：SciKnowEval 四科＋ToolAlpaca 衍生任務，Qwen3-1.7B／4B／8B 共 15 設定，ω 在 0.05–0.30。平均準確率（OPSD/ExOPSD/ECOS）：1.7B 57.0/60.2/62.5；4B 65.8/67.5/69.1；8B 69.2/67.1/70.3。15 設定中 12 個第一或並列、全部前二；相對 ExOPSD 平均增 2.3／1.6／3.2 點，最大 7.8。Physics-1.7B 五 seed：ExOPSD 40.5±13.3（最差 25.0），ECOS 52.2±4.7（最差 45.0）。消融：移除未來前綴項 −25.4 點、移除老師相對參照 −10.0、移除基準 −9.2。早期預警：10 個崩潰 run 中熵通量分數全部提前約 3.3 步偵測。僅調整約 8.9%（最高約 25%）目標；額外時間約 1.5%。

**限制**：一階 logit 估計；依賴可靠的驗證答案；僅 Qwen3、離線單輪；需要確定性輸出的任務可能不想保留探索。留意：seed 研究與消融只涵蓋兩個設定，多數增益在 2 點內，可能落在 seed 變異內。

## 出現的術語
- self-distillation：模型用自己（或帶特權資訊的自己）當老師。
- on-policy：用模型當前產生的樣本訓練。
- entropy（熵）：輸出分布的不確定度，崩潰時趨近 0。
- KL divergence：衡量兩個機率分布差異的量。

## 可能相關的 wiki 頁面
- [[distillation]]、[[rlvr]]、[[reinforcement-learning]]
