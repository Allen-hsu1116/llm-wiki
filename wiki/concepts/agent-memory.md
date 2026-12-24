---
title: Agent Memory（agent 記憶）與 Dreaming
type: concept
tags: [agent, memory, anthropic]
prerequisites: [llm-agent, context-window, rag]
sources: [raw/processed/2026-11/2026-11-28-components-of-agent-memory.md, https://arxiv.org/abs/2504.13171]
updated: 2026-12-24
---

# Agent Memory（agent 記憶）與 Dreaming

> 先備知識：[[llm-agent]]、[[context-window]]、[[rag]]

## 一句話說明
agent 記憶是指 [[llm-agent]] 跨 session（跨次對話／任務）保留的經驗知識，以 agent 讀得到的形式（如檔案資料夾）儲存；背景程序「dreaming」則負責事後整理這些筆記。

## 為什麼需要它（它解決什麼問題）
LLM 本身沒有跨對話的記憶：每次呼叫只看得到 [[context-window]]（上下文視窗，一次能讀入的文字量）裡的內容，就像每次執行都從空的行程狀態啟動。要讓 agent 越用越懂專案、不重複犯錯，必須把「學到的東西」存到外部，下次再讀回來。

要先劃清範圍：此處的記憶**不含**權重更新（[[fine-tuning]]）、單次對話內的 in-context learning（看範例就會，見 [[prompting]]），以及 compaction（把過長對話壓縮摘要）。

## 怎麼運作
類比：白天寫日誌、晚上整理成知識庫。
1. **記錄**：agent 工作時寫日誌／筆記到檔案。寫筆記等於預測「之後會有用」。
2. **整理（dreaming）**：背景程序事後回顧日誌，修正錯誤、合併重複、建立組織化的知識（甚至一份 wiki）。概念源自 Letta 與 UC Berkeley 的 sleep-time compute（利用閒置時間預先運算）。
3. **載入**：把高價值筆記提升到每次都注入的 [[context-window]]，其餘由 agent 需要時搜尋。注入的部分須保持精簡：Claude Code 的 auto memory 只載入 MEMORY.md 的前 200 行或 25 KB。

關鍵發現（Anthropic 實驗）：
- **顯著性**：Fable 5 只存畫面看不到的資訊（策略、規則），在 Pokémon Red 贏得 4 個徽章；Sonnet 3.7 存了 413 個檔案卻只 1 個徽章。
- **引導方式**：對強模型，說明記憶「用途」比規定「怎麼用」更好；硬規則（如只記失敗）可能降低效益。
- 約 35 萬檔案的評測：wiki 單獨使用的準確率隨 dreaming 次數由 2 增至 128 個 session，從 13% 升到 48%；wiki＋搜尋為 61%，純搜尋為 53%。wiki 並非總是有益。

## 優點與代價
- 優點：跨 session 累積經驗；糾錯後品質提升；不用改模型權重。
- 代價：寫入時機、筆記時效性（過期資訊）難處理；注入太多會擠掉工作用的 context；整理需要額外運算。

## 與相似方法的比較
- [[rag]]（檢索增強生成）：RAG 通常檢索「外部文件」；agent memory 檢索的是「agent 自己的經驗」，且多了寫入與整理流程。兩者底層都可用搜尋。
- [[fine-tuning]]：把經驗烘進權重，成本高且難修正單一錯誤；筆記可隨時編輯。

## 實例
- 2026-12-22 — 論文 MemoraX W1：以 Qwen3.5-9B 微調專用「記憶寫入器」，SFT 後兩階段 RL（獎勵＝下游回答品質 − 長度懲罰），Efficient 版記憶 token 少 52.1%、QA 降 3.13 分；主要基準為私有，僅讀摘要，數據為作者自報。見 [[reinforcement-learning]]、[[distillation]]。
- 2026-11-06 — Anthropic 發表的實驗（上述數據），使用 [[claude-models]] 系列；其中 Pokémon Red 與 CL-Bench 為測試環境（數據為廠商自報）。
- 本 wiki 的維護方式（原始資料 → 編譯成互相連結的頁面）與 dreaming 的「整理成 wiki」精神類似。

> ⚠️ 待確認：開放問題——寫入時機、時效性、以 transcript 搜尋作為基底層，尚無定論。

## 相關頁面
- [[llm-agent]]、[[rag]]、[[context-window]]、[[tool-use]]
- [[claude-models]]、[[safety-evaluations]]

## 來源
- raw/processed/2026-11/2026-11-28-components-of-agent-memory.md
- https://arxiv.org/abs/2504.13171 （Sleep-time Compute）
