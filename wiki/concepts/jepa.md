---
title: JEPA（聯合嵌入預測架構）
type: concept
tags: [self-supervised, representation-learning, vision]
prerequisites: [embedding, transformer, hidden-state]
sources: [raw/processed/2026-12/2026-12-16-360-jepa.md, https://arxiv.org/abs/2612.22573]
updated: 2026-12-16
---

# JEPA（Joint-Embedding Predictive Architecture）

> 先備知識：[[embedding]]、[[transformer]]、[[hidden-state]]

## 一句話說明
JEPA 是一種**自監督**（不需人工標註）的訓練方式：讓模型根據「被遮住或變形的輸入」去預測「完整輸入的特徵向量」，而不是預測原始像素或 token。

## 為什麼需要它（它解決什麼問題）
預測像素要把每個細節（雜訊、紋理）都算對，浪費容量。改成預測**表示空間**（[[embedding]]）裡的向量，模型只需學到語意與結構，細節可以忽略。

## 怎麼運作
類比：單元測試比的是「回傳摘要」而不是逐位元比對檔案。
```
student = 編碼器(遮罩／旋轉後的輸入)
target  = teacher(完整輸入).detach()   # teacher 是 student 的 EMA 副本
loss    = 距離(predictor(student), target)
teacher = 0.999*teacher + 0.001*student  # EMA：緩慢更新，提供穩定目標
```
- **EMA 老師**：學生權重的指數移動平均，避免兩邊一起塌縮成常數。
- 訓練完通常只留下學生編碼器，所以推論成本不變。

## 優點與代價
- 優：不需標註；不必重建像素；可直接拿現成 ViT（把圖片切塊當 token 的 Transformer）繼續訓練。
- 代價：需要防止表示塌縮的技巧（EMA、centering／sharpening）；效果依資料與遮罩設計而定。

## 實例
- 2026-12-14 — 360°-JEPA：把 JEPA 用在 360° 全景圖。球面旋轉時光線對應已知，學生看旋轉後被遮罩的全景、老師看正立完整全景，把老師特徵沿光線對應搬到學生座標當目標。約 85k 張全景、1.2–1.5 GPU 小時即可適應；DINOv3-L 極區 mIoU 19.72→46.78、深度 δ1 67.25%→78.19%（論文自報）。

## 相關頁面
[[embedding]]、[[transformer]]、[[multimodal]]、[[distillation]]

## 來源
- raw/processed/2026-12/2026-12-16-360-jepa.md
- https://arxiv.org/abs/2612.22573
