---
url: https://blog.voyageai.com/2026/12/15/way-faster-lossless-compression-with-llms/
source: Hacker News（Voyage AI 部落格）
published: 2026-12-15
fetched: 2026-12-16
---

## 摘要
Voyage AI 開源 ilogs，用小型語言模型加算術編碼（arithmetic coding）做無損文字壓縮，專攻 agent 日誌。自報比最強的傳統壓縮器 paq8px -8 快 26 倍、壓縮率好 1.4 倍。

## 詳細筆記
- **動機**：LLM 預測下一個 token 越準，編碼所需位元越少，所以能壓得很小；但既有 LLM 壓縮器每 GB 要數小時到數週（H100）。agent 日誌暴增、需保留供稽核，所以壓縮有價值。
- **原理**：模型為下一個 token 給機率，算術編碼器把機率轉成接近最佳的位元流。壓縮時整份輸入已知，可平行評分；解壓必須逐 token 重新產生機率，是瓶頸。
- **模型**：以 Qwen3-0.6B-Base 為起點，用剪枝加蒸餾把 28 層砍到 13 層，再用 59 億 token（65 個來源，偏 agent 日誌、系統日誌）微調。多數層只看最近 53 個 token；4,096 個常見 token 對字典讓一步編兩個 token；權重、激活與快取用整數運算；另有較慢但壓縮率高的 ilogs-lm-long（20 層）。
- **引擎**：長重複（≥48 token）改成參照前文；時間戳、hex、UUID、base64 丟給 LZMA 側串流；必要時混入 n-gram 模型。**推測式解壓**：指令重複出現時，解碼器預先草擬最多 8 個接續 token，GPU 一次驗證。輸入切成最長 16K token 的段，數千段同時解碼。自訂 Triton 推論引擎（宣稱優於 vLLM）、GPU 上直接做算術編碼、CUDA graph、整數運算確保跨機器位元一致。
- **數字**：評測集為 6 個 coding session 日誌（OpenCode、Claude Code、Codex）加 8 段 1MB 維基百科，結果外推到 1GB。10× 壓縮率時比能達到同率的最快基準快 138 倍。每 GB（8K 段）完整版 12.6× 壓縮率、約 19.2 分鐘；不用壓縮引擎 10.6×、26.4 分；不用自訂核心（改用 vLLM）30.6 分；未修改基底模型 13.2× 但 349 分。H100 與 Apple M5 Max 產生的壓縮檔位元組一致（7 項測試）；外推時間誤差約 10%。
- **限制**：仍比 gzip 慢很多，尤其無 GPU；適合寫一次、很少讀的資料；約 400 MB 模型為固定成本；針對文字，數值日誌與 Loghub 系統日誌輸給專用壓縮器；基準比較部分只跑子集。

## 出現的術語
- 無損壓縮：解壓後與原檔完全相同。
- 算術編碼：依機率分配位元的編碼法。
- 推測式解碼：小草稿先猜、大模型一次驗證。
- 剪枝：移除不重要的層或權重。

## 可能相關的 wiki 頁面
- [[llm-compression]]、[[speculative-decoding]]、[[distillation]]、[[quantization]]、[[llm-agent]]、[[vllm]]
