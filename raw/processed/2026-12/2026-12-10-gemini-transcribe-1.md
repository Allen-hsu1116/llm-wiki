---
url: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/
source: Hacker News / Google Blog
published: 2026-12-10
fetched: 2026-12-10
---

## 摘要
Google 發表兩個語音轉文字模型：Gemini Transcribe Live 1（即時串流）與 Gemini Transcribe 1（批次，音檔最長 8 小時）。兩者是 Gemini Audio 首批採新命名規則的模型。數據皆為 Google 自報。

## 詳細筆記
- **Transcribe Live 1**：為串流語音 agent 與電話通話（含 8kHz 電話音質）設計，擅長簡短、嘈雜的回覆與英數字代碼；支援 88 種語言。
- **Transcribe 1**：批次轉錄，音檔最長 8 小時，提供逐字時間戳；支援 93 種語言；最多分離 8 位說話者，但僅限 15 分鐘以內的錄音。
- 兩者都支援最多 1,000 個自訂詞彙（contextual biasing，讓模型偏向某些專有名詞），並回傳語言標籤。
- 自報成績：Voice Arena 串流類 Live 1 在字錯率（WER）與實體準確率排第一，預錄類排第三；Artificial Analysis 串流 WER 2.6%（第三）；非串流 Transcribe 1 WER 2.2%（前代 2.6%）；FLEURS 25 種主要語言中 19 種低於 5%；預錄音檔處理速度比 Gemini 3.5 Transcribe 快約 30%。
- 供應：Gemini API／AI Studio、企業版 Gemini、Gemini app、YouTube 自動字幕（含 Shorts）；Chrome 與 Google Antigravity 陸續開放；Pipecat、Agora、LiveKit、Stream 整合 Live 1。
- 文中未提價格與明確限制；批次模型不能串流、多說話者分離有長度限制。

## 出現的術語
- WER（word error rate）：字錯率，轉錄錯字的比例，越低越好。
- 串流 vs 批次：邊說邊轉 vs 整段檔案一次轉。

## 可能相關的 wiki 頁面
- [[gemini]]、[[google-deepmind]]、[[multimodal]]、[[transformers-library]]（Cohere ASR v2）
