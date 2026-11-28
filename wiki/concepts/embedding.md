---
title: 嵌入向量 (Embedding)
type: concept
tags: [foundation, vector, representation]
prerequisites: [token]
sources: [https://arxiv.org/abs/1301.3781, https://arxiv.org/abs/1706.03762, https://arxiv.org/abs/2104.09864]
updated: 2026-11-28
---

# 嵌入向量 (Embedding)

> 先備知識：[[token]]

## 一句話說明

Embedding 是把離散的東西（一個 token、一句話、一張圖）對應成一串浮點數（向量）的做法，並且讓「意思相近的東西，向量也彼此靠近」。

## 為什麼需要它（它解決什麼問題）

[[token]] 只是整數編號：`"cat"=5012`、`"dog"=8841`、`"car"=5013`。編號之間的大小與距離毫無意義——5012 與 5013 相鄰只是巧合，沒有人會說 cat 比較像 car。神經網路做的是乘法與加法，需要的是「可以做連續運算、且距離有意義」的表示。

類比：one-hot 編碼像是把每個詞當成資料庫的主鍵，兩兩之間完全無關；embedding 則像給每個詞一組「座標」，座標靠近就代表語意（或用法）相近。這讓模型能把「從 cat 學到的東西」自動套用到 dog 上，也就是泛化。

## 怎麼運作

### 1. 就是一張可學習的查表

```python
# 詞彙表 V 個 token，每個對應一個 d 維向量
E = random_matrix(V, d)          # 形狀 [V, d]，這就是 embedding 矩陣

def embed(token_ids):
    return [E[i] for i in token_ids]   # 單純的陣列索引（查表）
```

例如詞彙表 32,000、維度 4,096 的模型（LLaMA-7B 規模），這張表有 32,000 × 4,096 ≈ 1.3 億個數字，屬於模型 [[parameters]] 的一部分。維度 d 同時也是 [[transformer]] 各層向量的寬度（見 [[hidden-state]]）。

### 2. 這張表是「訓練出來的」

一開始是隨機數字。在 [[pretraining]] 期間，模型反覆預測下一個 token，錯誤會透過反向傳播（backpropagation，用微積分算出每個數字該往哪調）微調 E 的每一列。久而久之，用法相近的詞會被推到相近的位置。

這個「由預測任務自然學出語意座標」的想法，在 2013 年 Mikolov 等人的 word2vec 論文（arXiv:1301.3781）中被廣泛推廣：他們展示可以用簡單的模型從大量文字學出詞向量，並且向量之間出現類似「king − man + woman ≈ queen」的線性關係。

> 出處說明：arXiv:1301.3781 的摘要談的是以低成本訓練高品質詞向量（1.6B 詞資料集、不到一天），並未提到 king−man+woman 這個例子；這類「向量偏移 = 語意關係」的分析較早見於 Mikolov、Yih、Zweig 的〈Linguistic Regularities in Continuous Space Word Representations〉（NAACL 2013，https://aclanthology.org/N13-1090/）。本輪只確認了該論文標題與作者，未讀到全文，故該範例的逐字出處仍未逐段核對，維持保守寫法。

### 3. 「靠近」怎麼量？

最常用的是餘弦相似度（cosine similarity）：兩個向量夾角的餘弦，範圍 −1 到 1，越接近 1 越相似。

```python
def cosine(a, b):
    return dot(a, b) / (norm(a) * norm(b))
```

### 4. 位置也要編碼

Transformer 的 [[attention]] 本身看不出順序，所以要額外注入位置資訊。原論文把正弦波形的「位置向量」直接加到 token embedding 上；現代 LLM 多用 RoPE（旋轉位置編碼，arXiv:2104.09864），在 attention 內部以旋轉的方式表達相對位置。

### 5. 兩種容易混淆的用法

1. **模型內部的輸入 embedding**：上面所述，是 LLM 第 0 層的輸入，每個 token 一個向量；進入各層後，向量會被逐層改寫（那時叫 [[hidden-state]]，同一位置的向量已混入上下文資訊，不再是單純的「詞本身」）。
2. **獨立的 embedding 模型**：專門把整句／整段文字壓成「一個」向量（例如 768 或 1536 維），用來做語意搜尋、分類、聚類。典型流程：把文件切塊 → 各算一個向量 → 存進向量資料庫 → 查詢時算查詢向量，找最近鄰。這是 [[rag]]（檢索增強生成）的基礎，也常用於 [[agent-memory]]。

## 優點與代價

優點：
- 把離散符號變成可微分、可做距離運算的連續表示。
- 語意相近者靠近，帶來泛化與語意搜尋。
- 同一套思想可擴展到圖像、音訊（見 [[multimodal]]）：把圖片切塊後也投影成向量，與文字 embedding 擺在同一序列。

代價：
- 向量的每一維沒有人類可讀的意義，難以直接解釋。
- 多義詞（bank：銀行／河岸）在輸入 embedding 層只有一個向量，要靠後續層根據上下文消歧。
- Embedding 矩陣大小 = 詞彙表 × 維度，詞彙表越大參數越多（部分小模型中占比相當可觀）。
- 獨立 embedding 模型有版本鎖定問題：換模型後舊向量不能與新向量比較，必須全部重算（類似換了 hash 函式要 rehash）。
- 搜尋用的向量會壓縮資訊，精確關鍵字、數字常匹配不佳。

## 與相似方法的比較

| 表示法 | 特色 |
|---|---|
| One-hot | 每個 token 一個獨立維度，稀疏、無語意 |
| TF-IDF／關鍵字統計 | 稀疏，擅長精確詞匹配，不懂同義 |
| 靜態詞向量（word2vec） | 一詞一向量，不隨上下文改變 |
| 上下文向量（LLM 內部 hidden state） | 同一個詞在不同句子得到不同向量 |

## 實例

- 2013-01：word2vec 提出高效學習詞向量的方法。
- 2017-06：Transformer 以 token embedding 加位置編碼作為輸入。
- 2021-04：RoPE 把位置資訊移入 attention 計算，成為許多開放權重模型的標配。
- 2026-11：transformers v5.24.0 新增的多個模型（含 MoE 架構）仍沿用「token → embedding → 多層」流程 → [[transformers-library]]。
- 實務：RAG 系統先用 embedding 模型找出相關文件，再交給 LLM 回答 → [[rag]]。

## 相關頁面

前一步：[[token]]。 下一步：[[attention]]、[[transformer]]、[[hidden-state]]。 另見 [[rag]]、[[agent-memory]]、[[parameters]]、[[llm-basics-learning-path]]。

## 來源

- Mikolov et al., Efficient Estimation of Word Representations in Vector Space (2013) — https://arxiv.org/abs/1301.3781
- Vaswani et al., Attention Is All You Need (2017) — https://arxiv.org/abs/1706.03762
- Su et al., RoFormer: Rotary Position Embedding (2021) — https://arxiv.org/abs/2104.09864
