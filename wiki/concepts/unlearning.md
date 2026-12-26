---
title: Unlearning（遺忘）
type: concept
tags: [unlearning, safety, evaluation, fine-tuning]
prerequisites: [fine-tuning, lora, parameters]
sources: [raw/processed/2026-12/2026-12-10-erasure-index.md, https://arxiv.org/abs/2612.05870]
updated: 2026-12-26
---

# Unlearning（遺忘）

> 先備知識：[[fine-tuning]]、[[lora]]、[[parameters]]

## 一句話說明
Unlearning 是在模型訓練完後，想辦法讓它「忘掉」特定資料或知識（例如個資、受版權內容、危險知識），而不必從頭重訓。

## 為什麼需要它（它解決什麼問題）
重訓一個大模型要花數百萬美元，但資料被要求刪除、或發現訓練資料含危險內容時，又不能不處理。類比資料庫：你想 `DELETE` 一筆資料，但模型的知識分散在數十億個 [[parameters]]（權重）裡，沒有「刪除某一列」的指令。

## 怎麼運作
常見做法是在已訓練的模型上再微調（[[fine-tuning]]），目標是讓「要忘的資料」的答對機率下降、「要保留的資料」不受影響：
- **NPO／SimNPO／GradDiff**：對要忘的資料做反向（降低機率）的訓練，並加一項保留項防止模型整體壞掉。
- **RMU**：擾動模型中間層的內部表示，讓相關知識的激活變雜訊。
- 評測通常看：被忘的事實還答不答得出（recall）、其他知識還在不在。

## 優點與代價
- 優點：比重訓便宜得多。
- 代價：看起來忘了不等於真的忘了。《The Erasure Index》指出，多數方法只是把知識「壓抑」（suppressed）——模型不再說出，但資訊仍在權重內，稍微微調就能救回。

## 與相似方法的比較：壓抑 vs 抹除
| | 壓抑（suppression） | 抹除（erasure） |
|---|---|---|
| 一般基準測得 | 通過 | 通過 |
| 重新學回來的成本 | 很低（幾步就恢復） | 約等於學全新事實 |
| 風險 | 微調、提示攻擊可能復原 | 低 |

類比：壓抑像把檔案移到隱藏資料夾，抹除才是真的 `rm` 並覆寫磁碟。

Erasure Index（EI）把這個差別量化：用 rank 4 的 [[lora]] 把被忘事實救回 50% 召回所需步數，除以學一組虛構新事實同樣門檻的步數；EI≈1 為抹除，明顯小於 1 為壓抑。

## 實例
- 2026-12-24 — 論文 Did Your LLM Really Forget?（arXiv:2612.38888）：量測「後訓練是否讓模型忘記事實」時，單一事實的回憶在檢查點間大幅波動，但多數「忘了又想起來」可由取樣雜訊解釋；二元遺忘標籤在抽樣預算加倍時有 27.3% 會翻轉。作者提出以 Clopper–Pearson 區間計算的遺忘下界（單位 bit），1,024 次 rollout 下可認證部分事實的真實損失。測 Olmo-3-7B、SmolLM3-3B、K2-Horizon-7B（僅讀全文前段，自報）。
- 2026-12-05 — 論文 The Erasure Index（arXiv:2612.05870）：測 Llama-3.1 8B、Qwen-2.5 7B、Gemma-3 4B 與 9 種遺忘方法；24 個乾淨遺忘的設定中 15 個全種子皆為壓抑，沒有任何設定達到抹除；一個純提示的重複攻擊讓 RMU 檢查點的遺忘召回從 0.08 升到 0.78。限制：僅測事實問答與 4–8B 開放權重模型（自報）。

## 相關頁面
[[fine-tuning]]、[[lora]]、[[safety-evaluations]]、[[open-weights]]、[[benchmark]]

## 來源
- raw/processed/2026-12/2026-12-10-erasure-index.md
- https://arxiv.org/abs/2612.05870
- raw/processed/2026-12/2026-12-26-did-your-llm-really-forget.md
- https://arxiv.org/abs/2612.38888
