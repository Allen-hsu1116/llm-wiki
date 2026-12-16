---
title: 用 LLM 做無損壓縮
type: concept
tags: [compression, inference, arithmetic-coding]
prerequisites: [token, inference, speculative-decoding]
sources: [raw/processed/2026-12/2026-12-16-ilogs-llm-compression.md, https://blog.voyageai.com/2026/12/15/way-faster-lossless-compression-with-llms/]
updated: 2026-12-16
---

# 用 LLM 做無損壓縮

> 先備知識：[[token]]、[[inference]]、[[speculative-decoding]]

## 一句話說明
語言模型越會預測下一個 [[token]]，就越能把文字壓小：把「模型的預測機率」交給算術編碼器（arithmetic coding），猜得準的內容只花很少位元，且解壓後與原文**完全一致**。

## 為什麼需要它
gzip、zstd 等傳統工具不懂語意；agent 日誌與稽核紀錄量暴增、需長期保存，值得換更高壓縮率。

## 怎麼運作
```
壓縮: for tok in tokens: p = model(前文); encoder.encode(tok, p)
解壓: for _ in range(n): p = model(已還原前文); tok = decoder.decode(p)
```
- 壓縮時整份輸入已知，可**平行**算所有位置機率；解壓必須一個 token 一個 token 還原（類似 [[inference]] 的 decode），是速度瓶頸。
- 兩端必須算出**位元級相同**的機率，所以要用整數運算與固定 kernel，否則跨機器無法解壓。
- 加速手法：小模型、短注意力視窗、把重複內容改成參照、[[speculative-decoding]]（預先草擬接續 token 再一次驗證）。

## 優點與代價
- 優：壓縮率遠高於傳統工具，適合寫一次很少讀的資料。
- 代價：比 gzip 慢很多、最好有 GPU；模型本身（約 400 MB）是固定成本；對數值日誌不如專用壓縮器。

## 實例
- 2026-12-15 — Voyage AI 的 ilogs（開源）：Qwen3-0.6B 剪枝＋[[distillation]]到 13 層，搭配自訂 Triton 引擎與推測式解壓。自報在 agent 日誌與維基百科上比 paq8px -8 快 26 倍、壓縮率好 1.4 倍；完整版 1GB 約 19.2 分鐘、12.6× 壓縮率；H100 與 Apple M5 Max 產生的壓縮檔位元組一致。

## 相關頁面
[[speculative-decoding]]、[[distillation]]、[[quantization]]、[[vllm]]、[[llm-agent]]

## 來源
- raw/processed/2026-12/2026-12-16-ilogs-llm-compression.md
- https://blog.voyageai.com/2026/12/15/way-faster-lossless-compression-with-llms/
