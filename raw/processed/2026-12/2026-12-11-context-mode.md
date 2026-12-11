---
url: https://github.com/mksglu/context-mode
source: GitHub Trending
published: 2026-12-11
fetched: 2026-12-11
---

## 摘要
Context Mode 是給 coding agent 的本機外掛：把檔案讀取、shell、網頁抓取的大量輸出留在本機沙箱與 SQLite 索引，只把簡短結果回給模型，以節省 context window。當日 GitHub Trending 第 1（約 +469 星）。

## 詳細筆記
- **機制**：Hooks 攔截工具呼叫（讀超過 16,384 bytes 的整個檔案、WebFetch、curl 會被導向沙箱，並提示替代工具）；沙箱工具 `ctx_execute` 執行程式或指令，只有腳本印出的內容進 context（稱 Code Mode）；全文輸出存進每專案的 SQLite（`context.db`），用 FTS5 全文檢索（Porter stemming 表＋trigram 表）、以 BM25 排名並用 Reciprocal Rank Fusion 融合；事件日誌記錄提示、編輯與指令，context 壓縮（compaction）後以 ≤2,048 bytes 的狀態區塊透過 `ctx_resume` 接續。
- **介面**：9 個 MCP 工具（ctx_execute／batch／index／search／resume／stats／doctor／upgrade／purge）。支援 11 種 agent（Claude Code、Codex、Gemini CLI、OpenCode、Pi、Copilot CLI 等）；需 Node 24.15.0+；可由 Claude Code plugin marketplace 或 `npm i -g context-mode` 安裝。
- **專案自報數字**：36 個 ≥10 KB 的基準列中位數 99.4% 輸出不進 context；一次除錯 session 由 281,261 bytes 降到 3,266 bytes；1,039,898 bytes JSON 抓取回傳 393 bytes；hook 額外延遲 7.5–12.3 ms；README 稱約 3.67 萬星、110 萬 npm 下載。
- **隱私與授權**：宣稱零遙測；`ctx_execute` 以使用者權限在本機執行程式，建議保留 agent 的權限提示。另有付費託管的 Context Mode Gateway（請求經其伺服器）。授權為 Elastic License 2.0（source-available，禁止當託管服務轉售）。
- **限制**：數字皆為專案自測；頁面未顯示最新版號（範例提及 2.0.0-next.36）。

## 出現的術語
- context window：模型一次能讀入的 token 上限。
- compaction：context 將滿時把歷史壓縮成摘要。
- FTS5／BM25：SQLite 全文檢索模組／經典關鍵字相關度排名公式。
- Reciprocal Rank Fusion：把多種排名結果依名次倒數加權融合。

## 可能相關的 wiki 頁面
- [[context-window]]、[[agent-harness]]、[[mcp]]、[[llm-agent]]、[[tool-use]]
