---
url: https://github.com/huggingface/transformers/releases/tag/v5.24.0
source: transformers releases
published: 2026-11-21
fetched: 2026-11-28
---

## 摘要
transformers v5.24.0 新增多個模型架構，其中包含數個 looped 模型，並有一項 cache 參數更名的 breaking change。

## 重點
- 新模型：Inkling 2 Mini（Thinking Machines Lab，looped）、NVIDIA Dory（loop 次數可於推論時調整）、Apertus 1.5、WavTokenizer、HY4-VL、Omnilingual ASR（1,600+ 語言）、Lara Mini（7.2B 總 / 0.6B active，非商用授權）、SarvamMLA/SarvamMoE（105B / 30B MoE）、EXAONE 支援。
- Breaking：`past_key_values`、`cache_params` 更名為 `cache`（舊名仍可用並有 deprecation 警告）。
- 生成式多模態模型共用輸出類別。

## 可能相關的 wiki 頁面
- [[transformers-library]]
- [[looped-transformer]]
