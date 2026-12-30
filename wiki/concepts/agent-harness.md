---
title: Agent Harness 與 Context 管理
type: concept
tags: [agent, harness, context]
prerequisites: [llm-agent, context-window, tool-use]
sources: [raw/processed/2026-12/2026-12-25-rsibench.md, raw/processed/2026-12/2026-12-02-freehand-agent-harness.md, raw/processed/2026-12/2026-12-02-self-context.md, https://arxiv.org/abs/2612.02442, https://arxiv.org/abs/2612.01681]
updated: 2026-12-25
---

# Agent Harness 與 Context 管理

> 先備知識：[[llm-agent]]、[[context-window]]、[[tool-use]]

## 一句話說明
Harness 是包住模型的那層程式：把 context 送給模型、執行它要求的動作（呼叫工具）、把結果放回 context，如此迴圈。Codex、Claude Code、Gemini CLI 都是 harness。

## 為什麼需要它
模型本身只會「吃文字吐文字」。要讓它改程式、跑指令，需要有人負責執行與記帳。長任務還會遇到 context 有限（[[context-window]]）的問題，所以 harness 也要決定「記什麼、忘什麼」。

## 怎麼運作
一個 harness 每回合要回答三個問題：做什麼（策略：system prompt 規定流程）、怎麼做（執行：固定工具集、指令逾時）、記什麼（記憶：達門檻自動 compaction，把舊歷史壓成摘要）。類比：像框架決定了多少事——寫死設定的框架 vs. 把控制權交給你的函式庫。

近期兩條「把決定權還給模型」的路線：
- **Freehand**（2026-12，Microsoft Research Asia 等）：只給 shell（模型自訂逾時）、可編輯的歷史檔、用量儀表，提示僅約 200 字。11 種設定全面勝過各家第一方 harness，平均 +5.1 分、成本 −49%；但弱模型上預設流程仍較好（自報）。
- **Self-Context**（2026-12，廈門大學等）：模型維護一張「工作圖」記錄嘗試、發現與失敗原因，並用 fold／unfold 把歷史換成摘要、需要時還原，解決 compaction 不可逆的問題。Qwen3.6／3.8-27B 上較 vanilla +3.6／+5.7 個百分點（自報）。

## 優點與代價
- 優點：更少固定開銷、模型能依證據自行調整（例：自己決定等多久而非輪詢）。
- 代價：依賴模型夠強；權限、沙箱與預算仍須由 harness 把關；結果多為作者自報。

## 與相似方法的比較
- Compaction（harness 決定）vs. 自管理（模型決定）vs. 外部記憶（見 [[agent-memory]]）。

## 實例
- 2026-12-01 — Freehand、Self-Context 論文（見上）。
- 2026-12 HarnessTax（arXiv 2612.05657）：固定模型換 harness（Claude Code／Codex CLI／極簡 Pi），成功率標準差僅 1.8 點（換模型為 15.9 點），但成本中位差 1.33×、最高 5.1×；subagent 使成本 3–14× 卻無顯著增益；工具輸出截 2,000 token 省 14–26%。→ [[github-copilot]]（Fusion 以多模型調度降成本）、[[kimi]]。
- 2026-12 SearchEvo（arXiv 2612.15230）：凍結模型權重，讓 LLM 優化器分七層（3 個鎖定的評測層＋工具／證據記憶／迴圈控制／規劃 4 個可演化層）以「診斷–編輯–執行–閘門」迴圈演化搜尋 agent 的 harness；在 DRACO 盲測 DeepSeek-V4.1-Flash 66.2→77.2、Qwen3.5-9B 37.2→53.1，演化後 27B 勝過搭配六種外部 harness 的 552B（自報）。
- 2026-12-23 RSIBench：七個模型從同一個 Pi harness 出發自我改寫（5 輪、閘門把關），held-out 平均 +3.75 pp；只改執行控制模組（Agent Loop／Coding Session／Tool Runtime）的 run 全數進步（平均 +8.14 pp），只改提示較不穩（+1.87 pp）；Claude Opus 5 是唯一四領域皆進步者；30 輪長跑第 4 輪後幾乎無新修改被接受（自報，見 [[benchmark]]）。
- 2026-12 [[context-mode]]：把大量工具輸出留在本機 SQLite 與沙箱的外掛，自報中位 99.4% 輸出不佔 context。

## 相關頁面
- [[weight-space-programming]]（agent 改權重而非 harness）
- [[context-mode]]、[[llm-agent]]、[[agent-memory]]、[[context-window]]、[[tool-use]]、[[prompting]]

## 來源
- https://arxiv.org/abs/2612.15230
- https://github.com/mksglu/context-mode
- https://arxiv.org/abs/2612.02442
- https://arxiv.org/abs/2612.01681
