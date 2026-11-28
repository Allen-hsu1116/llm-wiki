---
title: 參數與模型大小 (Parameters)
type: concept
tags: [foundation, model-size, memory]
prerequisites: [transformer, embedding]
sources: [https://arxiv.org/abs/2005.14165, https://arxiv.org/abs/2302.13971, https://arxiv.org/abs/2401.04088, https://arxiv.org/abs/1706.03762]
updated: 2026-11-28
---

# 參數與模型大小 (Parameters)

> 先備知識：[[transformer]]、[[embedding]]

## 一句話說明

Parameters（參數，也叫權重 weights）是模型裡所有可學習的數字；「7B」代表約 70 億個參數。訓練就是在調整這些數字，推論就是拿它們做運算。

## 為什麼需要它（它解決什麼問題）

程式的行為由「程式碼」決定；神經網路的行為由「權重」決定。同一個 [[transformer]] 架構，放進不同的權重，就會變成會翻譯、會寫程式或亂講話的模型。模型的「知識」與「能力」就存放在這些數字裡。所以我們需要一個指標描述「模型有多大」：參數量是最簡單的，它大致決定了：

- 模型的容量（能記住、表達多複雜的東西）。
- 跑起來要多少記憶體與算力。
- 訓練要花多少錢（見 [[scaling-laws]]）。

## 怎麼運作

### 參數長在哪裡

模型是由很多矩陣乘法組成的，矩陣中的每個元素就是一個參數：

| 部位 | 內容 | 參數量（粗估，d = 模型維度、L = 層數、V = 詞彙表大小） |
|---|---|---|
| [[embedding]] 表 | 每個 token 一個向量 | V × d |
| [[attention]] 的 Q/K/V/輸出投影 | 4 個 d × d 矩陣（每層） | 約 4d² × L |
| 前饋網路（FFN） | 兩到三個大矩陣（每層） | 約 8d² × L（依架構而異） |
| LayerNorm 等 | 小 | 可忽略 |

加總的經驗式：每層約 12d²，總數約 **12 × L × d²**（再加上 embedding）。驗算：GPT-3 為 96 層、d = 12288，12 × 96 × 12288² ≈ 1.74 × 10¹¹，與論文自報的 175B 相符。LLaMA-7B 為 32 層、d = 4096：12 × 32 × 4096² ≈ 6.4B，加上 embedding 與輸出層約 6.7B，也就是名義上的「7B」。

多數參數在 FFN，而不是 attention。

### 7B、70B 的意思

B = billion（十億）。7B ≈ 70 億、70B ≈ 700 億、1T = 1 兆。這是約略值，名稱常四捨五入。

> 已對照 LLaMA 論文 Table 2（arXiv:2302.13971）：6.7B／13.0B／32.5B／65.2B 對應維度 4096／5120／6656／8192、層數 32／40／60／80、head 數 32／40／52／64。

### 記憶體估算（工程師最常用）

每個參數要佔幾個位元組，取決於數值精度：

| 精度 | 每參數 | 7B | 70B |
|---|---|---|---|
| FP32 | 4 bytes | 28 GB | 280 GB |
| FP16 / BF16 | 2 bytes | 14 GB | 140 GB |
| INT8 | 1 byte | 7 GB | 70 GB |
| INT4 | 0.5 byte | 3.5 GB | 35 GB |

```python
def weight_memory_gb(n_params_billion, bytes_per_param):
    return n_params_billion * bytes_per_param   # 10^9 × bytes ≈ GB

weight_memory_gb(7, 2)    # 14  -> 一張 16GB+ 顯卡勉強放得下權重
weight_memory_gb(70, 2)   # 140 -> 需多張 GPU
weight_memory_gb(70, 0.5) # 35  -> 量化後單張大記憶體卡或高記憶體 Mac 可跑
```

降低精度以縮小模型，就是 [[quantization]]，是在本機以 [[llama-cpp]] 等工具跑大模型的關鍵。

**推論時的額外開銷**（上表只是權重本身）：
- [[kv-cache]]：隨 [[context-window]] 與同時服務的請求數線性成長，長上下文時可能與權重同等量級。
- 激活值（[[hidden-state]]）與框架 overhead：通常再加一成到兩成。
- 經驗法則：權重大小 × 1.2 再加上 KV cache 的預算。

**訓練的記憶體遠大於推論**：除了權重，還要存梯度與優化器狀態（以常見的 Adam 混合精度訓練，經驗上每參數約 16 bytes 左右，7B 就約 112 GB，尚未計入激活值），所以訓練需要多卡並行；而像 [[lora]] 這類方法只訓練少量額外參數，大幅降低門檻（見 [[fine-tuning]]）。

### 總參數 vs 活躍參數（MoE）

在 [[mixture-of-experts]] 模型中，FFN 被換成許多「專家」，每個 token 只用其中幾個。於是要分開看：

- **總參數**：全部載進記憶體所需（決定要多少 GPU 記憶體）。
- **活躍參數**：每個 token 實際參與運算的量（決定每個 token 的計算成本與速度）。

例：Mixtral 8x7B 總計 47B，每 token 活躍 13B（論文自報）。

## 優點與代價

優點（愈多參數）：
- 通常能力更強、更能記憶知識、更易湧現新能力（見 [[scaling-laws]]、[[llm-capability-inflection-points]]）。

代價與迷思：
- 記憶體、算力、電費、延遲全部變貴。
- **參數量 ≠ 品質**：資料品質、訓練量（token 數）、訓練後調整（[[rlhf]]、[[reasoning-models]]）影響極大。LLaMA 論文的核心主張之一正是：用更多資料訓練較小的模型，推論更划算（論文自報 LLaMA-13B 在多數基準上勝過 GPT-3 175B）。
- 閉源模型常不公開參數量，網路傳聞不可靠。
- 多模態與 MoE 使「幾 B」更難一句話比較。

> 已對照：LLaMA 論文摘要明確寫 LLaMA-13B 在多數基準上勝過 GPT-3（175B），且 LLaMA-65B 與 Chinchilla-70B、PaLM-540B 相當（論文自報）。

## 與相似方法的比較

| 概念 | 不同處 |
|---|---|
| Parameters | 訓練學得、推論時固定 |
| Hyperparameters（超參數） | 人事先設定，如層數、學習率、維度 |
| [[hidden-state]] | 每次執行才產生的中間向量 |
| Tokens（訓練資料量） | 看過多少資料，不是模型大小 |
| FLOPs | 運算量；約略是「2 × 活躍參數 × token 數」（每個 token 推論） |

## 實例

- 2017-06：原始 Transformer 論文：base 模型約數千萬級參數（機器翻譯）。
- 2020-05：GPT-3，175B 參數（論文自報）。
- 2023-02：LLaMA 7B–65B，讓研究者可在單機上研究（[[open-weights]] 風潮起點之一）。
- 2024-01：Mixtral，總 47B／活躍 13B。
- 2026-11：transformers v5.24.0 新增 Lara Mini（7.2B 總／0.6B 活躍）、SarvamMoE（105B／30B）→ [[transformers-library]]（來源筆記自報）。
- 2026-11：Z.ai GLM-5.4 為 looped transformer，同一組參數重複使用多次，等於用更多計算而非更多參數換能力 → [[glm]]、[[looped-transformer]]。

## 相關頁面

前一步：[[transformer]]、[[embedding]]。 另見 [[quantization]]、[[mixture-of-experts]]、[[scaling-laws]]、[[kv-cache]]、[[inference]]、[[open-weights]]、[[llama-cpp]]、[[distillation]]、[[llm-basics-learning-path]]。

## 來源

- Brown et al., Language Models are Few-Shot Learners (2020) — https://arxiv.org/abs/2005.14165
- Touvron et al., LLaMA: Open and Efficient Foundation Language Models (2023) — https://arxiv.org/abs/2302.13971
- Jiang et al., Mixtral of Experts (2024) — https://arxiv.org/abs/2401.04088
- Vaswani et al., Attention Is All You Need (2017) — https://arxiv.org/abs/1706.03762
