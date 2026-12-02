---
url: https://latent.space/p/ainews-amazon-ergo-1-1t-a55b-new-us-open-weights-leader-beating-thinky/
source: Latent Space（AINews）／Hugging Face Trending
published: 2026-12-01
fetched: 2026-12-02
---

## 摘要
Amazon 在 re:Invent 第四天釋出首個開放權重模型 Ergo：1.1T 總參數、每個 token 啟用 55B 的 MoE，支援最長 1M token context，主打軟體工程與 agent。Artificial Analysis 給它 38 分（Intelligence Index），為其比較範圍內最高的美國開放權重模型，僅次於 Kimi K3.1 Pro。

## 詳細筆記
- 規格：1.1T 參數、55B active（[[mixture-of-experts]]）、1M context。權重提供 BF16、MXFP8、MXFP4 三種精度，並附 DSpark 草稿模型（用於 speculative decoding，小模型先猜、大模型驗證）。HF 上的 chat template 顯示格式為每回合帶標籤與控制 token，assistant 回合一律有 reasoning 區塊，工具呼叫以 JSON 包在控制 token 內；只支援純文字輸入。
- 評測（第三方彙整，數字為轉述）：Artificial Analysis Intelligence Index 38，比 Inkling 2 Small 高 7 分；中等推理強度下與 GPT-6.1 Terra 整體持平，但每題約輸出 139K token（含推理），Terra 約 11K。自報 DeepSWE 74.2%，高於 Opus 5.5（71.3）與 GPT-6 Astra（71.2），僅次於 Kimi K3.1 Pro。
- 速度與價格：Bedrock 上 $1／$3 每百萬輸入／輸出 token，Trainium3 上超過 400 tok/s；限量 Turbo 預覽在 Trainium3SR（以 SRAM 為基礎的新晶片，disaggregated inference）宣稱 2,200 tok/s。Trainium4 預計 2027 下半年，宣稱算力 10×、記憶體頻寬 5×。
- 授權：允許商用、微調、再散布；但若以 MaaS（模型即服務）對外提供且營運者及關係企業 12 個月總營收超過 2,000 萬美元，需另簽協議；並限制規避安全機制。
- 生態：vLLM 回報 GB300 上 batch size 1 達 301.9 tok/s/user（Day-0 LoRA RL 支援）；SGLang 回報 Vera Rubin 上 76K tok/s/GPU；transformers v5.25.0 已支援。
- 同篇另提：Anthropic 發表四篇格密碼學理論論文（結果由未公開 Claude 模型找出），其中量子演算法攻擊 Module-LWE（ML-KEM／ML-DSA 的基礎）漸近上比已知方法快，但僅在遠大於實際使用的金鑰尺寸才成立，Anthropic 稱未發現實際威脅；Gemini 4 Neon 定價 $3/$15、Coding Agent Index 58.6；Ai2 Olmicro 全開放 275M–2.7B 模型使用 Gated DeltaNet 與 attention 4:1。這些為 Latent Space 二手彙整，未讀原始公告。
- 限制：多數數字為廠商或社群自報；Ergo 大量輸出 token 代表成本不能只看單價。

## 出現的術語
- MoE：把模型拆成多組「專家」，每個 token 只啟用一部分。
- Speculative decoding：小模型先草擬、大模型批次驗證以加速生成。
- MXFP4／MXFP8：微縮放浮點格式，用更少位元存權重。

## 可能相關的 wiki 頁面
- [[ergo]]、[[mixture-of-experts]]、[[open-weights]]、[[quantization]]、[[vllm]]、[[transformers-library]]、[[anthropic]]
