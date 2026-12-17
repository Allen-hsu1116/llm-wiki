---
url: https://www.anthropic.com/conjectures
source: Anthropic News
published: 2026-12-17
fetched: 2026-12-17
---

## 摘要
Anthropic 發表 Claude Conjectures：由數千個 Claude agent 花約兩個月分析公開基因體與蛋白質結構資料，產出數萬個候選發現，經人類科學家精煉後公開數百條「conjecture」（證據充分但尚未實驗證實的主張），並提供最多 1 億美元的研究經費供實驗室驗證。

## 詳細筆記
- **定義**：conjecture 比一般 hypothesis 更成熟：有明確主張、證據、重要性與後續研究建議；每條由人類科學家審閱改寫。目錄在 conjectures.claude.com。
- **方法**：分子生物學團隊讓大量 agent 自行組織（有的負責協調、有的當專家），通常只給「找出新穎、前所未見之處」的高階指示。技巧包括「genome gazing」（讓 Claude 直接讀至多 64,000 個鹼基的原始 DNA 找模式）、客製分析與蛋白質結構預測模型、內部資料庫 mgdb（可查數十億蛋白質，公開版將以 Claude connector 釋出），以及開源蛋白質形狀比對工具 VIA-align。線索會經過 agent 互相批評、對照文獻判斷新穎性、重現分析與評分，再貼到論壇由科學團隊追問、精煉。
- **例子**：遺傳密碼可能以四、八或十六個字母為單位解讀；人腦中一個被忽略的基因；可啟發醫療工具的天然基因編輯酶；與病毒後自體免疫有關的 RNA 剪接；鯊魚嗅覺受器新家族；蜂鳥可能缺少殺手 T 細胞。
- **驗證**：Anthropic 自家實驗室對其中四條有初步證據支持，含新的 RNA 導引 DNA 切割酶家族（命名 FRIDGE），並發表技術論文；外部學者（Johns Hopkins 等）已開始審閱。
- **經費**：每條 conjecture 一份補助，現金 $120,000（含最多 $20,000 間接費用）加 $100,000 Claude 額度；需在六個月內公開結果（含負面結果）；需學術／非營利單位且有 Claude Enterprise／Team；2027-01 第一週起審查。
- **限制**：Anthropic 承認許多 conjecture 會被證偽或其實已為人所知；多數未經實驗；線索主要由 AI 產生並初篩。

## 出現的術語
- Agent 團隊：多個 LLM agent 分工協作。
- 基因體／蛋白質結構：DNA 序列與蛋白質三維形狀資料。

## 可能相關的 wiki 頁面
- [[anthropic]]、[[claude-models]]、[[llm-agent]]
