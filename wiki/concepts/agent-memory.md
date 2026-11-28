---
title: Agent Memory（agent 記憶）與 Dreaming
type: concept
tags: [agent, memory, anthropic]
sources: [raw/processed/2026-11/2026-11-28-components-of-agent-memory.md]
updated: 2026-11-28
---

# Agent Memory

agent 跨 session 保留的經驗知識，以 agent 可讀取的 context（如檔案資料夾）儲存；不含權重更新、單次對話的 in-context learning 與 compaction。

## 重點
- **記錄與整理分工**：agent 工作時寫日誌／筆記，背景程序 **dreaming** 事後回顧日誌、修正錯誤並建立組織化知識（概念源自 Letta 與 UC Berkeley 的 sleep-time compute）。
- **顯著性**：寫筆記是預測未來有用。Fable 5 只存畫面看不到的資訊，在 Pokémon Red 贏得 4 徽章；Sonnet 3.7 存 413 個檔案僅 1 徽章。
- **引導方式**：對強模型說明記憶用途優於規定用法；硬規則（如只記失敗）可能降低效益。
- **Dreaming 的作用**：糾錯、建立 wiki、將高價值筆記提升到每次注入的 context（需保持精簡，Claude Code auto memory 只載入 MEMORY.md 前 200 行／25 KB）。
- 約 35 萬檔案評測：wiki 單用準確率 13%→48%（dreaming 2→128 sessions）；wiki＋搜尋 61%，純搜尋 53%。wiki 並非總是有益。
- 開放問題：寫入時機、時效性、transcript 搜尋作為基底層。

## 相關頁面
- [[claude-fable-5-2]]
- [[safety-evaluations]]

## 來源
- raw/processed/2026-11/2026-11-28-components-of-agent-memory.md
