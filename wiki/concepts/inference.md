---
title: 推論 (Inference)
type: concept
tags: [inference, serving, latency, throughput]
prerequisites: [transformer, token, parameters]
sources: [raw/processed/2026-12/2026-12-18-openai-etched-kernels.md, https://huggingface.co/blog/optimize-llm, https://huggingface.co/docs/transformers/main/en/llm_tutorial_optimization, https://arxiv.org/abs/2309.06180, https://arxiv.org/abs/2005.14165]
updated: 2026-12-18
---

# 推論 (Inference)

> 先備知識：[[transformer]]、[[token]]、[[parameters]]

## 一句話說明
推論就是「拿已經訓練好的模型來用」：輸入一段文字（prompt），模型一個 [[token]] 一個 token 地算出回答。訓練是「寫出並編譯程式」，推論則是「在線上執行它」。

## 為什麼需要它（它解決什麼問題）
模型訓練完（見 [[pretraining]]、[[fine-tuning]]）之後，真正產生價值的是無數次的呼叫。訓練只做一次（或少數幾次），推論卻每天發生數億次，所以推論的成本與速度決定了產品能不能賺錢、使用者願不願意等。

與訓練相比，兩者的差別很像「build」與「runtime」：

| | 訓練 | 推論 |
|---|---|---|
| 目的 | 調整 [[parameters]]（權重）讓模型變準 | 固定權重，只算輸出 |
| 需要的運算 | 前向 + 反向傳播 + 更新權重 | 只有前向計算 |
| 記憶體 | 權重 + 梯度 + 優化器狀態，數倍於模型大小 | 權重 + [[kv-cache]] |
| 瓶頸 | 算力（大量 GPU 長時間） | 常是記憶體頻寬與延遲 |
| 頻率 | 一次性、昂貴 | 每個請求都發生、要即時 |

## 怎麼運作
LLM 是自回歸（autoregressive）的：每次只預測「下一個 token」，把它接在輸入後面，再預測下一個，直到遇到結束符號。一次完整回答分成兩個階段：

1. **Prefill（預填）**：把整段 prompt 一次餵進去，平行計算每個位置的 [[hidden-state]]，並把中間結果存進 [[kv-cache]]。這階段可以高度平行，GPU 算力吃滿，屬於「計算受限」（compute-bound）。使用者感受到的「第一個字多久出現」（Time To First Token, TTFT）主要由它決定。
2. **Decode（解碼）**：之後每步只處理「剛生成的那一個 token」，但必須把整個模型的權重從顯示記憶體讀一遍。每步運算量小、讀取量大，屬於「記憶體頻寬受限」（memory-bound）。每個 token 之間的間隔（Time Per Output Token, TPOT）由它決定。

```
cache = {}
logits = model.prefill(prompt, cache)        # 一次處理整段 prompt
while not done:
    tok = sample(logits)                      # 取樣下一個 token
    logits = model.decode_step(tok, cache)    # 只算 1 個 token，重用 cache
```

類比：prefill 像「啟動時把設定檔整個讀進記憶體並建索引」，decode 像「之後每個請求只做一次查表」。沒有 cache 的話，每一步都得重算整段歷史，成本隨長度平方成長。

### 延遲 vs 吞吐
- **延遲（latency）**：單一請求多快完成（TTFT、TPOT、總時間）。
- **吞吐（throughput）**：整台機器每秒能產生多少 token（所有使用者加總）。

兩者常互相拉扯。因為 decode 是記憶體受限，GPU 其實「閒著」；同時處理更多請求，讀一次權重可以服務多個請求，吞吐大增，但每個請求要排隊、延遲變高。

### Batching（批次處理）
把多個請求合併成一個 batch 一起算，以攤平「讀權重」的成本，就像資料庫把多筆寫入合併成一次 I/O。簡單的 static batching 要等整批都結束才能換新請求，短回答被長回答拖住。現代引擎用 **continuous batching**（連續批次）：每生成一個 token 就檢查，完成的請求立刻退出、新請求立刻補位。[[vllm]] 這類引擎搭配分頁式的 KV cache 管理（見 [[kv-cache]]）讓 batch 能塞進更多請求。

## 優點與代價
- 優點：不需再訓練、可水平擴展、可用各種最佳化（[[quantization]]、快取、投機解碼 speculative decoding 等）加速。
- 代價：
  - 長上下文（[[context-window]]）使 KV cache 暴增，吃光顯示記憶體。
  - 吞吐與延遲需取捨。
  - 推理型模型（[[reasoning-models]]）會先產生大量「思考 token」，推論成本明顯提高。

常見的加速手段：量化縮小權重、[[mixture-of-experts]] 讓每個 token 只啟動部分參數、[[distillation]] 訓練更小的模型、提高 KV cache 利用率、廠商提供的「快速模式」（以較高價格換較低延遲）。

## 與相似方法的比較
- 雲端 API 推論（OpenAI、Anthropic 等）：按 token 計價，不用管硬體。
- 自架服務（[[vllm]] 等）：追求高吞吐、多使用者。
- 本機推論（[[llama-cpp]]）：單人使用、低記憶體，常配合量化模型。

## 實例
- 2026-12-18 — OpenAI × Etched：模型自寫新晶片 kernel，自報 Gated MLA kernel 達 roofline 97%、DeepSeek-V3.1 decode 並行度 256 提速 116%（prefill＝處理輸入提示階段，decode＝逐 token 生成階段；見 [[openai]]）。
- 2020-05：GPT-3 以 API 形式提供，推論服務化成為商業模式的起點（見 [[gpt]]）。
- 2023-09：PagedAttention／vLLM 論文以分頁方式管理 KV cache，大幅提升吞吐（見 [[kv-cache]]）。
- 2026-11-09：Anthropic Claude Fable 5.2 的 fast mode 號稱最高 2.5 倍速，定價 $8/$40 每百萬輸入/輸出 token（廠商自報；見 [[claude-models]]）。可看出輸入與輸出 token 分開計價，反映 prefill 與 decode 成本不同。
- 2026-11-18：vLLM v0.34.0 預設啟用 extensible KV cache，並把 block size 從 16 調到 64（見 [[vllm]]）。

## 相關頁面
[[kv-cache]]、[[quantization]]、[[mixture-of-experts]]、[[vllm]]、[[llama-cpp]]、[[transformer]]、[[context-window]]、[[reasoning-models]]

## 來源
- https://huggingface.co/blog/optimize-llm
- https://huggingface.co/docs/transformers/main/en/llm_tutorial_optimization
- https://arxiv.org/abs/2309.06180
- https://arxiv.org/abs/2005.14165
- raw/processed/2026-11/2026-11-28-claude-fable-mythos-5-2.md
- raw/processed/2026-11/2026-11-28-vllm-v0-34-0.md
