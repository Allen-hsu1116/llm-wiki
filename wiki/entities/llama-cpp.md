---
title: llama.cpp
type: entity
tags: [inference, local, open-source, tool, gguf]
prerequisites: [inference, quantization]
sources: [https://github.com/ggml-org/llama.cpp, https://en.wikipedia.org/wiki/Llama.cpp, https://github.com/ggml-org/llama.cpp/releases.atom]
watch: https://github.com/ggml-org/llama.cpp/releases
version: b13725
updated: 2026-12-27
---

# llama.cpp

## 是什麼
llama.cpp 是以純 C/C++ 寫成、幾乎無外部依賴的開源 LLM 推論（[[inference]]）函式庫，由 Georgi Gerganov 於 2023 年 3 月起開發（原意是在一般電腦上跑 Meta 的 LLaMA 模型），MIT 授權，現在由 ggml-org 維護。它與同作者的張量運算函式庫 ggml 一同演進。定位是「讓模型在你自己的筆電、手機、小型機器上跑起來」，與主打伺服器高吞吐的 [[vllm]] 互補。

## 核心特色
- **[[quantization]]（量化）**：把模型權重由 16 位元壓成 2–8 位元整數，大幅降低記憶體需求，讓十幾 GB 的模型塞進一般電腦。
- **GGUF 檔案格式**：單一檔案包含權重與中繼資料，設計目標是載入快速。
- **廣泛硬體支援**：先為 CPU 設計，後續加入 Apple Silicon（Metal）、GPU 與 WebGPU 等後端。
- 常搭配 [[open-weights]] 模型使用。

## 時間軸
- 2026-12-27 — 週整理：最新 b13725（12-27）。近一週無新模型架構；b13723 Vulkan 讓 GATED_DELTA_NET 每 token 只做一次 subgroup 歸約，加速 Kimi-Linear 的 KDA prefill（見 [[linear-attention]]）；b13714 OpenCL 針對 Adreno GPU 優化 Qwen4 的 prefill 與小批次矩陣乘法（[[qwen]]）；b13716–b13724 為 SYCL（Intel GPU）XMX／DPAS 一系列優化；b13725 修正 `--moe-cache-fit` 過早放棄。b13527–b13712 之間未逐一細讀。
- 2026-12-20 — 週整理：最新 b13526（約 12-19）。近兩週重點：b13075 Metal 後端對 F8_E4M3 的 [[kv-cache]] 啟用稀疏 flash attention 路徑（[[flash-attention]]）；b13065 Command-R／Cohere2 支援獨立 lm_head；b13071 SYCL 支援權重縮放；b13521–b13522 Vulkan 加入 command buffer 重用與 MoE 專家融合 kernel（[[mixture-of-experts]]）；b13524 CUDA/HIP 載入時把 Q2_K 重新量化為 Q8_0 以走 MMQ 路徑；b13526 CUDA flash attention 改進（Turing 以上）。b13171–b13526 之間的中段版本未逐一細讀。
- 2026-12-06 — 週整理：最新 b13023。b13004／b13005 修正 Qwen4 的 MTP（多 token 預測）投影與正規化；b13007 CUDA 支援 F8_E4M3 權重的少列矩陣乘；b13017 Vulkan 加速 AMD RDNA3/4 的視覺編碼器；b13018 ARM SVE 加速 Q5_K；b13023 Hexagon NPU 的 Gated Delta Net prefill 最佳化（見 [[linear-attention]]）。
- 2026-12-04 — 最新 b13000；release v1.1.1 加入 Qwen4-35B-A3B（[[qwen]]）、Amazon Ergo、MiniCPM5 MoE 等模型支援，server 內建 shell 工具支援背景任務，ggml 升 v1.2.0。
- 2026-11-24 — 社群量化模型 Ternary Bonsai 2.5 27B 的 Q2_0 格式可在 b11556 起的原版 llama.cpp 執行（舊版會無聲輸出錯誤結果），另兩種三值格式需 PrismML fork（見 [[quantization]]）。
> 版本號格式為建置編號 `bNNNN`（每次合併產生一個），無 major／minor 之分；本頁只在出現重要新模型或功能支援時更新。
- 2026-11-30 — 最新為 b12870；b12855 起 server 的 Anthropic `/v1/messages` 回應加入 timings，b12868 Vulkan 卷積加速（自報最高 1.81×），b12870 Hexagon（高通 NPU）矩陣乘法改進。
- 2026-11-26 — 資安研究：5 個惡意 GGUF 模型在 Hugging Face 被發現；手法為毒化內嵌 chat template 與在檔尾夾帶可執行檔（GGUF 載入器忽略資料區之後的內容，safetensors 則會檢查大小）。作者釋出 MIT 授權的 gguf-radar 掃描工具。建議明確載入審過的模板、把模型建議的指令視為不可信（[[prompt-injection]]、[[open-weights]]）。
- 2026-11-29 — 最新為 b12849；b12847 新增 MiniCPM5 MoE 模型支援，b12845／b12846 為 WebGPU 後端改進（NVFP4 專家權重縮放可在 GPU 上跑、flash attention prefill 加速）。
- 2026-11-28 — 最新為 b12835（TP 程式碼可將資料指定給單一裝置）；同日 b12833 新增 WebGPU 1D 轉置卷積、b12832 新增 ggml CONCAT 反向傳播（皆為小幅更新，未讀細節）。
- 2023-03 — 專案啟動。

## 相關頁面
- [[vllm]]、[[transformers-library]]
- [[quantization]]、[[inference]]、[[open-weights]]

## 來源
- https://github.com/ggml-org/llama.cpp
- https://en.wikipedia.org/wiki/Llama.cpp
- https://github.com/ggml-org/llama.cpp/releases.atom
- https://malspark.com/blog/malicious-gguf-models-hugging-face/
- https://github.com/ggml-org/llama.cpp/releases
