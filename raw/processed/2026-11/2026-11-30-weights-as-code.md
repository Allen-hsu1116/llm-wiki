---
url: https://weights-as-code.pages.dev/
source: Hacker News
published: 2026-11-30
fetched: 2026-11-30
---

## 摘要
獨立研究者 Youngseong Kim 的預印本：讓 LLM（頁面稱由 Gemini 4 Neon 設計）寫程式，把 318 億 token 語料統計編譯成凍結的稀疏查表庫，再訓練小型 Transformer 去讀它，並附一個無需訓練即可寫入新事實的外部編輯層。

## 詳細筆記
架構三部分：(1) 編譯器——LLM 寫的程式讀取 31.8B token 的 FineWeb-Edu，產出 7.96 GiB 的表（佔模型儲存超過 97%），此階段無梯度更新；(2) 103M 參數 Transformer 在凍結表上訓練 10B token（單 GPU），在第 4 層後以 Engram 區塊讀表，並在輸出 logits 做 gated fusion；(3) 事後編輯層。表含 18 個通道、六組：n-gram（前 1–5 token）、skip-gram、同義詞、概念關聯、規則，以及讀當前文件的 in-context 通道；每個通道回傳少量帶分數的下一 token 候選，網路只需學會各通道何時可信。

結果（作者自測）：2,000 篇 FineWeb-Edu 留出文件、上下文 1,024，word-level perplexity 46.4，對照同參數量無表模型 52.1（約低 11%）；作者用 Kaplan 縮放律估計約等於網路大 1.5 倍（估計，非實測）。表越大 perplexity 越低，尚未見飽和。十項 zero-shot 平均 +1.2 點。連續 10,000 次 WikiBigEdit 編輯：被編輯問題答對 99.9%、改寫問法 97.4%、無關答案保持 98.2%、perplexity 變化 0.003%、每筆約 12 ms；fine-tuning 與 LoRA 最多回憶 36.3% 且 perplexity 超過 1,000。編輯層只在主詞逐字出現於最近 64 token 且隱藏狀態與 key 的 cosine 相似度 ≥0.93 時觸發，並把答案 token 的 logit 提高到比當前最高高 1.5。限制：比對狹窄、規模小、單人預印本、數字皆自報。

## 出現的術語
- n-gram：統計連續 N 個 token 後面常接什麼
- perplexity：預測文字的平均驚訝程度，越低越好
- model editing：不重訓直接改模型所知事實

## 可能相關的 wiki 頁面
- [[pretraining]]、[[fine-tuning]]、[[lora]]、[[hidden-state]]、[[gemini]]
