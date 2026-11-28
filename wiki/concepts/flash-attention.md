---
title: FlashAttention
type: concept
tags: [attention, gpu, efficiency, inference, training]
prerequisites: [attention, context-window]
sources: [https://arxiv.org/abs/2205.14135]
updated: 2026-11-28
---

# FlashAttention

> 先備知識：[[attention]]、[[context-window]]

## 一句話說明
一種「精確」（不是近似）的 [[attention]] 實作，透過減少 GPU 不同層級記憶體之間的搬運，讓注意力算得更快、更省記憶體。

## 為什麼需要它（它解決什麼問題）
標準 attention 的成本隨序列長度平方成長（見 [[attention]]），因此長輸入既慢又吃記憶體。FlashAttention 的洞見是：瓶頸常不在計算，而在資料搬運——GPU 有容量大但慢的 HBM（高頻寬記憶體）和容量小但快的片上 SRAM。把大矩陣一次次寫回 HBM 再讀出來很浪費。類比：與其每次都從硬碟讀寫中間結果，不如分塊載入快取、算完再寫一次。

## 怎麼運作
- **Tiling（分塊）**：把 Q、K、V 切成小塊載入 SRAM，在片上一次完成該塊的計算，避免把完整的 n×n 注意力矩陣寫到 HBM。
- 結果與標準 attention 完全相同（exact），並證明其 HBM 存取量在一定 SRAM 大小範圍內是最佳的。
- 論文也提出 block-sparse（只算部分區塊）版本，比先前的近似方法更快。

## 優點與代價
- 優點（論文自報）：BERT-large（序列 512）端到端訓練比 MLPerf 1.1 紀錄快約 15%；GPT-2（序列 1K）約 3 倍；Long-Range Arena（1K–4K）約 2.4 倍；更長 context 帶來更好的 perplexity，並首次讓 Transformer 在 Path-X（16K）與 Path-256（64K）超過隨機水準。
- 代價：實作需針對 GPU 架構寫低階 kernel，與硬體強耦合。

## 與相似方法的比較
- vs 近似 attention（稀疏、低秩）：後者犧牲精確度換速度；FlashAttention 不犧牲。
- vs [[kv-cache]]：KV cache 避免「重算」已處理的 token；FlashAttention 加速「一次 attention 的計算」，兩者互補（見 [[inference]]）。

## 實例
- 2022-05-27：Dao、Fu、Ermon、Rudra、Ré 發表（arXiv:2205.14135）。
- 其理念被後續推論引擎吸收，例如 [[vllm]] 的 attention 後端（本 wiki 未逐一核對）。

## 相關頁面
[[attention]]、[[kv-cache]]、[[inference]]、[[context-window]]、[[vllm]]

## 來源
- https://arxiv.org/abs/2205.14135
