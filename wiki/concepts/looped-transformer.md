---
title: Looped Transformer
type: concept
tags: [architecture, transformer]
sources: [raw/processed/2026-11/2026-11-28-glm-5-4.md, raw/processed/2026-11/2026-11-28-transformers-v5-24-0.md]
updated: 2026-11-28
---

# Looped Transformer

一句話定義：讓一組權重共享的層在單次 forward 中重複執行多次，以不增加參數的方式增加有效深度。

## 重點說明
- Z.ai 的 GLM-5.4 是其第一個 looped transformer，每輪迭代精煉 hidden states（來源：glm-5-4）。
- Thinking Machines Lab 的 Inkling 2 Mini 也採 looped 設計；NVIDIA Dory 的 loop 次數可在推論時調整，以換取速度／品質取捨（來源：transformers-v5-24-0）。
- GLM-5.4 權重尚未公開；其 loop 細節與效益 > ⚠️ 待確認：來源無 benchmark 數據。

## 相關頁面
- [[transformers-library]]
- [[llm-capability-inflection-points]]

## 來源
- raw/processed/2026-11/2026-11-28-glm-5-4.md
- raw/processed/2026-11/2026-11-28-transformers-v5-24-0.md
