---
title: Microsoft MAI
type: entity
tags: [microsoft, speech, model-family]
prerequisites: [multimodal, benchmark]
sources: [raw/processed/2026-12/2026-12-06-mai-transcribe-2-5.md, https://microsoft.ai/news/mai-transcribe-2-5/, https://www.anthropic.com/research/measuring-capabilities-pacing-frontier]
updated: 2026-12-06
---

# Microsoft MAI

## 是什麼
MAI 是 Microsoft AI 團隊自家訓練的模型系列。wiki 目前僅記錄其語音辨識（把語音轉成文字）產品線 MAI Transcribe，並透過 Microsoft Foundry、OpenRouter、Vercel AI Gateway 等通路提供，以 API 計價。

## 核心特色
- 關鍵字偏置：單次請求帶入最多 10,000 個專有詞，改善醫療、法律、金融等術語辨識。
- 說話者分離（diarization，判斷誰在說話）與逐字時間戳，適合會議摘要。
- 評測多為微軟自報（FLEURS、David AI、WildASR；見 [[benchmark]]）。
- 同時也是第二家（OpenAI 之後）公開 pretraining loss 曲線的實驗室（Latent Space 轉述，見 [[pretraining]]）。

## 時間軸
- 2026-12-03 — MAI Transcribe 2.5：65 語言、$0.10／小時音訊、1 小時音訊不到 6 秒；相對 2 版 WER 相對降 23%、複雜會議 WDER 降 66%；FLEURS 64 語言平均 WER 4.5%（自報）。
- 2026-09-03 — MAI Transcribe 2。
- 2026-06-02 — MAI Transcribe 1.5。

## 相關頁面
[[multimodal]]、[[benchmark]]、[[pretraining]]、[[updates/2026-12]]

## 來源
- https://microsoft.ai/news/mai-transcribe-2-5/
- https://latent.space/p/ainews-anthropic-joins-openai-and-mai-to-shows-its-pretraining-curve/
