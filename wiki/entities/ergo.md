---
title: Ergo（Amazon）
type: entity
tags: [model, open-weights, amazon, moe]
prerequisites: [mixture-of-experts, open-weights, inference]
sources: [raw/processed/2026-12/2026-12-02-amazon-ergo.md, https://latent.space/p/ainews-amazon-ergo-1-1t-a55b-new-us-open-weights-leader-beating-thinky/, https://huggingface.co/Amazon-FMR/Ergo]
updated: 2026-12-02
---

# Ergo（Amazon）

## 是什麼
Ergo 是 Amazon 於 2026-12 在 re:Invent 釋出的第一個開放權重（[[open-weights]]）大型語言模型，主打軟體工程與 agent 任務。它同時是 Amazon 自家晶片（Trainium）推論服務的展示品：Bedrock 上以 $1／$3 每百萬輸入／輸出 token 提供。

## 核心特色
- **[[mixture-of-experts]]**：1.1T（1.1 兆）總[[parameters]]，每個 token 只啟用 55B；支援最長 1M token 的 [[context-window]]。
- **多種精度**：權重提供 BF16、MXFP8、MXFP4（用更少位元存權重，見 [[quantization]]），並附 DSpark 草稿模型（speculative decoding：小模型先猜幾個 token、大模型一次驗證，類似分支預測）。
- **推理風格**：assistant 每回合都帶推理區塊（見 [[reasoning-models]]）；第三方指出達到同等分數需輸出約 139K token／題（GPT-6.1 Terra 約 11K），所以要看總成本而非單價。
- **授權**：可商用、微調、再散布；若以 MaaS 對外提供且營運者年營收超過 2,000 萬美元需另簽協議。

## 時間軸
- 2026-12-01 — 發布。Artificial Analysis Intelligence Index 38，為其比較範圍內最高的美國開放權重模型（僅次於 Kimi K3.1 Pro）；自報 DeepSWE 74.2%。Trainium3 上 >400 tok/s，Turbo 預覽（Trainium3SR）宣稱 2,200 tok/s。vLLM、SGLang、[[transformers-library]]（v5.25.0）當日支援。（多為廠商／社群自報）

## 相關頁面
- [[qwen]]（同日釋出的 Qwen4 為另一開放權重 MoE）、[[benchmark]]（AA Index v5）
- [[vllm]]、[[transformers-library]]、[[mixture-of-experts]]、[[open-weights]]、[[updates/2026-12]]

## 來源
- raw/processed/2026-12/2026-12-02-amazon-ergo.md
- https://latent.space/p/ainews-amazon-ergo-1-1t-a55b-new-us-open-weights-leader-beating-thinky/
- https://huggingface.co/Amazon-FMR/Ergo
