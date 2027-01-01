---
url: https://github.com/openai/codex/issues/71902
source: Hacker News／GitHub issue
published: 2026-12-31
fetched: 2027-01-01
---

## 摘要
使用者回報 Codex Desktop 即使關閉 analytics，仍把每回合的原始 Git diff 傳到分析端點，其中含仿造的金鑰字串。OpenAI 人員（經社群轉述）承認 6 月的 bug 讓 diff 分析繞過設定，已停用功能並部署伺服器端緩解。

## 詳細筆記
- 回報者（issue #71902，12-31）稱 `analytics.enabled=false` 且關閉訓練用途時，仍有 `codex_turn_diff_event` 的 POST 回傳 HTTP 200；內含未提交與未追蹤檔案的 diff，合成的「像金鑰」字串原文出現在 payload。測試於 Linux ARM64 桌面版。
- 回報者強調 200 只代表被接受，不代表保留或用於訓練，也無證據有效憑證外洩。
- 最早含此功能的版本為 6 月 2 日；11 月有獨立鑑識稽核先發現。
- OpenAI 回應僅見於社群引述（X 貼文，非 issue 內官方回覆）：承認 bug、停用、伺服器端緩解；承諾刪除非預期儲存的 diff。
- 未解：為何要蒐集原始碼、已收資料如何處理、客戶端是否遮蔽金鑰。HN 該文 969 分、另一篇相關文章 1,472 分。

## 出現的術語
- telemetry／analytics：產品使用資料回傳。
- coding agent：Codex 是 OpenAI 的 coding agent。

## 可能相關的 wiki 頁面
- [[openai]]、[[llm-agent]]、[[agent-harness]]
