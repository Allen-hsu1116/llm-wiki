---
url: https://commontraces.org/
source: Hacker News
published: 2026-12-21
fetched: 2026-12-21
---

## 摘要
commontraces 是眾包的真實 coding agent 工作紀錄（trace）資料集，貢獻者以 CC0 公有領域授權上傳，目的是讓開源社群與開放權重實驗室取得封閉實驗室靠自家產品就能蒐集的真實使用資料（HN 約 180 分）。

## 詳細筆記
- **運作**：建立帳號（不需 email）→ 安裝 CLI（shell／PowerShell／uv）→ 選擇要上傳的 session，可請 Claude Code、Codex、Pi 等 agent 協助挑選（依 commontraces.org/skill.md），或用終端機介面手動挑。每個 session 在本機先去除金鑰與個資，使用者審閱後才公開。網站提供搜尋、瀏覽與批次下載；可匿名發布，不儲存作者。
- **動機**：封閉實驗室能從產品使用中取得大量真實 agent 軌跡，開源社群極少，故形成資料落差。
- **現況**：首頁顯示最近上傳多為 Codex session，並標示步驟數與回饋數。專案原始碼在 GitHub（MonliH/commontraces），營運者未具名。
- **限制**：頁面未說明資料量、貢獻者數、去識別化的完整度與驗證方式，也未說明下架機制；這些都需看 FAQ 或原始碼確認。

## 出現的術語
- Trace（軌跡）：agent 一次工作的完整紀錄（提示、工具呼叫、輸出）。
- CC0：作者放棄權利的公有領域授權。

## 可能相關的 wiki 頁面
- [[llm-agent]]、[[open-weights]]、[[agent-harness]]、[[llm-monitoring]]
