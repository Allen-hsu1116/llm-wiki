---
title: 線性注意力與遞迴狀態模型（Linear Attention / DeltaNet）
type: concept
tags: [architecture, attention, linear-attention, long-context]
prerequisites: [attention, kv-cache, context-window]
sources: [raw/processed/2026-12/2026-12-31-raschka-state-of-llms-2026.md, raw/processed/2026-12/2026-12-25-resink-hybrid-attention-sink.md, https://arxiv.org/abs/2612.32186, raw/processed/2026-12/2026-12-19-raschka-roundup-looped-qwen4.md, raw/processed/2026-11/2026-11-28-stable-gated-deltanet-2.md, https://arxiv.org/abs/2611.34051]
updated: 2026-12-31
---

# 線性注意力與遞迴狀態模型

> 先備知識：[[attention]]、[[kv-cache]]、[[context-window]]

## 一句話說明
用一個「固定大小、逐 token 更新」的遞迴狀態取代「回頭看全部前文」的 [[attention]]，讓計算成本隨序列長度線性（而非平方）成長。

## 為什麼需要它（它解決什麼問題）
標準 attention 每個新 token 都要和前面所有 token 比對，長度翻倍成本約變四倍，且 [[kv-cache]] 隨長度不斷變大。長上下文（數十萬 token）時記憶體與時間都吃緊。

## 怎麼運作（程式類比）
標準 attention 像把所有歷史存進陣列，每次查詢掃整個陣列；線性注意力像維護一個固定大小的矩陣（類似固定容量的 key-value 表），每來一個 token 就「更新」這個矩陣，之後查詢只讀它：

```
state = zeros(d, d)              # 固定大小，不隨長度變大
for token in sequence:
    state = erase(state, token)  # 擦掉部分舊內容（delta rule 的修正）
    state = write(state, token)  # 寫入新資訊
    out   = read(state, token)
```
DeltaNet 系列加入「delta rule」：寫入前先按當前 token 修正舊記憶，而不是無腦累加；Gated 版本再加門控（gate）控制遺忘速度。訓練時用 chunkwise（分塊）平行計算，才能高效訓練。

## 優點與代價
- 優：成本線性、狀態大小固定、推論省記憶體。
- 代價：固定大小狀態必然有損壓縮，精確檢索弱於完整 attention；長上下文訓練可能不穩定（見實例）。因此常見做法是**混合架構**：遞迴層與全注意力層混用。

## 與相似方法的比較
- [[flash-attention]]：仍是精確的全 attention，只是更省記憶體搬運；線性注意力則改變計算本身。
- 混合架構兩者兼用，在效率與檢索精度間折衷。

## 實例
- 2026-12-31 — Raschka 年度回顧：遞迴混合（Gated DeltaNet 類）占比在下半年翻倍到 40.0%，是他預期 2027 成長最多的注意力路線；其餘兩條為 GQA（72/110 個模型）與 MLA（見 [[kv-cache]]）。
- 2026-12-19 — Raschka 統計：2025 多數模型全程完整注意力，2026 下半年約半數新模型採混合、半數完全不用完整注意力；遞迴層狀態固定使精確檢索較難，故常與完整／稀疏注意力混用。Qwen4（40 層中 30 層 Gated DeltaNet）在 DGX Spark、llama.cpp Q4_K_M 約 55 tokens/s，是稠密 Qwen3.8-27B（11.5）的約 4.8 倍（自測）。
- 2026-11-25：論文 Stable Gated DeltaNet-2（arXiv:2611.34051）指出 GDN-2 的擦除算子讀寫方向不對稱（non-normal），使遞迴狀態在長上下文訓練時指數成長而失敗；提出對稱擦除加衰減調節的殘差寫入，理論上狀態成長界限 O(√T)。約 1.6B 參數實驗：128K RULER 平均比 GDN-2 高 6.80 分；混合設定九項下游任務僅 +0.62（論文自報，僅讀摘要）。
- 2026-12-04：Qwen4-35B-A3B 採 3:1 混合——每 3 層 Gated DeltaNet 配 1 層 Qwen Sparse Attention（只看 indexer 挑出的區塊），原生 1M token 上下文、Apache-2.0，見 [[qwen]]。

- 2026-12-18：論文 ReSink（arXiv:2612.32186，僅依全文前段）指出混合模型若丟棄舊 KV cache 卻保留遞迴狀態，會因 attention sink（注意力集中在第一個 token 的現象）無法在新片段起點重建而陷入重複迴圈或格式崩壞；純 attention 模型同條件下穩定。提出免訓練修補：在片段起點對邊界 token 的卷積緩衝補零、以零遞迴狀態算其線性讀出、attention 僅看自身。自報額外延遲 <0.7%，LongBench QA 零 KV 下 Qwen3.8-27B F1 3.13→18.43，1M token 重複迴圈率由約 80% 降到 0%（自報；部分模型名稱待對照實際 checkpoint）。這說明混合架構的遞迴狀態與 KV cache 不能獨立管理，見 [[kv-cache]]。

## 相關頁面
[[qwen]]、[[attention]]、[[flash-attention]]、[[kv-cache]]、[[transformer]]、[[context-window]]、[[updates/2026-11]]

## 來源
- https://arxiv.org/abs/2611.34051
- raw/processed/2026-11/2026-11-28-stable-gated-deltanet-2.md
- raw/processed/2026-12/2026-12-04-qwen4-35b-a3b.md
