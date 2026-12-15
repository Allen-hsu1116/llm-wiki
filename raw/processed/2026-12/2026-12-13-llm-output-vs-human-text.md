---
url: https://www.sid.ai/research/llm-output-vs-human-text
source: Hacker News（SID Research，2026-11-14 論文）
published: 2026-11-14
fetched: 2026-12-13
---

## 摘要
SID 研究團隊估算全球 LLM 產生的輸出 token 量，並與人類累積的數位文字比較。結論：2026 年 LLM 約每 15 天產出相當於整個「可被搜尋引擎索引的公開網頁」的 token 數；到 2026 年底，LLM 累計輸出量約為所有人類數位文字的 1.7 倍。

## 詳細筆記
- 定義：「輸出 token」= 模型處理的總 token 扣掉輸入與快取 token。人類文字分兩池：公開網頁（約 0.6Q，Q = 10 的 15 次方）與私人數位文字（訊息、信件、文件等，約 8.1Q），合計約 8.7Q。
- 2026 年全球 LLM 處理 token 約 200–230Q，其中輸出約 6.5%，即約 15Q。作者用三種方法交叉驗證：(1) 自上而下，用 Anthropic S-1 揭露的 2026 上半年營收 163 億美元、推估全年約 550 億美元，配合 Ramp 觀察到 Anthropic 占 61% 支出，得全球 token 支出約 900 億美元，除以 OpenRouter 的平均單價每百萬 token 0.40 美元，得約 226Q；(2) 自下而上，加總 10 家供應商自報的 token 速率，下限約 206Q；(3) 第三方估計（Goldman Sachs、Exponential View、Epoch AI 等）落在 134–222Q。中國約占全球三分之二，但最不透明。
- 公開網頁大小：Common Crawl 已索引 1,040 億個獨特頁面，年增約 8%；抽樣 1,000 頁 FineWeb，平均每頁 1,747 token，推得 Common Crawl 約 182T token（上限）；Common Crawl 約只涵蓋公開網頁的 26%，故外推整個公開網頁約 602T。
- 結論與推論：LLM 2026 年輸出在 2 月初超過公開網頁總量、夏末超過私人文字總量。若輸出年增由 5 倍降到 3 倍，2027 約 44Q、2028 約 130Q（每 2 天一個公開網頁）。有趣的是 2024–2026 公開網頁年增率從 13% 降到 8%，而 LLM 輸出暴增，作者提出兩種解釋：自然飽和，或 LLM 輸出正在取代人類寫作。
- 限制：多為推估與外部資料外推，假設多；未剔除既有網頁中的 AI 文字（作者稱這使結論偏保守）。

## 出現的術語
- 輸出 token：模型生成的 token（相對於輸入的 prompt）。
- Common Crawl／FineWeb：公開網頁爬取資料集／其清理過濾後的英文版，常作預訓練資料。

## 可能相關的 wiki 頁面
- [[token]]、[[pretraining]]
