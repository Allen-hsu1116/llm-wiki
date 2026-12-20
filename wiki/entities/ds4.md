---
title: ds4（DwarfStar）
type: entity
tags: [open-source, inference, local, quantization]
prerequisites: [inference, quantization, mixture-of-experts]
sources: [raw/processed/2026-12/2026-12-20-antirez-ds4.md, https://github.com/antirez/ds4]
updated: 2026-12-20
---

# ds4（DwarfStar）

## 是什麼
ds4 是 antirez（Redis 作者）寫的開源（MIT）本機推論引擎（[[inference]]：用訓練好的模型生成文字），目標是在 Mac、DGX Spark、AMD Strix Halo 等消費級或工作站硬體上跑大型開放權重模型。類比：[[llama-cpp]] 是「什麼模型都能載」的通用執行器，ds4 則像針對少數模型手工調校的專用引擎——只載入專案自己產生的 GGUF 檔（llama.cpp 生態的模型檔格式）。目前為 beta，變動很快。

## 核心特色
- **窄而專**：支援 DeepSeek V4／V4.1 Flash 與 V4 Pro（見 [[deepseek]]）、Mistral 5 Nano／Flash（[[mistral]]）、GLM 5.x（[[glm]]）、Qwen4-35B-A3B（[[qwen]]）；模型支援「機會主義」，新模型出現就可能淘汰舊的。
- **激進量化**：對 [[mixture-of-experts]] 的路由專家用 Q2／Q4／IQ2_XXS 等低位元（[[quantization]]），並以 imatrix（用校準資料找出重要權重）校準；可用 SSD streaming 跑超過記憶體的模型（較慢）。
- **後端**：Metal、CUDA（含多 GPU）、ROCm；兩台 Mac 可用 RDMA 做張量平行。
- **整套工具**：CLI、原生 coding agent `ds4-agent`、相容多種客戶端的 HTTP server、[[speculative-decoding]]（`--mtp`、DSpark）、方向引導與回歸測試 `ds4-eval`。
- 自報效能：Qwen4-35B-A3B Q4 在 M5 Max 生成約 69 tokens/s（啟用 mtp 約 79）、DGX Spark 約 36（40）。

## 時間軸
- 2026-12-20 — 登上 GitHub Trending（當日約 +202 星）；README 列出上述模型與後端支援，授權 MIT 並承認改編自 llama.cpp／GGML 的量化表與 kernel。

## 相關頁面
[[llama-cpp]]、[[deepseek]]、[[quantization]]、[[speculative-decoding]]、[[updates/2026-12]]

## 來源
- https://github.com/antirez/ds4
- raw/processed/2026-12/2026-12-20-antirez-ds4.md
