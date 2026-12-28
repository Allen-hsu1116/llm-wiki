---
url: https://arxiv.org/abs/2612.40502
source: Hugging Face Daily Papers（讀 arxiv.org/html 全文）
published: 2026-12-24
fetched: 2026-12-28
---

## 摘要
〈The 2KB Token〉提出 KVBits：把一個 token 在「所有層」的 key／value 壓成單一共用的 2 KB int4 編碼，並讓 attention 直接對編碼計算，不必還原成 bf16。在不改動模型權重下，對 Qwen3-4B 與 Llama-3.1-8B-Instruct 在 LongBench 保有 98.8–99.3% 的精度，且在 24 GB GPU 上解碼比 bf16 更快、可放大 21–32 倍批次。

## 詳細筆記
- **問題**：長上下文推論的瓶頸是 KV cache 的記憶體。Qwen3-4B 每 token 的 KV 在 bf16 要 147 KB，一個 32k token 的 prompt 約 4.7 GB；24 GB GPU 只能同時服務 4 條 32k 序列（Llama-3.1-8B 只能 2 條）。
- **既有做法的取捨**：逐層量化（KIVI、KVQuant）只縮 5–8 倍；token 驅逐（StreamingLLM、H2O、SnapKV）會丟掉之後可能用到的內容；跨層壓縮（KVTC、PiedPiperKV）可達 20–45 倍，但要先還原才能做 attention，解碼比 bf16 慢 1.6–2.3 倍。
- **方法**：(1) 以線性編碼器把所有層的 K/V 壓成一個 2 KB int4 碼（可視為 DeepSeek MLA 的「事後、跨層、int4」版，適用於任何已訓練好的 GQA 模型）；因為解碼是線性的，可把 key 解碼器「折進」query，直接對碼算分數（Pass 1），再用注意力權重平均碼、最後只做一次 value 解碼（Pass 2）。(2) 若每層都讀完整 2 KB，記憶體流量和 bf16 相同、不會變快，所以採「global + cyclic sector sharding」：每層只讀寫 3/8——一小塊全域區加上一段隨深度環狀移動的區段，每層每 token 只讀 1.5 KB，比 bf16 少 2.67 倍流量且無近似。(3) 純 MSE 重建在多 token 複製時會漂移，改用自蒸餾的 KL「healing」訓練（含重複段落與長距離位置跳躍），凍結 LLM 權重，只在單張 L4 GPU 訓練 4–6 小時。最前 4 個 sink token 與最近 128 個 token 保持精確。
- **結果（自報）**：Qwen3-4B 72 倍原始壓縮，LongBench 99.32%、32k RULER 97.1%；再疊 50% SnapKV 可到 1 KB/token（144 倍）精度 99.37%。Llama-3.1-8B 64 倍，LongBench 98.83%，32k RULER 針測任務 100%。24 GB L4 在 32k 下端到端解碼比 FlashDecoding bf16 快 1.05–1.13 倍；Qwen3-4B 可同時服務 64 條序列（約 205 萬 cached token，吞吐 2.0 倍），Llama 為 32 條（5.25 倍）。
- **消融**：int4 是甜蜜點（int1<int2≪int4>int8）；環狀區段優於開放區段與稠密碼；訓練長度要涵蓋目標位置範圍，否則晚期位置召回會斷崖式下降。
- **限制**：prefill 延遲與 bf16 相同；編碼器／解碼器有固定參數開銷（Qwen3-4B 約 454 MB），約 3,100 token 後才回本，不適合短 prompt；僅測 4B–8B，32B–70B 與推理軌跡留待未來；實作為 Hugging Face Cache 後端加 Triton kernel（KVBits）。

## 出現的術語
- KV cache：已算過的 key／value 暫存，避免重算。
- GQA／MLA：減少 KV 大小的 attention 變體；MLA 把 KV 壓成低維潛向量。
- int4：每個數值只用 4 位元。
- RoPE：一種位置編碼；sink token：序列最前面吸收大量注意力的 token。
- SnapKV：丟棄不重要 token 的 KV 驅逐法。

## 可能相關的 wiki 頁面
- [[kv-cache]]、[[quantization]]、[[attention]]、[[deepseek]]
