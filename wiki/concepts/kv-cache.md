---
title: KV 快取 (KV Cache)
type: concept
tags: [inference, memory, attention, vllm]
prerequisites: [attention, token, inference]
sources: [raw/processed/2026-12/2026-12-31-raschka-state-of-llms-2026.md, https://arxiv.org/abs/2309.06180, https://huggingface.co/docs/transformers/main/en/kv_cache, https://huggingface.co/blog/optimize-llm, https://arxiv.org/abs/1706.03762]
updated: 2026-12-31
---

# KV 快取 (KV Cache)

> 先備知識：[[attention]]、[[token]]、[[inference]]

## 一句話說明
KV cache 就是對「已經算過的 token 的 Key / Value」做 memoization：生成新 token 時直接重用，不再重算整段歷史。

## 為什麼需要它（它解決什麼問題）
在 [[transformer]] 的 [[attention]] 裡，每個 token 會產生三個向量：Query（我在找什麼）、Key（我是什麼）、Value（我帶的內容）。生成下一個 token 時，新 token 的 Query 要和「之前所有 token 的 Key」比對，再加權混合它們的 Value。

關鍵觀察：過去 token 的 K、V 在後續步驟中**不會改變**（因為模型是因果的，只看左邊）。如果每步都重算，生成 N 個 token 要重算 1+2+…+N 次，成本約 O(N²)；把 K、V 存起來，每步只算新 token 那一份，其餘查表即可。

類比：函式 `f(history)` 的中間結果被存進 hash map，下一步只算新增的一格，其他直接 `cache[i]`。

## 怎麼運作
```
kv = []                          # 每層、每個 attention head 各一份
for token in prompt:             # prefill：一次填滿
    kv.append(compute_k_v(token))
while not done:                  # decode：每步只新增一筆
    q, k, v = project(last_token)
    kv.append((k, v))
    out = attention(q, kv)       # 只有 q 是新的，K/V 全是舊的
    last_token = sample(out)
```

### 它有多大
每個 token 每層要存 K 與 V 兩份。粗估：

`大小 ≈ 2 × 層數 × KV head 數 × head 維度 × 每個數值的位元組 × token 數 × 同時請求數`

因此 KV cache 隨「上下文長度 × 並行請求數」線性成長。長上下文（[[context-window]]）或大 batch 時，它常比模型權重本身更吃顯示記憶體。論文 PagedAttention 指出，在 13B 模型上，KV cache 可佔去單一 GPU 相當大的記憶體並因碎片而浪費（細節見論文）。

縮小它的方法：減少 KV head 數（Multi-Query / Grouped-Query Attention）、把 cache 做 [[quantization]]、滑動視窗只留最近 token、把舊內容淘汰或壓縮。

### PagedAttention 與 block size
傳統做法替每個請求預留一段「連續」記憶體放到最大長度，但實際回答多長事先不知道，造成大量內部/外部碎片，就像早期用 `malloc` 配一大塊連續陣列。

**PagedAttention**（2023-09，vLLM 論文）借用作業系統的虛擬記憶體分頁：把 KV cache 切成固定大小的 **block**（每塊存若干個 token 的 K/V），用 block table 記錄「邏輯位置 → 實體區塊」，不需連續。好處：
- 幾乎沒有碎片，同樣顯示記憶體可同時服務更多請求；
- 多個請求共享相同的前綴（例如共同的 system prompt）時可共用區塊，copy-on-write；
- 論文報告相較當時的系統吞吐提升約 2–4 倍（同延遲水準，論文自報）。

**Block size 的取捨**：block 小 → 碎片少、共享細，但 block table 與核心函式 (kernel) 管理開銷大；block 大 → 管理省、對現代 GPU 更有效率，但最後一塊容易有浪費、前綴共享要整塊吻合才命中。[[vllm]] v0.34.0（2026-11-18）把預設 block size 從 16 提到 64，並預設啟用 extensible KV cache（廠商 release notes）。

### Prefix caching
把常出現的 prompt 前綴（system prompt、長文件）的 KV cache 保留下來，下次相同前綴的請求直接跳過 prefill。許多 API 的「prompt caching」折扣就是這個原理。

## 優點與代價
- 優點：decode 速度從 O(N²) 總成本降為近線性；是所有現代 LLM 服務的標準配備。
- 代價：吃記憶體；多使用者時要管理生命週期與淘汰；改變模型結構（如 attention 型態）時 cache 格式也要跟著變，所以在 [[transformers-library]] 裡 cache API 時有改版。

## 與相似方法的比較
- 與 [[agent-memory]]：KV cache 是單次推論內的「工作記憶體」，隨請求結束而消失；agent memory 是跨對話保存的外部知識。
- 與一般 memoization：差別在於 cache 內容是高維張量、體積龐大，且要與 GPU 記憶體管理一起設計。
- 與 [[rag]]：RAG 是把外部文件塞進 prompt；KV cache 則是加速「已在 prompt 裡」的內容。

## 實例
- 2026-12-31 — Raschka 年度回顧整理縮小 KV cache 的架構手段：GQA（Muse Glimmer 1.5 有 32 個 query head 僅 2 個 KV head，縮為 1/16）、滑動視窗注意力（減少快取的 token 數）、MLA（把 key/value 壓成單一向量；DeepSeek-V2 稱最低只用 MHA 的 4% 快取）、跨層 KV 共用（Gemma 4 E4B 前 24 層供 42 層使用）。
- 2026-12-08 — LoopMax 讓草稿器重用 looped 目標模型「最後一輪迴圈」的 KV cache 前綴（比用第一輪好 18–48%），見 [[speculative-decoding]]。
- 2023-09：PagedAttention／vLLM 發表，成為開源推論引擎主流（[[vllm]]）。
- 2026-11-18：vLLM v0.34.0 block size 16→64、extensible KV cache 預設啟用（[[vllm]]）。
- 2026-11-21：transformers v5.24.0 把 `past_key_values`、`cache_params` 更名為 `cache`，舊名仍可用但有 deprecation 警告（[[transformers-library]]）。
- 2026-12-01：**prompt caching 的成本實測**——API 層的 prompt cache 把相同前綴的 KV cache 留存供後續請求便宜讀取（讀 0.05×、寫 1.25× 輸入價），但有存活時間（TTL）。Requesty 分析 coding agent 流量：Claude 預設 5 分鐘，使 23.1% 的帳單用於重建過期快取；GPT 最短 30 分鐘則為 9.3%。休息 8 分鐘的 210k token Opus session，下一輪由約 $0.04 讀取變成約 $1.05 寫入。緩解：每約 4.5 分鐘 keep-alive、改用 1 小時 TTL（寫入 2.0×）。（廠商自家數據；見 [[claude-models]]、[[gpt]]）

- 2026-12-03：**MiniMax MSA2** 從模型結構下手縮小 KV cache：所有 head 共用單一 256 維 KV 向量（MQA）、只對選中的 block 做 attention，每 token 每層 cache 比前代 M3 少 4×；indexer 提前兩層讀 hidden state，讓整份 KV cache 可放主機記憶體並預取（自報，見 [[minimax]]）。

- 2026-12-24 — **KVBits（The 2KB Token）**：把一個 token 所有層的 K/V 壓成單一共用的 2 KB int4 編碼（Qwen3-4B 約 72 倍壓縮），attention 直接對編碼運算、不還原成 bf16；每層只讀寫其中 3/8（環狀區段），使 24 GB GPU 上的解碼比 bf16 FlashDecoding 還快 1.05–1.13 倍，批次可放大 21–32 倍；LongBench 保有 98.8–99.3%（作者自報，僅測 4B–8B；見 [[quantization]]）。
- 2026-12-18 — ReSink 論文：混合模型驅逐 KV 但保留遞迴狀態會讓生成崩壞，需特殊處理邊界 token，見 [[linear-attention]]。

## 相關頁面
[[inference]]、[[attention]]、[[context-window]]、[[quantization]]、[[vllm]]、[[llama-cpp]]、[[agent-memory]]

## 來源
- https://arxiv.org/abs/2309.06180
- https://huggingface.co/docs/transformers/main/en/kv_cache
- https://huggingface.co/blog/optimize-llm
- https://arxiv.org/abs/1706.03762
- raw/processed/2026-11/2026-11-28-vllm-v0-34-0.md
- raw/processed/2026-11/2026-11-28-transformers-v5-24-0.md
- https://www.requesty.ai/blog/claude-5-minute-prompt-cache
- raw/processed/2026-12/2026-12-24-2kb-token-kvbits.md
