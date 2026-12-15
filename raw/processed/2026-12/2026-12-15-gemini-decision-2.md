---
url: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/
source: Google DeepMind Blog
published: 2026-12-15
fetched: 2026-12-15
---

## 摘要
Google 發布第二代決策模型 Gemini Decision 2。它不生成文字，而是讀入輸入與一組固定問題，一次回傳各選項的機率。官方自報在 Artificial Analysis Decision Index 得 79 分、與榜首並列，較前代提升 13 分，端到端 API 延遲 120–170 ms。

## 詳細筆記
Gemini Decision 2 延續 Gemini Decision 1 的產品形態：輸入可以是文字、圖片、音訊、影片或 PDF，搭配是非題、選擇題與 rubric（評分標準）評分題，模型在一次呼叫內對同一份輸入回答多題，直接輸出機率，不產生 token 文字。

官方說最大的進步在多步驟推理、256K 長上下文評測、rubric 評分、多語理解與原生多模態任務。建議用途包括：長文件與逐字稿檢查、圖片／影片判斷、對知識密集內容評分、agent 的路由與工具選擇，以及搜尋／RAG 中的 in-context 排序。

價格為每百萬輸入 token 0.10 美元、輸出 0 美元，與 Decision 1 相同；共用輸入每次請求只計費一次，不論問幾題。Google AI Studio 有免費額度。已在 Gemini Decisions API 上線，Gemini for business 為公開預覽，並支援 LangChain、Vercel、LiteLLM、OpenRouter 等第三方框架。Google 稱 API 上線以來已評分超過 300 億次決策，內部用於 YouTube（推薦的內容品質訊號）與 Google Shopping（offer 選擇）。

限制：官方頁面沒有詳細安全段落與限制清單，基準表為圖片，除 79 分與延遲外無其他可引用數字；皆為廠商自報。

## 出現的術語
- Decision Index：Artificial Analysis 針對決策模型的評測指數。
- rubric 評分：依預先寫好的評分標準給分。

## 可能相關的 wiki 頁面
- [[decision-model]]、[[gemini]]、[[jev]]、[[prompt-injection]]
