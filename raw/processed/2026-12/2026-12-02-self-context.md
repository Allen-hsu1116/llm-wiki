---
url: https://arxiv.org/abs/2612.01681
source: Hugging Face Daily Papers（16 upvotes）
published: 2026-12-01
fetched: 2026-12-02
---

## 摘要
廈門大學等人的 Self-Context 是夾在 LLM 與原生 harness 之間的外掛框架，讓模型自己管理 context：用可編輯的「工作圖」記錄探索與發現，並用 fold／unfold 把歷史換成摘要、需要時還原。

## 詳細筆記
- 問題：長任務中 (i) 工具結果等雜訊累積，淹沒關鍵資訊；(ii) compaction 不可逆，丟失哪些做法失敗及其證據，導致 agent 重試已被否決的路線。
- 方法：Graph management——模型在工作圖中記錄每次嘗試與發現、失敗原因，並可隨證據更新結論。History management——fold 把一段歷史換成摘要筆記，unfold 還原原文。模型在輸出任務動作的同時產生編輯操作，框架據此組出下一輪 context；原 harness 只負責執行工具，模型參數不變。
- 實驗：BrowseComp-Plus（搜尋）、Terminal-Bench 2.1（程式）、QwenClawBench（工作）三任務；Qwen3.6-27B 與 Qwen3.8-27B 兩個骨幹。多數基線反而低於 vanilla harness；Self-Context 得 51.4% 與 69.8%，分別高出 vanilla 3.6 與 5.7 個百分點。消融顯示圖與歷史管理缺一不可。
- 備註：僅讀到 arXiv HTML 前段（引言、相關工作與主要結果摘要），實驗細節表格未細讀。

## 出現的術語
- Context 自管理：由模型而非 harness 決定保留什麼。
- ReAct：交替推理與行動並累積歷史的 agent 範式。

## 可能相關的 wiki 頁面
- [[agent-harness]]、[[agent-memory]]、[[context-window]]、[[llm-agent]]
