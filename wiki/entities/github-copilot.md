---
title: GitHub Copilot
type: entity
tags: [tool, coding-agent, github, microsoft]
prerequisites: [llm-agent, agent-harness]
sources: [raw/processed/2026-12/2026-12-09-copilot-fusion.md, https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/]
updated: 2026-12-09
---

# GitHub Copilot

## 是什麼
GitHub（微軟旗下）的 AI 程式輔助產品，從程式補全發展為可自主改程式的 [[llm-agent]]。它不綁單一模型，而是在背後調度多家模型。本頁目前只記錄 Copilot Fusion，其餘歷史待補。

## 核心特色
- **Copilot Fusion（多模型 agent）**：每回合選一個「計畫」＝工作流程＋各角色模型與推理強度。三種流程：Single（單一模型）、Cascade（便宜模型先做，judge 打 1–5 分，低於 3 交給強模型修；judge 的概念見 [[llm-as-judge]]）、Critique（起草＋最多三個他家模型批評後修訂）。
- **成本與快取**：切換模型會讓新模型重新處理整段歷史而失去快取（類似 [[kv-cache]] 失效），所以由單一 root 模型擁有對話，預設不輕易換。
- Standard／High／Max 三檔；Max 允許 150+ 種計畫。

## 時間軸
- 2026-12-07 — Copilot Fusion 正式發布（前身 Project HydraFusion 研究預覽），所有 Copilot 方案可用。GitHub 自報：Fusion Max 在 Artificial Analysis Coding Agent Index v2.1 排第一（60 分，$4.13／任務；Claude Code＋Opus 5.5 為 58 分、$12.61），Terminal-Bench 4.1 達 71.2%（領先 5.4 點，評測總成本 $2.0k vs $4.7k／$16.5k）；cache 命中率 95%。至 2026-12-31 付費方案模型費 7 折。多輪對話任務沒有任何工作流勝過最佳單一模型。（廠商自報，見 [[benchmark]]）

## 相關頁面
- [[agent-harness]]、[[claude-models]]、[[benchmark]]、[[updates/2026-12]]

## 來源
- raw/processed/2026-12/2026-12-09-copilot-fusion.md
- https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/
