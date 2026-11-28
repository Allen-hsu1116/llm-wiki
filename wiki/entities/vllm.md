---
title: vLLM
type: entity
tags: [inference, tool, open-source]
sources: [raw/processed/2026-11/2026-11-28-vllm-v0-34-0.md]
updated: 2026-11-28
---

# vLLM

開源 LLM 推論與服務引擎。

## v0.34.0（2026-11-18）
- 新增十個模型支援（含 Mistral Large 4、MiniMax-M3.1-Flash）。
- extensible KV cache 預設啟用；Model Runner V1 移除，僅留 V2。
- 破壞性變更：預設 block size 16→64、需 `huggingface_hub` ≥ 2.0.0、移除 QuTLASS／fp_quant、Marlin W4A8、Keye-VL。
- 新增 CRIU checkpoint/restore、容錯 DP+EP 縮容、預設 NUMA binding、Rust frontend 的 stateless Responses API。
- 2026-11-24 出現 v0.34.1rc0（SM100 skinny GEMM 效能計畫）。

## 相關頁面
- [[claude-fable-5-2]]（同期發布的模型生態背景，非直接關聯）

## 來源
- raw/processed/2026-11/2026-11-28-vllm-v0-34-0.md
