---
title: MiniMind
type: entity
tags: [open-source, training, education, small-model]
prerequisites: [pretraining, fine-tuning]
sources: [raw/processed/2026-11/2026-11-29-minimind.md, https://github.com/jingyaogong/minimind]
updated: 2026-11-29
---

# MiniMind

## 是什麼
MiniMind 是 GitHub 上的開源教學專案（Apache 2.0），讓人用一張消費級顯卡從零訓練約 6,400 萬參數（[[parameters]]）的迷你語言模型。作者宣稱在單張 NVIDIA 3090 上做一個 epoch 的 SFT（[[fine-tuning]] 的一種）約 2 小時、租 GPU 約 3 元人民幣。核心演算法用原生 PyTorch 寫，不藏在高階套件裡，適合當「LLM 訓練全流程」的讀碼教材。作者坦承模型本身很弱，主要價值是學習。

## 核心特色
- **完整流程**：[[pretraining]] → SFT（含工具呼叫範例）→ [[lora]] → [[distillation]]（黑箱與白箱）→ DPO（用成對偏好資料直接最佳化）→ RLAIF（以 AI 回饋做 [[reinforcement-learning]]，含 PPO／GRPO／CISPO）→ agentic RL（多輪工具使用，以整條軌跡計獎勵）。
- **模型**：稠密 minimind-3（約 64M；8 層、隱藏維度 768）與 [[mixture-of-experts]] 版 minimind-3-moe（總 198M、每 token 約 64M 啟用、4 專家 top-1）；詞表僅 6,400 個 [[token]] 以縮小嵌入層。
- **可匯出**到 Transformers、[[llama-cpp]]、Ollama、[[vllm]]、SGLang，並附 OpenAI 相容 API。

## 時間軸
- 2026-11-29 — 登上 GitHub Trending（當日 +355 星，總星數約 73k）；README 顯示已含 agentic RL 與 CISPO 等較新訓練流程。

## 相關頁面
[[pretraining]]、[[fine-tuning]]、[[reinforcement-learning]]、[[updates/2026-11]]

## 來源
- https://github.com/jingyaogong/minimind
- raw/processed/2026-11/2026-11-29-minimind.md
