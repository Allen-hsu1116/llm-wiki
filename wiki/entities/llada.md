---
title: LLaDA（螞蟻集團 inclusionAI 的模型系列）
type: entity
tags: [ant-group, inclusionai, speech, diffusion, open-weights]
prerequisites: [mixture-of-experts, speculative-decoding, multimodal]
sources: [raw/processed/2026-12/2026-12-29-llada3-live.md, https://arxiv.org/abs/2612.44721, https://github.com/inclusionAI/LLaDA3.0-Live, https://huggingface.co/inclusionAI/LLaDA3.0-Live]
updated: 2026-12-29
---

# LLaDA（螞蟻集團 inclusionAI）

## 是什麼
LLaDA 是螞蟻集團旗下 inclusionAI 團隊的模型系列（名稱沿用「以擴散方式生成文字」的路線；擴散＝一次產生一整塊內容再反覆修正，而非逐字往下接）。目前 wiki 只記錄其中的語音對話模型 LLaDA3.0-Live。同團隊另有 Ling 系列（見 Hugging Face trending，僅略過未收錄）。

## 核心特色
- **全雙工語音對話**（full-duplex，像電話而非對講機）：同時聽與說，能處理停頓、應聲（「嗯」）與插話；聽、說、委派都排在同一條因果時間線上。屬 [[multimodal]] 語音應用。
- **Thinker–Talker 架構**：串流音訊編碼器＋79 億參數、1.3B 啟用的 [[mixture-of-experts]] 語言骨幹（Thinker）＋串流語音解碼器（Talker，首幀延遲約 10 ms，可控韻律、情緒、方言）。
- **非同步委派**：搜尋、操作電腦等任務交給背景 agent（如 Agent-Venus），對話不中斷，結果稍後整合進回答（見 [[llm-agent]]）。
- **自我推測式解碼**：同一骨幹同時訓練自回歸與區塊擴散目標；擴散路徑平行草擬、自回歸路徑驗證（見 [[speculative-decoding]]）。

## 時間軸
- 2026-12-28 — 發表 **LLaDA3.0-Live**（arXiv 2612.44721，開源）。自報：Artificial Analysis Intelligence Index「Conversational Dynamics」94.3（插話回應 600 ms、中斷後恢復 990 ms）、Full-Duplex-Bench v3 為 53，語音合成品質高於 GPT-Realtime-2。皆作者自報，未獨立驗證。

## 相關頁面
[[gemini]]（Live Duplex 1）、[[gpt]]（GPT-Live-1.2）、[[open-weights]]、[[updates/2026-12]]

## 來源
- https://arxiv.org/abs/2612.44721
- https://github.com/inclusionAI/LLaDA3.0-Live
- raw/processed/2026-12/2026-12-29-llada3-live.md
