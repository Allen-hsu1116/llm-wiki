---
title: 權重空間模型（Weight-space models）
type: concept
tags: [weights, autoencoder, latent]
prerequisites: [parameters, transformer, embedding]
sources: [raw/processed/2026-12/2026-12-09-theta-weight-space-foundation-model.md, https://weightspacelabs.ai/theta/]
updated: 2026-12-09
---

# 權重空間模型

> 先備知識：[[parameters]]、[[transformer]]、[[embedding]]

## 一句話說明
不拿文字或圖片當訓練資料，而是把「別的神經網路的權重」當資料，學一個模型來壓縮、比較、甚至生成網路。

## 為什麼需要它
訓練一個網路要跑很久的優化。若有一個模型見過幾萬個網路，也許能直接「寫出」可用的權重，或讓優化在壓縮後的小空間裡更快收斂。另外，Hugging Face 上有數百萬個現成模型，等於一座沒被當資料用的巨大語料庫。

## 怎麼運作
類比：把整個程式的二進位檔當輸入，訓練一個壓縮／生成器。以 Theta 為例：
1. 把每個權重矩陣切成 256 個權重一組的 token，附上列／欄位置與層名稱（讓模型知道這組權重屬於哪種層）。
2. transformer 編碼器把每組壓成 128 維向量（[[embedding]] 的同類概念，稱潛在向量），解碼器再還原；用 VAE（讓潛在空間平滑可取樣的 autoencoder）訓練。
3. 之後可：取潛在向量當「模型指紋」做相似度搜尋；解碼出新網路；或直接在潛在空間做梯度下降，取代在原始權重上訓練。

## 優點與代價
- 優：潛在空間優化在小 CIFAR-10 CNN 上少約 2.8× 步數；潛在向量能依領域聚類（94% 最近鄰同領域）。
- 代價：重建有損（ResNet-50 從 76.3% 掉到 60.4%，精修後 67.4%）；訓練資料限於約 3B 以下模型；每步成本比 Adam 高 4–40×；缺乏共通基準。

## 與相似方法的比較
- 與 [[lora]]：LoRA 是人工指定「只訓練小矩陣」；權重空間模型是學一個通用的壓縮表示。
- 與 [[distillation]]：蒸餾傳遞行為，這裡處理權重本身。

## 實例
- 2026-12-08 Theta（Weight Space Labs 與聖加侖大學）：200M／1B／3B 三種大小，以 5 萬個 Hugging Face 模型（約 1,700 億權重 token）訓練；自報結果，測試多為小模型。作者「訓練可能變得不必要」的說法屬推測。

## 相關頁面
- [[weight-space-programming]]（讓 agent 直接改權重）
- [[parameters]]、[[embedding]]、[[lora]]、[[updates/2026-12]]

## 來源
- raw/processed/2026-12/2026-12-09-theta-weight-space-foundation-model.md
- https://weightspacelabs.ai/theta/
