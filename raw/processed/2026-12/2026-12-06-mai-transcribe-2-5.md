---
url: https://microsoft.ai/news/mai-transcribe-2-5/
source: Hacker News / Microsoft AI
published: 2026-12-03
fetched: 2026-12-06
---

## 摘要
Microsoft AI 發布語音辨識模型 MAI Transcribe 2.5，主打轉錄與說話者分離（diarization）更準更快，支援 65 種語言與最多 10,000 個關鍵字偏置，每小時音訊 $0.10。為 MAI Transcribe 1.5（06-02）、2（09-03）後的新版。

## 詳細筆記
功能：(1) 關鍵字偏置——單次請求可帶入最多 1 萬個詞（藥名、SKU、股票代號、法律術語），讓罕見詞第一次就轉對；(2) 說話者分離，用於會議摘要與醫病紀錄；(3) 逐字時間戳更精準；(4) 速度：一小時音訊不到 6 秒。
數據（微軟自報）：相對 MAI Transcribe 2，在前代支援的 60 種語言上 WER（詞錯誤率）相對降低 23%；FLEURS（64 語言）平均 WER 4.5%，排名第一，領先 Scribe v3、Gemini 3.5 Transcribe、GPT-Transcribe；複雜會議中 WDER（詞級說話者錯誤率）降 66%；David AI 排行榜（21 語言自然對話）第一；WildASR（噪音、口音等）錯誤率最低。位於 Artificial Analysis 準確度-延遲 Pareto 前緣，速度為 Scribe v3 的 7.5 倍、GPT-Transcribe 8.7 倍、Gemini 3.5 Transcribe 3.7 倍。
通路：Microsoft Foundry、OpenRouter、Microsoft Labs、Vercel AI Gateway。
限制：文章未揭露架構、訓練資料、模型大小；多數結果為微軟自報或其挑選的第三方榜單；WildASR 與完整 diarization 無原始數字。

## 出現的術語
- WER：Word Error Rate，辨識結果與正確文字的詞級錯誤比例。
- Diarization：判斷「誰在什麼時候說話」。
- Pareto 前緣：在準確度與延遲兩指標下沒有其他模型能同時更好的集合。

## 可能相關的 wiki 頁面
- [[microsoft-mai]]、[[multimodal]]、[[benchmark]]
