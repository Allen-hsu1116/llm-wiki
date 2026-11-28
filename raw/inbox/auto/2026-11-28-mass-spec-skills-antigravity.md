---
url: https://deepmind.google/blog/interpreting-mass-spectra-with-google-antigravity/
source: Google DeepMind Blog
published: 2026-11-24
fetched: 2026-11-28
---

## 摘要
DeepMind 為 Google Antigravity（agent 開發環境）推出 Mass Spec Skills：一組與分析化學家共同設計的 skills，讓 Gemini agent 串接既有質譜軟體與化學資料庫，從未註解的質譜推論分子結構。在 100 個化合物的測試中，加上 skills 後所有模型準確率約 97%，輕量的 Gemini 3.8 Flash 也追平前沿模型。

## 詳細筆記
問題：質譜量到的是質量與碎片而非結構；譜庫比對只能註解約 5% 的譜（人體樣本約 10%），其餘稱為質譜「暗物質」，許多分子在化學資料庫中存在但沒有參考譜，只能由碎片離子推論。工作流程：(1) 前處理譜（找前驅離子、去背景雜訊）；(2) 搜尋譜庫；(3) 推導分子式並從資料庫取候選結構；(4) 以觀測到的碎片峰交叉驗證並重排候選。工具包括 matchms、GNPS、MoNA、SIRIUS、MAGMa、MetFrag、PubChem、RDKit。每階段可單獨呼叫。

範例：前驅離子 m/z 395.1387，agent 把 1,761 個原始峰濾成 19 個，定出分子式 C20H21ClN6O，對 845 個 PubChem 異構物評分，最高者解釋 14/19 峰（97.7% 碎片強度），並以碎片路徑測試排除醯胺類的次高候選，得出尿素連結結構。評測：Enamine REAL MS/MS（MoNA）100 個化合物，每譜三次嘗試、每次一小時。無網路也無 skills：所有模型低於 4%；只有網路：前沿模型漏掉約 1/4～1/3，輕量模型漏掉逾 3/4（自寫搜尋腳本脆弱）；網路＋skills：全部約 97%。skills 也降低生成 token：Flash 近 4 倍、Argon 約一半、Carbon 近 1/5。限制：鏡像異構物與部分近似異構物碎片幾乎相同，需保留時間、離子淌度或 NMR；資料庫中不存在的新分子無法確認；科學判斷仍由人負責。DeepMind 並提供最高用量方案六個月給 1 萬名科學家。數據為廠商自報。

## 出現的術語
- skill：agent 可載入的領域工作流程與工具封裝。
- 質譜（mass spectrometry）：量測分子質量與碎片的分析技術。

## 可能相關的 wiki 頁面
- [[gemini]]、[[llm-agent]]、[[google-deepmind]]
