---
title: Looped Transformer（迴圈式 Transformer）
type: concept
tags: [architecture, transformer, recurrence]
prerequisites: [transformer, parameters, hidden-state, inference]
sources: [raw/processed/2026-12/2026-12-31-looping-cot-length.md, raw/processed/2026-12/2026-12-31-raschka-state-of-llms-2026.md, raw/processed/2026-12/2026-12-23-looping-self-assessment.md, raw/processed/2026-12/2026-12-19-raschka-roundup-looped-qwen4.md, raw/processed/2026-12/2026-12-08-loopmax.md, raw/processed/2026-11/2026-11-28-glm-5-4.md, raw/processed/2026-11/2026-11-28-transformers-v5-24-0.md, https://arxiv.org/abs/2409.15647, https://arxiv.org/abs/1807.03819]
updated: 2027-01-01
---

# Looped Transformer（迴圈式 Transformer）

> 先備知識：[[transformer]]、[[parameters]]、[[hidden-state]]

## 一句話說明
讓同一組權重共享的層，在一次前向計算中重複執行多次，用「更多計算」而不是「更多參數」來換取更深的有效深度。

## 為什麼需要它（它解決什麼問題）
一般 [[transformer]] 由幾十層「各自有獨立權重」的區塊疊成，想讓模型更會思考就得加層，[[parameters]]（參數）與記憶體隨之增加。但有些問題（多步推導、演算法式運算）需要的是「反覆精煉」而非「更多知識容量」。類比：與其寫 80 個各自不同的函式依序呼叫，不如寫一個函式、用迴圈呼叫 N 次，程式碼大小不變、執行時間變長。

## 怎麼運作
標準 transformer：`h = layer_80(...layer_2(layer_1(x)))`，每層參數不同。
Looped transformer：

```
h = embed(x)
for i in range(num_loops):   # 迴圈次數
    h = shared_block(h)       # 同一組權重重複使用
out = head(h)
```

- 每一輪都在精煉 [[hidden-state]]（每個 [[token]] 當前的內部向量表示）。
- 迴圈次數可固定，也可在[[inference]]（推論）時調整：NVIDIA Dory 的 loop 次數可在推論時調整，以換取速度與品質的取捨。
- 這個想法不新：Universal Transformer（2018）已提出權重共享加動態停止；ICLR 2025 的研究則顯示，在演算法任務上可變步數的 looped transformer 能改善對更長輸入的泛化。

## 優點與代價
- 優點：參數量（及下載／記憶體中的權重大小）不變，卻能增加有效深度；推論時可調整「想多久」。
- 代價：計算量隨 loop 次數線性增加，延遲變長；權重共享可能限制每一層的專門化；訓練穩定性與實際效益在自然語言大模型上尚缺公開數據。

## 與相似方法的比較
- 對比 [[mixture-of-experts]]（MoE）：MoE 用「更多參數、每次只啟用一部分」換容量；looped 則用「同一批參數重複使用」換深度。兩者方向不同、可組合。
- 對比 [[reasoning-models]]：推理模型靠輸出更多文字 token（[[prompting]] 式的思維鏈）來多想；looped 是在內部向量空間多算幾輪，不產生額外文字。

## 實例
- 2026-12-31 — Grok 5 據稱為 1.8T 參數 looped 基礎模型（公司／第三方報導，未獨立驗證），另有 3.6T looped 模型預訓練中 → [[grok]]
- 2026-12-31 — 論文〈Does Looping Really Reduce CoT Length?〉在六個開放權重基底、相同長 CoT SFT 下做等計算量（iso-FLOPs）對照：權重不共享的版本在 7/7 配對準確率都高於共享版，回答也更短。結論是「準確率提高、CoT 變短」來自每 token 算力放大，權重共享本身只省記憶體（新增參數 <0.5% 即可把有效深度拉到 1.5–2 倍）；長度縮短有 61.8–91.9% 來自「冗長答錯變成較短答對」。限制：僅 SFT 後評估、未測 RL（[[chain-of-thought]]；論文自報）。
- 2026-12-31 — Raschka 年度回顧：2026 年 gallery 內 5 個 looped 模型全在下半年；Thinking Machines 實驗顯示重複中間 12 層優於重複最後 12 層（27/28 項評測）；他在 MATH-500 以 Inkling 變數迴圈檢查點實測，迴圈越多思考 token 越少、準確率越高（單人自測），並預測 2027 下半年 30–50% 開放權重發布會採用。
- 2026-12-23 — GLM-5.4 權重公開（754B，[[glm]]）；論文〈Looping Can Improve LLM Self-Assessment〉以 Inkling 2 Mini 變體 VarLoop 顯示：遞迴深度 1→5，GPQA 準確率 58.6→75.3 而信心僅 +1.1、ECE（信心與實際正確率的落差）22.0→7.5，比提高顯式推理強度更省成本（自報，單一研究模型）。
- 2026-12-19 — Raschka 在 DGX Spark＋vLLM 實測 Inkling 2 Mini Base（26.4B、啟用 5.4B，24 層中中間 12 層跑 3 次）：decode 1 次 68.0、2 次 48.6、3 次 37.8 tokens/s，每多一次約 +5.8 ms/token；引 Saunshi 等：12 層 loop 兩次在數學題勝 24 層（34.3% vs 29.3%）但閉卷問答較差（部落格自報，見 [[thinking-machines-lab]]）。
- 2026-12-08 — LoopMax 論文：專為 looped 模型設計的[[speculative-decoding]]，解決「迴圈多、解碼慢」；自報在 Ouro／Huginn 等三個模型上平均加速 9.90 倍（SGLang 服務最高 14.3 倍），輸出與原模型一致（僅測三個模型、多為 batch size 1）。
- 2026-11-23 — Z.ai 的 GLM-5.4 是其第一個 looped transformer（[[glm]]）；權重尚未公開，來源文中無參數量與正式 [[benchmark]]。
- 2026-11-20 — [[thinking-machines-lab]] 的 Inkling 2 Mini 採 looped 設計；2026-11-21 起 NVIDIA Dory 與之一同獲 [[transformers-library]] v5.24.0 支援。

> ⚠️ 待確認：GLM-5.4 的 loop 細節與效益，來源無數據；目前僅能確定架構宣稱。

## 相關頁面
- [[transformer]]、[[hidden-state]]、[[mixture-of-experts]]
- [[glm]]、[[transformers-library]]、[[llm-capability-inflection-points]]

## 來源
- raw/processed/2026-11/2026-11-28-glm-5-4.md
- raw/processed/2026-11/2026-11-28-transformers-v5-24-0.md
- https://arxiv.org/abs/2409.15647 （Looped Transformers for Length Generalization）
- https://arxiv.org/abs/1807.03819 （Universal Transformers）
