---
url: https://www.anthropic.com/research/building-strong-safety-evaluations
source: Anthropic Engineering
published: 2026-11-13
fetched: 2026-11-28
---

## 摘要
Anthropic 整理建構安全評測（safety evals）的經驗，借鏡心理學的再現性危機，涵蓋團隊組成、設計、執行與報告四個階段。

## 重點
- 需要方法專家與領域專家；安全評測常關閉防護運行，須 sandbox、盡量斷網、即時監控。
- 拒答率常不是正確指標；應同時衡量有害順從與對良性請求的過度拒答。
- 多輪評測：以專家撰寫的模擬使用者規格、另一模型扮演使用者，任一輪不當即判失敗。
- LLM grader 要用簡單、原子化 yes/no 標準，對照人工標註驗證，壞掉時要明確失敗。
- 事先註冊（preregistration）指標與門檻；多輪評測信賴區間可超過 ±10 點；記錄模型版本、設定與 prompt。
- 範例：原始 API 與含 system prompt 的消費產品設定差 34 點。提及 Inspect 與 Petri 工具。

## 可能相關的 wiki 頁面
- [[safety-evaluations]]
