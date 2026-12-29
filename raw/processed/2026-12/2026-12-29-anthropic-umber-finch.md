---
url: https://www.theverge.com/ai-artificial-intelligence/1063167/anthropic-claude-umber-finch-module-device-scanner
source: Hacker News（The Verge；輔以 Latent Space AINews 12-28）
published: 2026-12-29
fetched: 2026-12-29
---

## 摘要
一位開發者發現 Claude Desktop 內有未揭露的加密模組「Umber Finch」，會對本機做 153 項系統查詢、產生 136 欄的報告。Anthropic 承認這是 12-15 至 12-27 在不到 10% 的 Free／Pro／Max／Ultra 帳號上做的「防詐測試」，已停止、移除程式碼並刪除資料。事件在社群引發 #DeClaude 反彈（HN 當日 621 分）。

## 詳細筆記
- 發現：開發者 WildVariable 在離線的 Windows 測試中逆向出該模組，查詢內容涵蓋硬體規格、資安軟體，甚至使用者活動（The Verge 的描述）。
- Anthropic 說法（引述自 Verge／Latent Space）：這是「fraud prevention test」，針對帳號濫用激增（建立假帳號後轉賣給不在支援地區或已被封鎖的人）。收集裝置識別碼、防毒狀態、是否用 VPN／proxy；表示「沒有讀取對話、文件或你輸入的內容」。Team、Enterprise、API 與終端機的 Claude Code 不在範圍。
- Anthropic 承認程式碼「比測試所需更廣，可能允許存取我們並未收集的資料」，承諾日後更透明；已更新支援文件，建議使用者更新到最新版以移除殘留程式碼。
- 社群反應（Latent Space 12-28）：HN 前 22 名有 5 則與 Anthropic 有關，包含取消 Claude 的指南（797 分）、偵測殘留痕跡的工具、「Wall of Shame」網站等；swyx 認為單看每件都可能反應過度（許多 Windows 應用也收集類似訊號防濫用），但合起來是情緒轉向。同篇稱 Anthropic 近期因研究防護政策已遭批評，並提到市值 2 兆美元（二手說法，未查證）。
- 限制：Verge 與 Latent Space 為二手來源；未讀 Anthropic 原始支援文件。

## 出現的術語
- 防詐／帳號濫用：偵測假帳號與轉賣帳號。
- 遙測（telemetry）：軟體回傳的使用與裝置資料。

## 可能相關的 wiki 頁面
- [[anthropic]]、[[claude-models]]
