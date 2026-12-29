---
title: 推測式解碼 (Speculative Decoding)
type: concept
tags: [inference, decoding, speedup]
prerequisites: [inference, token, kv-cache]
sources: [raw/processed/2026-12/2026-12-08-loopmax.md, https://arxiv.org/abs/2612.11533]
updated: 2026-12-08
---

# 推測式解碼 (Speculative Decoding)

> 先備知識：[[inference]]、[[token]]、[[kv-cache]]

## 一句話說明
先讓一個小而快的「草稿」機制猜接下來的好幾個 [[token]]，再讓大模型一次平行驗證，猜對的直接採用，加速生成而不改變輸出分布。

## 為什麼需要它（它解決什麼問題）
LLM 生成是逐 token 進行：每產生一個 token 就要跑一次完整模型，而這一步主要受限於「把權重從記憶體搬進 GPU」，算力其實閒置。驗證 N 個 token 的成本幾乎和產生 1 個差不多，所以若能先猜對多個，就能省下大量次數。

## 怎麼運作
類比 CPU 的 branch prediction／投機執行：
```
while 未結束:
    draft = 草稿器快速猜 k 個 token
    verdict = 大模型「一次 forward」同時檢查這 k 個位置
    接受最長的、與大模型自己會產生的結果一致的前綴
    在第一個不一致處改用大模型的 token，繼續
```
驗證規則保證：貪婪解碼下輸出與純大模型完全相同（無損）；取樣時則以拒絕採樣維持相同分布。草稿器可以是小模型、掛在大模型上的額外預測頭，或像 LoopMax 那樣共用目標模型自己的骨幹與 [[kv-cache]]。

## 優點與代價
- 優點：無損加速，對延遲敏感的單一請求特別有效。
- 代價：要額外訓練／維護草稿器；加速取決於「接受率」，不同任務差異大；高併發 batch 時增益會縮小。

## 與相似方法的比較
- [[quantization]]：靠縮小權重省記憶體頻寬，會有微小品質損失；推測式解碼不改變輸出。
- 蒸餾出小模型（[[distillation]]）：換掉模型本身；推測式解碼保留大模型的輸出。

## 實例
- 2026-12-08 — LoopMax：針對 [[looped-transformer]] 的推測式解碼，草稿器共用目標模型最後一輪迴圈的 KV 並一次猜 16 個位置，再以淺層迴圈閘門過濾；自報在三個 looped 模型上貪婪解碼平均加速 9.90 倍（約為 DFlash 的 1.85 倍）、取樣 7.67 倍，且輸出無損。
- 2026-12-08 — [[vllm]] v0.35.0 新增推測式解碼方法 DSpine 與可設定的非同步排程深度。
- 2026-12-15 — ilogs（Voyage AI）把推測式解碼用於無損壓縮的「解壓」：重複指令出現時預先草擬最多 8 個 token，GPU 一次驗證（見 [[llm-compression]]）。

- 2026-12-28 — LLaDA3.0-Live：不用額外草稿模型，同一骨幹同時訓練自回歸與區塊擴散目標；擴散路徑一次平行草擬一塊 token，自回歸路徑驗證並接受最長一致前綴（自報，見 [[llada]]）。

## 相關頁面
- [[inference]]、[[kv-cache]]、[[looped-transformer]]、[[vllm]]

## 來源
- raw/processed/2026-12/2026-12-29-llada3-live.md
- raw/processed/2026-12/2026-12-08-loopmax.md
- https://arxiv.org/abs/2612.11533
