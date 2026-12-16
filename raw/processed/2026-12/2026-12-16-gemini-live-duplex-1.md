---
url: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/
source: Google DeepMind Blog
published: 2026-12-16
fetched: 2026-12-16
---

## 摘要
Google 發布兩個即時語音／視訊對話模型：Gemini Live 1（正式量產的對話模型）與 Gemini Live Duplex 1（Google 首個全雙工模型，能同時看、聽、說）。兩者建立在 Gemini 4 Live 基礎上，沿用 Transcribe 1 的新命名規則。數據皆為 Google 自報。

## 詳細筆記
- **Gemini Live 1**：面向全球規模語音 agent，支援 70+ 語言、2,000+ 種聲音；在多步驟工具呼叫期間會邊推理邊「旁白」，不再重複罐頭語句。Sierra 的 Tau-Bench 3.0 Voice 任務完成率 88.0%（前代 79.2%）。
- **Gemini Live Duplex 1**：全雙工（full-duplex，像電話一樣兩邊可同時說話）。能在使用者講話時給短回應（嗯、對）、發現錯誤時插話、對鏡頭畫面做反應。主要針對英文最佳化，同樣有 2,000+ 聲音。架構上同時處理三條不中斷的串流：使用者影像、使用者音訊、模型自己的語音，所以說話時仍持續看與聽。示範包括邊看使用者畫圖邊猜。
- **評測**：Artificial Analysis Speech-to-Speech Index，Duplex 1 第 1、Live 1 第 3；Hume 的 Real World VoiceEQ 排行兩者領先；Full-Duplex-Bench v1.5（測打斷、聆聽訊號、背景語音）Duplex 1 平均 88.4%。Google 另提出 LiveAV-Bench（測輪流發言、打斷、影片串流問答、螢幕理解、場景變換時抗視覺幻覺）並附論文。
- **產品與價格**：Live 1 驅動 Gemini app 行動版 Live 大更新（可在使用者掛斷後繼續完成任務、同時處理多個小待辦）。兩模型支援隱式 context caching，快取輸入 token 折扣 95%。
- **取得方式**：Google AI Studio、Live Interactions API（WebRTC／WebSocket）；Duplex 1 支援非同步工具呼叫與 Google Search grounding；Live 1 也在 Gemini API。Agora、LiveKit、Pipecat、Vercel 等平台支援。
- **安全**：全雙工與連續視訊帶來新風險（例如聆聽用的短應聲可能看似同意有害內容）；Google 調整評測與護欄；所有音訊含 SynthID 浮水印。
- **限制**：Gemini app 體驗限 18 歲以上；各裝置／地區供應不同；Duplex 1 非英文表現可能較差。

## 出現的術語
- 全雙工（full-duplex）：雙方可同時說話與聽，不必輪流。
- SynthID：Google 在 AI 生成內容中嵌入的不可察覺浮水印。
- 隱式 context caching：系統自動重用重複前綴的已算結果，對應 KV cache 的商用折扣。
- Tau-Bench：測 agent 完成客服類任務的基準。

## 可能相關的 wiki 頁面
- [[gemini]]、[[multimodal]]、[[kv-cache]]、[[benchmark]]
