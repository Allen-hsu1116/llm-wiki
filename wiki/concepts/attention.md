---
title: 注意力機制 (Attention / Self-Attention / Multi-Head)
type: concept
tags: [architecture, attention, complexity]
prerequisites: [token, embedding]
sources: [https://arxiv.org/abs/1706.03762, https://arxiv.org/abs/2205.14135, https://arxiv.org/abs/2307.03172]
updated: 2026-11-28
---

# 注意力機制 (Attention)

> 先備知識：[[token]]、[[embedding]]

## 一句話說明

Attention 讓序列中每個位置（每個 [[token]] 的向量）能「回頭看」其他位置，依相關程度加權取回資訊；它是 [[transformer]] 的核心零件。

## 為什麼需要它（它解決什麼問題）

理解一句話需要跨詞的資訊：「The animal didn't cross the street because **it** was too tired」中的 it 指誰？要把 it 與前面的 animal 連起來。舊的 RNN 靠一個不斷更新的固定大小狀態去「傳話」，距離越遠越易失真。Attention 的做法是：每個位置直接對所有其他位置打分數，一步取得需要的資訊，不管多遠。

## 怎麼運作

### 類比：軟性的 hash map 查詢

一般 hash map：用 key 精確查出一個 value。Attention 是「模糊版」：用 query 與所有 key 比相似度，再把所有 value 依相似度加權平均。

### Self-attention 步驟

序列中每個位置的向量 x（見 [[embedding]]、[[hidden-state]]）先用三個可學習矩陣投影成三個向量：

- **Query（Q）**：我在找什麼？
- **Key（K）**：我能被什麼樣的查詢找到？
- **Value（V）**：被找到時，我提供什麼內容？

```python
def self_attention(X):                  # X: [n, d]，n 個位置
    Q, K, V = X @ Wq, X @ Wk, X @ Wv    # 三個線性投影（Wq/Wk/Wv 是 parameters）
    scores = Q @ K.T / sqrt(d_k)        # [n, n]：每對位置的相關分數
    scores = mask_future(scores)        # decoder-only：位置 i 看不到 i 之後
    weights = softmax(scores, axis=-1)  # 每列變成加總為 1 的權重
    return weights @ V                  # 每個位置 = 對所有 value 加權平均
```

- 除以 sqrt(d_k) 是為了避免分數過大使 softmax 過於極端（原論文的 scaled dot-product attention）。
- softmax 把任意實數分數轉成機率般的權重（和為 1）。
- 「Self」表示 Q、K、V 都來自同一個序列；若 Q 來自一個序列、K/V 來自另一個（如翻譯時解碼端看編碼端），稱為 cross-attention。
- 因果遮罩（causal mask）：生成式模型訓練時，不能偷看未來的答案，所以位置 i 只對 ≤ i 的位置有權重。

### Multi-head：多組並行的 attention

單一組 Q/K/V 只能學到一種「關聯模式」。Multi-head 把向量切成 h 份（原論文 base 模型 h=8），每個 head 用自己的 Q/K/V 投影獨立做 attention，最後把結果拼起來再過一次線性層。像是多個索引同時以不同角度查詢：有的 head 偏重語法關係、有的追蹤指代、有的看相鄰詞。研究者觀察到不同 head 確有分工，但並非每個 head 都有清楚、可解釋的功能。

> 來源對照：Voita 等（2019，arXiv:1905.09418）分析機器翻譯 Transformer 的 encoder，發現最重要、最有把握的 head 常有一致且可用語言學解釋的角色（如指向相鄰詞、句法關係），而剪枝時這些「專門化 head」最後才被剪掉；同時多數 head 可以移除而品質幾乎不變（英俄翻譯剪掉 48 個 encoder head 中的 38 個，BLEU 僅降 0.15）。注意此為單一任務、單一模型類型的結論，不等於所有現代 LLM 都如此。

### 複雜度：為什麼是 O(n²)

`scores` 是 n × n 的矩陣：序列長度 n 個 token，就要算 n² 對分數。

- n = 1,000：每個 head 每層約 100 萬個分數。
- n = 128,000：約 164 億個分數；長度乘 128，成本乘約 16,000。

計算量與（若天真實作）記憶體都隨 n 平方成長，這是長上下文昂貴的根本原因（見 [[context-window]]）。

兩個重要的緩解手段：

1. **FlashAttention**（2022-05，arXiv:2205.14135）：結果與標準 attention 完全相同（精確），但用分塊（tiling）計算，避免把 n × n 矩陣整個寫進 GPU 的慢速記憶體，主要省下的是記憶體讀寫而非運算次數。是「IO-aware」的好例子：瓶頸常在搬資料而非算數。
2. **[[kv-cache]]**：生成時，過去 token 的 K、V 不會變，所以快取起來，新 token 只需算自己的 Q 與一次對舊 K/V 的查詢，每步成本從 O(n²) 降到 O(n)（但快取要佔記憶體，且總成本仍隨長度成長）。類似 memoization。

另有稀疏注意力、滑動視窗、線性注意力、分組查詢（GQA）等近似或變體，以犧牲部分能力換取效率。

## 優點與代價

優點：
- 任意兩位置一步連通，長距離依賴好學。
- 全部位置可平行計算（訓練時）。
- 權重矩陣可視覺化，提供一定程度的可觀察性。

代價：
- O(n²) 時間與（未優化時）記憶體。
- 推論時 KV cache 隨長度與層數線性增長，吃光 GPU 記憶體（見 [[inference]]）。
- 容量不等於利用率：研究發現當關鍵資訊在長輸入的「中間」時，模型表現明顯較差，頭尾較好（Lost in the Middle，2023-07，arXiv:2307.03172）。
- 對順序無感，需另外注入位置資訊。

## 與相似方法的比較

| 方法 | 看多遠 | 長度成本 |
|---|---|---|
| RNN | 理論無限、實際衰減 | O(n)，不可平行 |
| 卷積 | 受核大小限制 | O(n)，需堆疊才看得遠 |
| Full attention | 全序列 | O(n²) |
| 滑動視窗／稀疏 attention | 局部＋少數全域 | 近 O(n) |

## 實例

- 2017-06：「Attention Is All You Need」確立 scaled dot-product 與 multi-head（8 head、base 模型）。
- 2022-05：FlashAttention 成為訓練／推論的標準實作之一。
- 2023-07：Lost in the Middle 揭露長上下文的利用不均。
- 2026-11：vLLM v0.34.0 預設啟用 extensible KV cache，並把 block size 由 16 改為 64，皆是為了降低 attention 推論時的記憶體管理成本 → [[vllm]]（廠商 release notes 自報）。

- 2026-11-25：Stable Gated DeltaNet-2 論文處理線性注意力長上下文訓練不穩 → [[linear-attention]]。

## 相關頁面
- [[linear-attention]]（以固定大小遞迴狀態取代全注意力）
- [[flash-attention]]（精確但更省記憶體搬運的實作）

前一步：[[embedding]]。 下一步：[[transformer]]、[[hidden-state]]。 另見 [[kv-cache]]、[[context-window]]、[[inference]]、[[mixture-of-experts]]、[[llm-basics-learning-path]]。

## 來源
- https://arxiv.org/abs/1905.09418 （Voita et al., 2019）
- https://jalammar.github.io/illustrated-transformer/ （Jay Alammar, The Illustrated Transformer，2018-06-27：圖解 Q/K/V、multi-head、位置編碼）

- Vaswani et al., Attention Is All You Need (2017) — https://arxiv.org/abs/1706.03762
- Dao et al., FlashAttention (2022) — https://arxiv.org/abs/2205.14135
- Liu et al., Lost in the Middle (2023) — https://arxiv.org/abs/2307.03172
