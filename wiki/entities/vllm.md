---
title: vLLM
type: entity
tags: [inference, serving, open-source, tool]
prerequisites: [inference, kv-cache]
sources: [https://github.com/vllm-project/vllm/releases/tag/v0.36.0, https://github.com/vllm-project/vllm/releases/tag/v0.35.0, raw/processed/2026-11/2026-11-28-vllm-v0-34-0.md, https://arxiv.org/abs/2309.06180, https://github.com/vllm-project/vllm]
watch: https://pypi.org/pypi/vllm/json
version: v0.36.0
updated: 2026-12-25
---

# vLLM

## 是什麼
vLLM 是開源的 LLM 推論（[[inference]]，即「用訓練好的模型產生回答」）與服務引擎，起源於 UC Berkeley。你可以把它想成「專為 LLM 打造的 web server runtime」：負責把大量同時進來的請求排程、批次處理，並盡量榨乾 GPU。它主要服務伺服器端場景（多使用者、高吞吐）；個人電腦／本機使用則較常見 [[llama-cpp]]。

## 核心特色
- **PagedAttention**：借用作業系統的虛擬記憶體分頁，把 [[kv-cache]] 切成固定大小的 block，不必連續存放，減少記憶體碎片並可跨請求共用；原論文（2023）稱吞吐量比當時主流系統高 2–4 倍。
- **Continuous batching**：請求隨到隨加入批次，不必等整批結束。
- 支援多種 [[quantization]] 格式與大量模型架構（新架構常與 [[transformers-library]] 同步支援），包含 [[mixture-of-experts]] 模型。

## 時間軸
- 2026-12-25 — **v0.36.0**（1,055 commits、427 位貢獻者）：
  - 新模型：Qwen4 MoE（NVIDIA／AMD ROCm／Intel XPU）、Molmo3、Cohere Transcribe 2.0、SigLIP2 NaFlex embedding、Nemotron 3 Nano Omni（CPU）。
  - 注意力與 [[kv-cache]]：Hopper 上以 FlashAttention 4 支援 FP8 KV、NVFP4 KV cache、新增 `--attention-backend CAKE`。
  - 效能：GLM-5.3-Flash decode 與 Humming WNA16 線性 kernel 提升（自報端到端 1.1–3.4 倍）；ROCm 10.1 映像升 PyTorch 2.14。
  - API：Rust frontend 支援 Anthropic `/v1/messages`、beam search、gRPC KV cache 事件串流；wheel 改 `cp311-abi3`。
  - 破壞性：`LLM(chat_template=...)` 棄用改 `ChatTemplateConfig`；舊 `gptq_gemm`／`ExllamaLinearKernel` 由 Humming 取代；EPLB 與 LoRA 同用於啟動時報錯。
- 2026-12-08 — **v0.35.0**（1,709 commits、571 位貢獻者）：
  - 新模型：Kimi K3.1 Pro、Tencent HY4／HY4 Flash、Thinking Machines Inkling 2 Small／Mini、NVIDIA Nemotron Shortcut、Liquid AI LFM3-Omni、MiniCPM5 等；DeepSeek-V4.1 支援 A100／H100。
  - 預設環境：Docker 映像改 Python 3.14、CUDA 13.2.1、ROCm 10.1。
  - 引擎：新增[[speculative-decoding]]方法 DSpine、可設定非同步排程深度、`/health_generate` 就緒端點、單一伺服器多個結構化輸出後端、KV offloading 與 P/D 分離擴充；`/v1/responses` 支援客戶端執行的 tool search、串流 tool-call 參數。
  - 安全：24 個安全相關 PR（含 `--root-path` 驗證繞過修補）。
  - 破壞性：移除 Mamba1、`lm-format-enforcer` 後端、DBRX／TeleChat 等模型與數個旗標；embedding／`lm_head` LoRA 改為 opt-in；舊 `grpc_server`／`api_server`／`run_batch` 入口與 TorchAO 後端將於 v0.37.0 移除。
- 2026-11-24 — v0.34.1rc0（SM100 skinny GEMM 效能計畫；rc 版本，依規則略過細讀）。
- 2026-11-18 — **v0.34.0**：
  - 新增十個模型支援（含 Mistral Large 4、MiniMax-M3.1-Flash）。
  - extensible KV cache 預設啟用：依暖機後剩餘記憶體決定大小，多數使用者可不再設定 `gpu_memory_utilization`。
  - Model Runner V1 移除，僅留 V2。
  - 破壞性變更：預設 block size 16→64；需 `huggingface_hub` ≥ 2.0.0；移除 QuTLASS／fp_quant、Marlin W4A8、Keye-VL；不再發布 ROCm 7.2 映像。
  - 新功能：CRIU checkpoint/restore（把行程狀態存檔再還原）、容錯 DP+EP 縮容（資料並行＋專家並行，節點故障時縮小規模繼續跑）、預設 NUMA binding、Rust frontend 的 stateless Responses API。
  - 效能：Blackwell 與 MI355X 提升（Step5 在 GB200 decode 最高 1.95 倍）。
- 2023-09 — PagedAttention 論文發表（SOSP 2023）。

## 相關頁面
- [[inference]]、[[kv-cache]]、[[quantization]]
- [[llama-cpp]]、[[transformers-library]]
- [[vllm-semantic-router]]（vLLM 生態的路由層與 d3 決策模型）

## 來源
- raw/processed/2026-11/2026-11-28-vllm-v0-34-0.md
- https://arxiv.org/abs/2309.06180
- https://github.com/vllm-project/vllm
