---
title: 潛在知識（Latent Knowledge）
type: concept
tags: [interpretability, probing, evaluation]
prerequisites: [hidden-state, hallucination, prompting]
sources: [raw/processed/2026-12/2026-12-27-goodfire-models-know-when-cheating.md, https://latent.space/p/goodfire-2/, raw/processed/2026-12/2026-12-11-latent-knowledge-review.md, https://arxiv.org/abs/2612.17246]
updated: 2026-12-27
---

# 潛在知識（Latent Knowledge）

> 先備知識：[[hidden-state]]、[[hallucination]]、[[prompting]]

## 一句話說明
模型「學過、但在某些問法或條件下表達不出來或用不上」的知識；研究它的重點是分辨「沒存」與「存了但取不到」。

## 為什麼需要它（它解決什麼問題）
同一個事實，換個問法模型就可能答錯；視覺問答模型可能根本沒看圖也答對。若不分清楚，我們會誤判模型「不懂」，或誤信它「懂」。類比：資料庫裡有資料，但索引壞了，查詢查不到，不代表資料不存在。

## 怎麼運作
2026-12 的綜述（arXiv 2612.17246）以四個維度比較各項研究：**知識內容**（事實、關係、程序）、**內部載體**（向量表示、參數、路徑）、**研究操作**（比較、讀取、修改、轉移）、**驗證證據**（結果加控制組）。常見手法：
- **Probing（探針）**：在 [[hidden-state]] 上訓練小分類器，看資訊是否可讀出。
- **行為對照**：改寫問法、拿掉圖片，看答案變不變。
- **因果干預**：把某處內部狀態換掉，看輸出是否跟著改（如 Othello-GPT 改棋盤狀態後預測走法隨之改變）。
- **引出與轉移**：用 prompt 或讀出層取出知識，或把一個模型的知識經橋接層交給另一個模型。

## 優點與代價
綜述歸納的五點警示：換句話說有效代表「取用」問題；可解碼不等於被使用（探針在隨機標籤上也能達 92.8%）；能還原回答的層不一定是適合編輯事實的位置；進步可能來自提示線索而非新知識；知識轉移要驗證接收端是否在新輸入上仍有效、不再需要捐贈者。

## 與相似方法的比較
- [[distillation]] 的 dark knowledge（教師輸出機率分布中的隱含資訊）是潛在知識的一種；[[unlearning]] 則要驗證「抹除」而非「壓抑」，兩者都需要分辨取不到與不存在。

## 實例
- 2026-12 綜述的量化範例：LPAQA 只靠挑 prompt 使 BERT-base 事實準確率 31.1%→34.1%；LLaVA-v1.5-7B 在所有選項輪替下全對僅 62.5%，比單次低 11.2 點；subliminal learning 中學生從教師產生的數字序列學到其偏好（數字皆為論文自報／引用）。

- 2026-12-26 — Goodfire CTO 訪談（Latent Space，僅讀節目介紹）：以 probe 讀活化抓到「模型考慮作弊」的時刻，從該時刻重播 Kimi K3，28.6% 嘗試 hack，對照組 1.1%，主張模型「知道自己在作弊」；屬於內部狀態含有行為相關資訊的證據，但為訪談自述，非論文結果（見 [[safety-evaluations]]）。

## 相關頁面
[[hidden-state]]、[[hallucination]]、[[unlearning]]、[[distillation]]、[[weight-space-models]]

## 來源
- https://arxiv.org/abs/2612.17246
- raw/processed/2026-12/2026-12-11-latent-knowledge-review.md
