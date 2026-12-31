---
title: Qwen（通義千問）
type: entity
tags: [model, open-weights, alibaba, moe]
prerequisites: [mixture-of-experts, linear-attention, open-weights]
sources: [raw/processed/2026-12/2026-12-31-qwen-image-3-5-audio-4.md, raw/processed/2026-12/2026-12-19-raschka-roundup-looped-qwen4.md, raw/processed/2026-12/2026-12-12-trace-act-open-weights.md, raw/processed/2026-12/2026-12-04-qwen4-35b-a3b.md, https://huggingface.co/Qwen/Qwen4-35B-A3B, https://github.com/huggingface/transformers/releases, https://github.com/ggml-org/llama.cpp/releases]
updated: 2026-12-31
---

# Qwen（通義千問）

## 是什麼
Qwen 是阿里巴巴 Qwen 團隊開發的模型系列，涵蓋語言、視覺語言、圖像、翻譯、安全審查等，多數以 Apache-2.0 等寬鬆授權公開權重（[[open-weights]]）。社群大量拿它當微調與本機部署的基底。

## 核心特色
- **混合架構（Qwen4）**：以 3:1 交替「Gated DeltaNet」與「Qwen Sparse Attention」。前者是[[linear-attention]]（用固定大小的狀態取代對全部歷史的注意力，像只保留滾動摘要）；後者讓每個 token 只看一個小型 indexer 挑出的區塊（預算 2,048 token），兩者都為了降低長上下文的 [[kv-cache]] 與計算成本。
- **[[mixture-of-experts]]**：Qwen4-35B-A3B 有 256 個專家、每 token 啟用 8 個＋1 個共享，35B 總參數、3B active。
- **原生 1M token [[context-window]]**，內建視覺編碼器（[[multimodal]]），推論時可用 `reasoning_effort` 調整思考量（[[reasoning-models]]）。

## 時間軸
- 2026-12-30 — 發表 **Qwen-Image-3.5**（統一的文生圖／多輪編輯，最高 4.2MP、RGBA 透明、最多 10 張參考圖）與 **Qwen-Audio-4-TTS**（Artificial Analysis 英文語音榜第一，自報榜單）；與過去不同，兩者**未釋出開放權重**（Latent Space 二手彙整，未讀原始公告）。見 [[multimodal]]、[[open-weights]]。
- 2026-12-27 — 論文以 Qwen3.5-0.8B／4B 等為目標檢查點，測試 agent 直接改權重（WSP）；重測發現先前 MATH-500 7.9%→48.1% 的增益多半只是修好重複輸出。見 [[weight-space-programming]]。
- 2026-12-19 — Raschka 本機實測 Qwen4-35B-A3B（DGX Spark、llama.cpp Q4_K_M、8K context）：約 55 tokens/s vs 稠密 Qwen3.8-27B 的 11.5；prefill 快 2.5 倍；峰值 RAM 32.5 vs 20.2 GiB，主因是 20B 的 n-gram 表；用 `--lazy-mode` 降到 10.9 GiB、速度僅慢約 3.5–5%。見 [[linear-attention]]。
- 2026-12-09 — **Qwen-SVG**（Qwen-Image 團隊論文）：把文字、圖像、影片、音訊全部當「程式碼」生成——SVG（向量圖形）做圖像與動畫、字型／路徑做文字與書法、新的 CodeAudio（MDCT 餘弦係數＋JavaScript 渲染）做音訊；九種任務以示範呈現，未見統一量化基準。見 [[multimodal]]。
- 2026-12-11 — TRACE Act 討論以 Qwen4-35B-A3B 為例說明「總參數」計法：名稱的 35B 還不含 20B n-gram embedding 與 2B 多 token 預測；量化與 MoE 只啟用 3B 都不改變參數數（Latent Space 彙整；法案尚未成法）。見 [[open-weights]]。
- 2026-12-04 — **Qwen4-35B-A3B** 釋出（Apache-2.0）：自報 GPQA Diamond 86.9、Deep-SWE 61.8、Terminal-Bench 4.1 21.2；HN 962 分、HF Trending 第 1；[[transformers-library]] v5.26.0、[[llama-cpp]]（v1.1.1）、vLLM／SGLang 同日支援。前代為 Qwen3.8-Flash-Next。（模型卡數字，多為自報；未公開訓練細節。）
- 2025-09 — Qwen3Guard（即時 token 串流安全審查）等；官方部落格已搬到 qwen.ai/research。

## 相關頁面
[[linear-attention]]、[[mixture-of-experts]]、[[open-weights]]、[[ergo]]、[[updates/2026-12]]

## 來源
- raw/processed/2026-12/2026-12-13-qwen-svg.md
- raw/processed/2026-12/2026-12-04-qwen4-35b-a3b.md
- https://huggingface.co/Qwen/Qwen4-35B-A3B
- https://qwenlm.github.io/blog/
