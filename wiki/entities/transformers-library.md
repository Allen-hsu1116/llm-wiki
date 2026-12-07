---
title: Hugging Face Transformers
type: entity
tags: [library, open-source, tool, huggingface]
prerequisites: [transformer, open-weights]
sources: [raw/processed/2026-11/2026-11-28-transformers-v5-24-0.md, https://huggingface.co/docs/transformers, https://github.com/huggingface/transformers]
watch: https://pypi.org/pypi/transformers/json
version: v5.27.0
updated: 2026-12-07
---

# Hugging Face Transformers

## 是什麼
Transformers 是 Hugging Face 的開源 Python 函式庫，把各種模型（名稱源自 [[transformer]] 架構，但現已涵蓋文字、視覺、語音等）的「定義」集中成統一介面：每個模型有設定（config）、模型本體與分詞器（tokenizer，見 [[token]]）。它像是 AI 模型界的標準函式庫／套件庫：新架構的參考實作通常最先出現在這裡，下載權重（[[open-weights]]）後數行程式即可載入與生成。

## 核心特色
- **模型定義的事實標準**：[[vllm]]、[[llama-cpp]] 等推論引擎常以它的實作為對照。
- **單檔、自包含的模型程式碼**：每個模型自成一個檔案，便於閱讀與修改，而非層層共用抽象。
- 涵蓋 [[multimodal]]、[[mixture-of-experts]] 等多種架構，並提供訓練與微調（[[fine-tuning]]）工具。

## 時間軸
- 2026-12-07 — **v5.27.0**：新增 Cohere ASR v2（Conformer 編碼器-解碼器語音辨識，2.15B 與 0.45B nano 兩版、14 語言、詞級時間戳）；continuous batching（連續批次處理）拆分 varlen 與 decode 批次；Qwen3-VL、Emu3、LFM2／LFM3 解碼器支援 tensor parallelism；Qwen4、Molmo3、WeatherNext2 的 offload 修正；breaking change：Granite Docling v2 更名、Flash Attention 會靜默丟棄 mask 時改為報錯、「auto」experts 實作改為每次 forward 在 batched／grouped matmul 間選擇。
- 2026-12-04 — **v5.26.0**：新增 Qwen4／Qwen4 MoE（Gated DeltaNet＋Qwen Sparse Attention，見 [[qwen]]）、Molmo3（Ai2 視覺語言，空間／3D grounding）、WeatherNext 2（天氣預報）、Liquid Codec（LFM3-Audio 語音 codec）；kernel 更新（mamba-ssm v6、flash-attn4 v2）；兩項 breaking change（RotaryEmbedding 更名、Indexer 重構）。
- 2026-12-01 — **v5.25.0**：新增 Ergo（Amazon，1.1T 參數 MoE、55B active、1M context）、Kolibri 1.1、MiniCPM5-15B-A2.5B、PI0.5（機器人 VLA）、Param2Moe、LLaVA-OneVision-1.5、Ovis2.5；`kernels` 成為預設依賴且 Hub kernels 在 `from_pretrained` 預設啟用（Breaking：可用 `use_kernels=False` 關閉）；recurrent-state cache 支援 rollback，使 [[linear-attention]] 模型可用 assisted decoding；Molmo2 影片取樣與 pooling 索引變更；`transformers serve` 重構；MoE 的 tensor parallelism 標為棄用。
- 2026-11-24 — v5.24.1（patch 版本，依規則略過細讀）。
- 2026-11-21 — **v5.24.0**：
  - 新增模型：Inkling 2 Mini（Thinking Machines Lab，[[looped-transformer]]）、NVIDIA Dory（loop 次數可於推論時調整）、Apertus 1.5、WavTokenizer（音訊 tokenizer）、HY4-VL（視覺語言）、Omnilingual ASR（語音辨識，1,600+ 語言）、Lara Mini（7.2B 總／0.6B active 參數，非商用授權）、SarvamMLA／SarvamMoE（105B／30B [[mixture-of-experts]]）、EXAONE 支援。
  - Breaking change：`past_key_values`／`cache_params` 更名為 `cache`（見 [[kv-cache]]），舊名仍可用但會警告。
  - 生成式多模態模型共用輸出類別。

## 相關頁面
- [[vllm]]、[[llama-cpp]]、[[looped-transformer]]、[[glm]]

## 來源
- raw/processed/2026-11/2026-11-28-transformers-v5-24-0.md
- https://huggingface.co/docs/transformers
- https://github.com/huggingface/transformers
- https://github.com/huggingface/transformers/releases/tag/v5.25.0
