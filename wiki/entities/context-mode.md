---
title: Context Mode
type: entity
tags: [open-source, coding-agent, mcp, context-management]
prerequisites: [context-window, agent-harness, mcp]
sources: [raw/processed/2026-12/2026-12-11-context-mode.md, https://github.com/mksglu/context-mode]
updated: 2026-12-11
---

# Context Mode

## 是什麼
Context Mode（mksglu/context-mode）是給 coding agent（Claude Code、Codex、Gemini CLI 等 11 種）用的本機外掛：把檔案、shell 與網頁抓取產生的大量輸出留在本機沙箱，只讓模型看到簡短結果，藉此省下 [[context-window]]。授權為 Elastic License 2.0（source-available）。

## 核心特色
- **攔截並改道**：用 hooks（工具呼叫前的攔截點）把大檔讀取、WebFetch、curl 導向沙箱工具 `ctx_execute`，只有腳本印出的內容進 context——類似「在伺服器端做完聚合，只回傳結果」而不是把整張表送給前端。
- **本機索引與檢索**：完整輸出存進每專案的 SQLite，用全文檢索（FTS5）加 BM25 排名與 Reciprocal Rank Fusion 融合，之後以 `ctx_search` 取回片段。
- **壓縮後接續**：記錄事件日誌，context 被壓縮（compaction）後用 ≤2,048 bytes 的狀態區塊讓 agent 續作。
- 以 [[mcp]] 工具形式提供（共 9 個），屬於 [[agent-harness]] 中「context 管理」層的外掛。

## 時間軸
- 2026-12-11 — 登上 GitHub Trending 日榜第 1（約 +469 星）；README 自報：中位 99.4% 輸出不進 context、一次除錯 session 281,261→3,266 bytes、hook 額外延遲 7.5–12.3 ms；約 3.67 萬星（專案自測／自報）。

> ⚠️ 待確認：最新版本號（頁面僅見範例 2.0.0-next.36），故未填 `version:`／`watch:`。

## 相關頁面
[[agent-harness]]、[[context-window]]、[[mcp]]、[[llm-agent]]、[[tool-use]]

## 來源
- https://github.com/mksglu/context-mode
- raw/processed/2026-12/2026-12-11-context-mode.md
