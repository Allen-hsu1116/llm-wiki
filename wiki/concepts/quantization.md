---
title: 量化 (Quantization)
type: concept
tags: [inference, compression, gguf, llama-cpp]
prerequisites: [parameters, inference]
sources: [https://huggingface.co/docs/transformers/main/en/quantization/overview, https://huggingface.co/docs/hub/gguf, https://arxiv.org/abs/2208.07339, https://arxiv.org/abs/2210.17323, https://arxiv.org/abs/2305.14314]
updated: 2026-12-28
---

# 量化 (Quantization)

> 先備知識：[[parameters]]、[[inference]]

## 一句話說明
量化是把模型的數字用更少的位元來存（例如從 16 位元浮點數改成 4 位元整數），以犧牲一點精確度換取更小的體積與更快的速度。

## 為什麼需要它（它解決什麼問題）
模型的 [[parameters]]（權重）就是一大堆數字。一個 70B（700 億）參數的模型，若每個數字用 16 位元（2 bytes）存，光權重就約 140 GB，單張消費級顯卡根本放不下。而且 [[inference]] 的 decode 階段是「記憶體頻寬受限」：每生成一個 token 就要把權重從記憶體讀一遍，數字越小、讀得越快。

類比：圖片的 JPEG 壓縮，或把 `float64` 改成 `int8`；用一點精度換大幅節省。

## 怎麼運作
基本做法是「線性映射」：把一組浮點數縮放（scale）到整數範圍。

```
scale = max(abs(w)) / 127          # INT8：範圍 -127..127
q = round(w / scale)               # 存成 8 位元整數
w_approx = q * scale               # 使用時還原（反量化）
```

### 精度等級
- **FP16 / BF16**：16 位元浮點，訓練與推論的常見預設。
- **INT8**：每個權重 1 byte，體積約為 FP16 的一半，品質通常幾乎不掉。LLM.int8()（2022-08）發現少數「離群值」維度很重要，需特別處理才能維持品質。
- **INT4 / 4-bit**：約為 FP16 的 1/4，70B 模型可降到約 35–40 GB。精度損失較明顯，需要更聰明的方法。
- 更低（3-bit、2-bit）：體積更小，品質掉得更多。

### 常見方法
- **PTQ（訓練後量化）**：模型訓練完才壓縮，不用重訓。例如 GPTQ（2022-10，利用少量校準資料逐層最小化誤差）、AWQ（保護對輸出影響大的權重）。
- **QAT（量化感知訓練）**：訓練時就模擬低精度，品質較好但成本高。
- **分組量化（group-wise）**：每 32 或 64 個權重共用一組 scale，在精度與額外存儲之間取捨。
- **QLoRA（2023-05）**：把底模型壓成 4-bit 凍結，只訓練小的 [[lora]] 配接器，讓單張 GPU 就能 [[fine-tuning]] 大模型。
- 也可量化 [[kv-cache]] 與啟動值（activations），而不只是權重。

### GGUF 與 llama.cpp
**GGUF** 是 [[llama-cpp]] 生態使用的單檔模型格式：把權重、tokenizer、超參數等中繼資料全部打包進同一個檔案，並支援多種量化類型。檔名常見 `Q4_K_M`、`Q5_K_M`、`Q8_0` 這類標記：數字是大約的位元數，`K` 表示 k-quant 分組方案，`M`（medium）等字尾表示品質/大小的折衷。意義在於：一個 7B 模型量化成約 4–5 GB 的 GGUF，就能在筆電甚至手機上以 CPU/Apple Silicon 執行，使「本機跑 LLM」成為可能。Hugging Face Hub 對 GGUF 檔案有直接支援與檢視。

## 優點與代價
- 優點：記憶體少 2–4 倍、decode 更快、可在小硬體上跑、服務成本降低。
- 代價：
  - 精度下降，數學、程式碼、長推理（[[reasoning-models]]）通常比一般聊天更敏感；
  - 越低位元越明顯，不同方法差距大；
  - 需要硬體或 kernel 支援才能真正加速（否則只省記憶體，反量化還會增加運算）。

## 與相似方法的比較
- [[distillation]]：訓練一個「本來就小」的模型；量化是把既有模型壓縮，不需重訓（PTQ）。
- [[mixture-of-experts]]：減少每個 token「啟動」的參數，但總參數（要存的量）不變；量化則直接縮小要存的量。兩者可疊加。
- 剪枝（pruning）：移除不重要的權重，與量化正交。

## 實例
- 2026-12-24 — KVBits：把 [[kv-cache]]（不是權重）量化成 int4，並跨層共用單一 2 KB 編碼；實驗指出 int4 是甜蜜點（int2 太差、int8 沒更好），且要用 KL 蒸餾訓練 codec 才不會在長文複製時漂移。
- 2022-08：LLM.int8() 讓大模型能以 8-bit 推論。
- 2022-10：GPTQ 提出 3–4 bit 的 PTQ。
- 2023-05：QLoRA 以 4-bit 底模型微調，開啟消費級 GPU 微調時代。
- 2026-11-18：vLLM v0.34.0 移除 QuTLASS 與 `fp_quant` 量化方法（舊 checkpoint 不再能載入），並移除 Marlin 的 W4A8（4-bit 權重、8-bit 啟動值）路徑，改用 `--quantization humming`；同版新增 `lut_b_moe`（約 3.14-bit 的 MoE experts）與 Hadamard 輸入旋轉等（官方 release notes，已對照；見 [[vllm]]）。

- 2026-11-29：TrojanMaxxing（arXiv:2611.27425）測試把 4／8-bit 量化當作後門防禦——結果不可靠：有的後門在量化後完整存活，有的則連正常功能一起毀掉（見 [[open-weights]]）。
- 2026-11-24：PrismML Ternary Bonsai 2.5 27B（Hugging Face Trending）把 Qwen3.8-27B 量化為三值權重（−1/0/+1，每 128 個權重共用一個 FP16 scale，先做 Hadamard 旋轉），約 1.76 bit、5.93 GB（FP16 為 53.8 GB）；自報 tool calling 平均 77.2 vs 77.7（FP16），SWE-bench Verified 75.6 vs 80.6。提供 PTQ1_0／PQ2_0（需 PrismML 的 llama.cpp fork）與標準 Q2_0（原版 llama.cpp b11556 起）三種格式，另附 MTP draft head 加速（見 [[llama-cpp]]）。

## 相關頁面
[[inference]]、[[kv-cache]]、[[llama-cpp]]、[[vllm]]、[[lora]]、[[mixture-of-experts]]、[[distillation]]、[[open-weights]]

## 來源
- https://github.com/vllm-project/vllm/releases/tag/v0.34.0
- https://huggingface.co/docs/transformers/main/en/quantization/overview
- https://huggingface.co/docs/hub/gguf
- https://arxiv.org/abs/2208.07339
- https://arxiv.org/abs/2210.17323
- https://arxiv.org/abs/2305.14314
- raw/processed/2026-11/2026-11-28-vllm-v0-34-0.md
- https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF
