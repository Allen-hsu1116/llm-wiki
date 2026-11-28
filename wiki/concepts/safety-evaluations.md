---
title: Safety Evaluations（安全評測）
type: concept
tags: [safety, evaluation, anthropic]
sources: [raw/processed/2026-11/2026-11-28-building-strong-safety-evaluations.md]
updated: 2026-11-28
---

# Safety Evaluations

用來判斷模型是否可部署、需哪些防護的評測；Anthropic 整理出設計、執行、報告的實務原則。

## 重點
- 團隊需方法專家加領域專家；安全評測常關閉防護運行，需 sandbox 與即時監控。
- 拒答率常非正確指標，應同時量測有害順從與過度拒答。
- 多輪評測：模擬使用者模型＋任一輪不當即失敗；情境需基於真實使用資料並涵蓋多語言與多部署介面。
- LLM grader：原子化 yes/no 標準、對照人工標註、避免長度與自家模型偏好、失效時明確報錯。
- 事先註冊指標；複雜多輪評測至少約 100 題、單輪約 1,000 題；報告需含不確定性（多輪 CI 可超過 ±10 點）。
- 設定差異影響大：API 與含 system prompt 的產品設定相差 34 點。
- 提及工具：UK AI Security Institute 的 Inspect、Anthropic 的 Petri。

## 相關頁面
- [[claude-fable-5-2]]（其安全數據多為此類自評）
- [[agent-memory]]

## 來源
- raw/processed/2026-11/2026-11-28-building-strong-safety-evaluations.md
