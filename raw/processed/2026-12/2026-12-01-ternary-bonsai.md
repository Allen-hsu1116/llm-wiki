---
url: https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF
source: Hugging Face Trending
published: 2026-11-24
fetched: 2026-12-01
---

## 摘要
PrismML 的 Ternary Bonsai 2.5 27B 把 Qwen3.8-27B 量化成每個權重只有 −1、0、+1 三值（約 1.76 bit），檔案 5.93 GB（FP16 為 53.8 GB），主打「10 GB 以下最強 agentic 模型」（頁面自稱）。

## 詳細筆記
- 底模：Qwen3.8-27B，混合注意力（約 3/4 層為 linear attention、1/4 全注意力），context 262K；可選視覺塔約 0.47B 參數。Apache 2.0。
- 做法：每 128 個權重共用一個 FP16 scale；量化前先對權重矩陣做 Hadamard 正交旋轉（把數值分散、較易量化），旋轉合併進權重不增加儲存。
- 三種格式：PTQ1_0（密集三值，需 PrismML 的 llama.cpp fork，NVIDIA 推薦）、PQ2_0（每個 trit 用 2 bit，需 fork）、Q2_0（標準 llama.cpp 2-bit 型別，build b11556 起的原版可跑；舊版會無聲產生錯誤輸出）。
- 評測（thinking 模式、最高推理強度，自報）：tool calling 五項平均 77.2 vs FP16 77.7；agentic coding 三項平均 54.2 vs 60.5（SWE-bench Verified 75.6 vs 80.6；Terminal-Bench 2.1 60.1 vs 70.8；DeepSWE 27.0 vs 30.1）；一般能力 16 項平均 82.1 vs 84.3，數學落差最大約 3 分。
- 速度：NVIDIA GPU 解碼約 82–192 tok/s；附 MTP draft head（多 token 預測，速度約 1.5–1.8×），H200/B200 約 300 tok/s。
- 執行：llama-cli -ngl 99、flash attention；建議 temperature 1.0、top-p 0.95、top-k 20、--min-p 0。

## 出現的術語
- ternary：三值權重（−1/0/+1）
- Hadamard rotation：先旋轉權重降低離群值，提升低位元量化品質
- MTP：multi-token prediction，一次猜多個後續 token 再驗證

## 可能相關的 wiki 頁面
- [[quantization]]、[[llama-cpp]]、[[linear-attention]]、[[open-weights]]
