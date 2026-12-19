---
url: https://magazine.sebastianraschka.com/p/roundup-looped-transformers-qwen4
source: Sebastian Raschka (Ahead of AI)
published: 2026-12-19
fetched: 2026-12-19
---

## 摘要
Raschka 的 12 月月報：looped transformer 實測速度、Qwen4 在 DGX Spark 上的本機表現、開放權重模型落後專有模型的天數，以及 DeepSeek 與 Kimi 的比較。

## 詳細筆記
- **架構趨勢**：10 月有 10 個開放 LLM 架構發布（含 Muse Spark Open 816B、Mistral Large 4 1T、Dory1.0 4B looped）。2025 多數模型全程用完整注意力；2026 下半年約一半採混合設計、另一半完全不用完整注意力。遞迴層狀態固定，精確檢索較難，所以常與完整／稀疏注意力混用。
- **Looped**：Inkling 2 Mini Base 為 26.4B（啟用 5.4B），24 層中中間 12 層跑 3 次。他在 DGX Spark＋vLLM 實測 decode：1 次 68.0 tok/s、2 次 48.6、3 次 37.8，每多一次約 +5.8–5.9 ms/token。引 Saunshi 等：12 層 loop 兩次在數學應用題勝過 24 層（34.3% vs 29.3%），但閉卷問答較差。預期 2027 更多 looped 設計，chain-of-thought 仍重要。
- **Qwen4 本機**：35B，40 層中 30 層 Gated DeltaNet、其餘為 Qwen Sparse Attention；20B 的 n-gram 表使參數膨脹（核心約 55B）。llama.cpp Q4_K_M、8K context：約 55 tok/s vs 稠密 Qwen3.8-27B 的 11.5（約 4.8 倍）；prefill 快 2.5 倍，但峰值 RAM 32.5 vs 20.2 GiB；用 `--lazy-mode` 降到 10.9 GiB，速度僅慢約 3.5–5%。
- **開放權重差距**（Artificial Analysis Progress Index）：專有模型達某分數後，開放模型多久追上：Llama 3.1 405B 71 天、DeepSeek-R1 130、Kimi K3 95、Amazon Ergo 175；Kimi K3.1 Pro 11-04 為 64 天、12-03 為 93 天；至 12-16 最佳開放模型落後 106 天。中美開放權重領先者約差三個月。
- **DeepSeek vs Kimi**：Intelligence Index：V4.1 Flash 1214 為 40.6，Kimi K3.1 Pro 46.6；每任務成本 $0.86 vs $3.68，但 DeepSeek 輸出約 208k token vs 72k。約 41% 的 DeepSeek Terminal-Bench-Science 嘗試撞到 1M token 上限；改用自報分數約 44。Coding Agent Index（原生 harness）兩者約 49。
- 其他：主張中美開放研究互相依賴；引 OpenAI 的 loss 資料說預訓練仍在進步。

## 出現的術語
- Gated DeltaNet：一種線性注意力。
- n-gram 表：儲存常見詞組的巨大查表。
- tokens/s：每秒生成 token 數。

## 可能相關的 wiki 頁面
- [[looped-transformer]]、[[linear-attention]]、[[qwen]]、[[open-weights]]、[[deepseek]]、[[kimi]]、[[llama-cpp]]
