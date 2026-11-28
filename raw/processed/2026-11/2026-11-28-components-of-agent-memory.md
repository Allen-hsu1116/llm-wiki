---
url: https://www.anthropic.com/research/components-of-agent-memory
source: Anthropic Engineering
published: 2026-11-06
fetched: 2026-11-28
---

## 摘要
文章以人類海馬迴／新皮質的分工類比 agent 記憶：agent 於工作中記錄日誌，背景程序「dreaming」事後回顧日誌，修正錯誤並整理成結構化知識。文中以 CL-Bench 與 Pokémon Red 實驗說明各代模型的記憶行為差異。

## 重點
- agent memory 指跨 session 保留的經驗知識，不含權重更新、in-context learning 與 compaction。
- 寫筆記等於預測「之後會有用」；Fable 5 只存畫面看不到的資訊（策略、規則），比 Sonnet 3.7 存 413 個檔案的做法表現更好。
- 對強模型，說明記憶「用途」比規定「怎麼用」更好；硬性規則可能降低效益。
- dreaming 可修正錯誤筆記、建立 wiki；約 35 萬檔案評測中，wiki 單用準確率隨 dreaming session 由 2 增至 128 從 13% 升到 48%，wiki＋搜尋 61% 對比純搜尋 53%。
- 注入每次 session 的 context 須保持精簡；Claude Code auto memory 只載入 MEMORY.md 前 200 行或 25 KB。
- 開放問題：記憶寫入時機、時效性、以 transcript 搜尋為基底。

## 可能相關的 wiki 頁面
- [[agent-memory]]
