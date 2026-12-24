---
title: Nvidia（Nemotron 與開放模型策略）
type: entity
tags: [company, nvidia, open-weights, nemotron]
prerequisites: [open-weights, pretraining]
sources: [raw/processed/2026-12/2026-12-24-nvidia-frontier-model-company.md, https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda, https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview]
updated: 2026-12-24
---

# Nvidia（Nemotron 與開放模型策略）

## 是什麼
Nvidia 是 AI 晶片（GPU）與運算平台公司，近年也釋出自家的開放模型。2026-12 CEO 黃仁勳公開表示 Nvidia 要成為「前沿 AI 模型公司」。本頁聚焦它的模型策略，不含晶片產品。

## 核心特色
- 五條開放模型線：Nemotron（語言）、Cosmos（物理 AI）、Groot（人形機器人）、Alpamayo（自駕）、BioNeMo（生物）。
- 語言模型採「聯盟」：由 Perplexity、Mistral、Cognition 等夥伴在 Nvidia 的基礎模型上做微調與 [[reinforcement-learning]]（後訓練），而非 Nvidia 自己追通用模型第一。
- 與 [[mistral]] 共同預訓練（[[pretraining]]）Mistral 5 Nano／Flash 的 [[open-weights]] 預覽（Nemotron Coalition）。

## 時間軸
- 2026-12-22 — 黃仁勳於 No Priors podcast 表示 Nvidia「會是前沿 AI 模型公司」；稱 Nemotron-4 會讓它非常接近前沿，通用模型仍預期由 OpenAI、Anthropic、Google、xAI 領先；另提及設首席合規長、晶片改租賃並全程監控。（單一二手來源，多為本人說法）
- 2026-12-17 — Mistral 5 Nano（95B 總參數、6.7B 啟動）與 Flash（422B）開放權重預覽，由 Mistral 與 Nemotron 團隊共同預訓練（見 [[mistral]]）。

## 相關頁面
- [[mistral]]、[[open-weights]]、[[updates/2026-12]]

## 來源
- https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda
- https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview
- raw/processed/2026-12/2026-12-24-nvidia-frontier-model-company.md
