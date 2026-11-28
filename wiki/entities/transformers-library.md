---
title: Hugging Face Transformers
type: entity
tags: [library, open-source, tool, huggingface]
prerequisites: [transformer, open-weights]
sources: [raw/processed/2026-11/2026-11-28-transformers-v5-24-0.md, https://huggingface.co/docs/transformers, https://github.com/huggingface/transformers]
watch: https://github.com/huggingface/transformers/releases.atom
version: v5.24.0
updated: 2026-11-28
---

# Hugging Face Transformers

## 是什麼
Transformers 是 Hugging Face 的開源 Python 函式庫，把各種模型（名稱源自 [[transformer]] 架構，但現已涵蓋文字、視覺、語音等）的「定義」集中成統一介面：每個模型有設定（config）、模型本體與分詞器（tokenizer，見 [[token]]）。它像是 AI 模型界的標準函式庫／套件庫：新架構的參考實作通常最先出現在這裡，下載權重（[[open-weights]]）後數行程式即可載入與生成。

## 核心特色
- **模型定義的事實標準**：[[vllm]]、[[llama-cpp]] 等推論引擎常以它的實作為對照。
- **單檔、自包含的模型程式碼**：每個模型自成一個檔案，便於閱讀與修改，而非層層共用抽象。
- 涵蓋 [[multimodal]]、[[mixture-of-experts]] 等多種架構，並提供訓練與微調（[[fine-tuning]]）工具。

## 時間軸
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
