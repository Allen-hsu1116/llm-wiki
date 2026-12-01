---
url: https://www.requesty.ai/blog/claude-5-minute-prompt-cache
source: Hacker News (Requesty blog)
published: 2026-12-01
fetched: 2026-12-01
---

## 摘要
AI gateway 廠商 Requesty 分析 30 天 coding agent 流量，主張 Claude 預設 5 分鐘 prompt cache 讓開發者為「暫停」付出高成本：Claude 帳單 23.1% 花在重建過期快取，GPT 為 9.3%。

## 詳細筆記
- 資料：2026-10-24～11-22，涵蓋 Claude Code、OpenCode、Codex、Pi、Kilo。
- 價格結構相同：快取讀取 0.05× 輸入價、寫入 1.25×，每次讀取會刷新計時。差別在預設存活時間：Claude 5 分鐘（可選 1 小時，寫入 2.0×）；GPT-5.6 以後至少 30 分鐘（Responses API 可選 12 小時，2.5×）。
- 例：210k token 的 Opus session 休息 8 分鐘，下一輪由約 $0.04 的讀取變成約 $1.05 的寫入。
- 依休息長度：>30 分鐘兩者差不多（7.8% vs 8.5%）；5–30 分鐘 Claude 損失 15.2%、GPT 0.8%。實測 Claude 命中率在 5 分鐘後由約 98% 掉到 7% 以下；GPT 到約 27 分鐘仍約 96%。
- 把 session 重播成 30 分鐘 TTL，Claude 模擬損失降到 8.7%。中位數 Claude 團隊（月花費≥$100）損失 23.3%，GPT 團隊 7.8%。每次 5–30 分鐘暫停成本：Sonnet 5.5 約 $0.28、Opus 5.5 約 $0.86、GPT-6.1 Sol 約 $0.008；估每位開發者每月約 $23（Sonnet）／$69（Opus）。
- 緩解：keep-alive ping（約每 4.5 分鐘重送、max_tokens 0）淨省約 8–9%；第一次暫停後改 1 小時省 5–7%；一開始就全用 1 小時效果不一；暖快取中途升級 1 小時無節省。
- 作者建議：檢查自己的 log、短任務用預設、長主執行緒用 keep-alive、要求供應商公開預設 TTL。
- 限制：廠商自家流量與自家產品立場；結論勿過度推廣。

## 出現的術語
- prompt cache：把相同的提示前綴已算好的結果保留，之後便宜讀取
- TTL：快取存活時間

## 可能相關的 wiki 頁面
- [[kv-cache]]、[[claude-models]]、[[gpt]]、[[inference]]
