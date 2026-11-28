---
title: 上下文視窗 (Context Window)
type: concept
tags: [foundation, limits, inference]
prerequisites: [token, attention]
sources: [https://arxiv.org/abs/2005.14165, https://arxiv.org/abs/2307.03172, https://arxiv.org/abs/2205.14135, https://arxiv.org/abs/2104.09864]
updated: 2026-11-28
---

# 上下文視窗 (Context Window)

> 先備知識：[[token]]、[[attention]]

## 一句話說明

Context window 是模型「一次呼叫」最多能看（輸入加輸出）的 [[token]] 數量上限；它是模型的工作記憶，超出的部分模型就是看不到。

## 為什麼需要它（它解決什麼問題）

LLM 本身是**無狀態**的：像一個純函式 `f(token 序列) -> 下一個 token`，不會記得上一次呼叫的內容。你在聊天介面感覺它「記得」前面的對話，其實是每次都把整段歷史重新送進去。這段「每次要送進去的全部內容」就是 context（上下文），而能容納的上限就是 context window。

視窗有上限，主要有兩個原因：

1. **成本**：[[attention]] 計算隨長度成 O(n²)，每多一個 token，每層都要與所有先前 token 互動。
2. **訓練長度與位置編碼**：模型在特定長度範圍內訓練、驗證過；超出訓練長度的位置，表現往往劣化（取決於位置編碼設計，如 RoPE 與其外推技巧）。

## 怎麼運作

### 視窗裡裝什麼

```
[ system prompt | 對話歷史 | 工具定義與結果 | 檢索到的文件 | 你這次的問題 | 模型已輸出的內容 ]
 \________________________ 全部加總 <= context window ________________________/
```

輸入與輸出共用同一個額度：若視窗 200K、輸入用了 190K，最多只剩 10K 可輸出（多數 API 另有獨立的最大輸出上限）。

### 超出了怎麼辦

- API 直接報錯，或截斷最舊內容（取決於產品）。
- 應用層策略：摘要舊對話、滑動視窗（只留最近 N 輪）、把長文件切塊放進向量資料庫、需要時才取回（[[rag]]）、把狀態寫到外部檔案（[[agent-memory]]）。這些都是在「小而貴的 RAM」與「大而便宜的磁碟」之間做分層，概念上像作業系統的記憶體階層。

### 視窗變大的技術

- **位置編碼外推**：RoPE（arXiv:2104.09864）及各種縮放、插值技巧，讓模型能處理比原訓練更長的序列。
- **更有效率的 attention 實作**：FlashAttention（arXiv:2205.14135）讓精確 attention 的記憶體開銷大幅下降。
- **[[kv-cache]] 管理**：長 context 的主要記憶體負擔是 KV cache，它隨 token 數與層數線性成長；分頁式管理（如 vLLM 的 PagedAttention 思路）減少浪費。
- **[[quantization]] KV cache**、滑動視窗 attention、稀疏 attention 等。
- 訓練時逐步拉長序列長度（長上下文的繼續預訓練，見 [[pretraining]]）。

### 單位提醒

視窗以 token 計，不是字數。英文約 1 token ≈ 0.75 單字；中文、程式碼通常更耗 token（見 [[token]]）。同樣 200K 的視窗，容納的中文字數往往比英文單字數少。

## 優點與代價

視窗越大：
- 可一次塞入整份文件、整個程式庫、長對話，減少切塊與檢索的工程。
- 對 [[llm-agent]] 重要：agent 的工具輸出、思考過程都累積在視窗內。

代價：
- **成本與延遲**：預填（prefill，處理輸入）時間隨長度增加；KV cache 占 GPU 記憶體，限制同時服務的人數（見 [[inference]]）。API 以輸入 token 計價，長 context 每次都要付。
- **利用不均**：「Lost in the Middle」（2023-07，arXiv:2307.03172）發現，關鍵資訊位於長輸入中段時，模型表現較差，在開頭或結尾較好——有視窗不代表有效利用。
- **雜訊與干擾**：塞太多無關內容可能降低準確度（亦可能增加 [[hallucination]]）。
- 「宣稱視窗大小」≠「在該長度下仍可靠」；長度的基準測試（[[benchmark]]）常顯示長度愈長分數愈低。

> 官方數據（已對照）：Anthropic 目前 Claude Fable 5.2、Opus 5.5、Sonnet 5.5、Haiku 5.5 皆為 1M token 視窗、單次最大輸出 128K token；Opus 4.5 與更早的 4.x 部分型號為 200K。Gemini 4 Hydrogen 與 Neon 為 1M 視窗。GPT-6 的確切視窗在本輪未查到官方數字，仍不列。

## 與相似方法的比較

| 概念 | 差別 |
|---|---|
| Context window | 單次呼叫可見的全部 token；揮發性，呼叫結束即消失 |
| [[kv-cache]] | 為了不重算而存的中間結果，是視窗內容的「快取」，不是額外記憶 |
| [[parameters]]（權重） | 訓練時學進去的長期知識，推論時不變 |
| [[rag]] / [[agent-memory]] | 外部儲存，按需放回視窗 |
| Fine-tuning（[[fine-tuning]]） | 改權重，讓知識「內化」，不佔視窗 |

簡單類比：權重是硬碟上的程式與資料、context window 是 RAM、外部資料庫是雲端儲存。

## 實例

- 2019：GPT-2 視窗為 1024 token（一般所知）。
- 2020-05：GPT-3 視窗為 2048 token（[[token]] 數）（論文：Language Models are Few-Shot Learners）。
- 2023-07：Lost in the Middle 揭露長視窗的位置偏誤。
- 2020 年代中後期：主流商用模型視窗已從數千 token 成長到數十萬乃至百萬級，成為商品規格之一。

- 2026-11：Claude 現行系列 1M token 視窗（Anthropic 模型總覽）；Gemini 4 Hydrogen／Neon 1M token（Google 官方發布文）→ [[claude-models]]、[[gemini]]。

- 2026-11：Anthropic 的 agent memory 文章（2026-11-06）討論在視窗有限下，如何讓 agent 跨工作階段保留資訊 → [[agent-memory]]、[[claude-models]]。
- 2026-11：vLLM v0.34.0 預設 extensible KV cache、block size 16→64，是為長 context 與高併發的 KV cache 管理服務 → [[vllm]]。

## 相關頁面

前一步：[[attention]]、[[token]]。 另見 [[kv-cache]]、[[rag]]、[[agent-memory]]、[[llm-agent]]、[[inference]]、[[parameters]]、[[transformer]]、[[llm-basics-learning-path]]。

## 來源
- https://platform.claude.com/docs/en/about-claude/models/overview （Claude 模型總覽）
- https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/
- https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen/

- Brown et al., Language Models are Few-Shot Learners (2020) — https://arxiv.org/abs/2005.14165
- Liu et al., Lost in the Middle: How Language Models Use Long Contexts (2023) — https://arxiv.org/abs/2307.03172
- Dao et al., FlashAttention (2022) — https://arxiv.org/abs/2205.14135
- Su et al., RoFormer: Rotary Position Embedding (2021) — https://arxiv.org/abs/2104.09864
