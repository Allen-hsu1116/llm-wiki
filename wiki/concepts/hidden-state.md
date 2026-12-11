---
title: 隱藏狀態 (Hidden State / Residual Stream)
type: concept
tags: [internals, representation, interpretability]
prerequisites: [embedding, transformer]
sources: [https://arxiv.org/abs/1512.03385, https://arxiv.org/abs/1706.03762, https://arxiv.org/abs/2302.13971]
updated: 2026-11-28
---

# 隱藏狀態 (Hidden State)

> 先備知識：[[embedding]]、[[transformer]]

## 一句話說明

Hidden state 是模型內部、每一層對每個 [[token]] 位置算出的那串向量：它是「模型目前對這個位置的理解」，輸入是文字、輸出是機率，夾在中間看不見的，就是它。

## 為什麼需要它（它解決什麼問題）

模型要預測下一個 token，必須把整段上文濃縮成可用的內部表示。這個表示不能只是原始的詞向量（[[embedding]]）——「bank」在「河岸」與「銀行」裡意思不同。需要一個會逐層「被精煉」的工作區：一開始只有詞本身的資訊，越往上層越帶有上下文、語法、事實、甚至「接下來該說什麼」的資訊。Hidden state 就是這個工作區。

為什麼叫「隱藏」？因為它既不是輸入也不是輸出，對使用者不可見，只存在於網路內部。

## 怎麼運作

### 形狀

對一段長度 n 的輸入、模型維度 d，每一層的 hidden state 是一個 n × d 的矩陣：每個位置一個 d 維向量。LLaMA-7B 規模約為 d = 4096、32 層（見 [[parameters]]），所以一個 token 在每層都是 4096 個浮點數。

### 逐層改寫

```python
h = embed(token_ids) + position       # 第 0 層：就是 embedding，形狀 [n, d]
for layer in layers:                  # 例如 32 層
    h = layer(h)                      # 輸入 hidden state，輸出新的 hidden state
logits = h[-1] @ W_out                # 最後一層、最後一位置 -> 對整個詞彙表的分數
next_token = sample(softmax(logits))
```

重點：每層輸入與輸出形狀相同，所以可以無限疊。類似 Unix pipe：每個 stage 吃進一個序列、吐出同形狀的序列。

### Residual stream：共用的「主幹匯流排」

[[transformer]] 的每個子層使用殘差連線（residual connection，ResNet 於 2015 提出）：

```python
h = h + attention(norm(h))     # 子層寫入「增量」，不是覆寫
h = h + feed_forward(norm(h))
```

可以把 hidden state 想成一條貫穿所有層的共享匯流排（可再類比為一塊所有人可讀可寫的共享記憶體／白板）：[[attention]] 與前饋網路（FFN）都從上面「讀」，把算出的結果「加」回去。可解釋性研究（Anthropic 等人的 transformer circuits 系列）因此把它稱為 residual stream，並用它來分析各層元件如何協作。這個觀點的好處是：輸入 embedding 的資訊不會被覆蓋，只是不斷被疊加新資訊，也讓梯度能順利傳回淺層，深層網路才訓練得動。

### 能拿來做什麼

1. **產生輸出**：最後一層、最後一個位置的 hidden state，乘上輸出矩陣得到詞彙表上的分數（logits），再 softmax 成機率。
2. **當作 embedding 用**：取某一層（常是倒數幾層）的 hidden state 平均或取特定位置，當作整句的向量表示（獨立 embedding 模型常這樣訓練出來）。
3. **探針（probing）與可解釋性**：訓練一個小分類器去讀某層 hidden state，看那層是否「已經知道」某屬性（例如詞性、事實、情緒）；或直接對向量做加減來觀察／改變模型行為（activation steering）。
4. **KV cache 的來源**：每層的 K、V 是由該層輸入的 hidden state 投影出來的，生成時把它們快取起來，就是 [[kv-cache]]。注意快取的是 K/V，而不是 hidden state 本身。
5. **蒸餾與推測解碼**：有些做法讓小模型模仿大模型的中間 hidden state（見 [[distillation]]）。
6. **Looped Transformer**：反覆對同一個 hidden state 套用同一組層，等於「在潛在空間裡多想幾輪」，見 [[looped-transformer]]。

## 優點與代價

優點：
- 提供統一、固定形狀的內部表示，利於堆疊很多層。
- 殘差設計使深層訓練穩定，並讓各層元件可分工、可分析。
- 是 probing、steering 等可解釋性研究的切入點。

代價：
- 維度高（數千維）且不具人類可讀意義；常出現「一個維度混多種概念」的疊加（superposition）現象，難以直接解讀。
- 每層、每位置都要保留或重算，激活值（activations）佔記憶體：訓練時須存起來做反向傳播，是訓練記憶體的大宗之一。
- 部分 token 位置的 hidden state 數值特別大（所謂 massive activations / attention sink 現象），會影響量化（[[quantization]]）難度。

> 來源對照：massive activations 見 Sun 等（arXiv:2402.17762）——極少數啟動值可比其他大約 10 萬倍，且數值幾乎不隨輸入改變，像內建的偏置項，並把 attention 機率拉向對應 token；attention sink 見 StreamingLLM（arXiv:2309.17453）——模型會對序列開頭的 token 給予很高的注意力，即使它們沒有語意，保留這些 token 的 KV 就能讓固定視窗的模型串流處理極長文字。

## 與相似方法的比較

| 名稱 | 是什麼 | 何時存在 |
|---|---|---|
| Embedding（輸入） | 第 0 層，僅查表得到，沒有上下文 | 輸入端 |
| Hidden state | 第 1…N 層，混入上下文 | 模型內部 |
| Logits | 最後對詞彙表的分數 | 輸出端 |
| [[parameters]]（權重） | 固定、訓練後不變 | 全程相同 |
| KV cache | 各層 K/V 的快取 | 推論時 |

最關鍵的區分：**權重是程式（固定）、hidden state 是這次執行時的變數（隨輸入而變）**。

在 RNN 的語境，「hidden state」是跨時間步傳遞的記憶；在 Transformer 中沿用這個名詞，但它是各位置、各層的向量，記憶則靠 attention 回看。

## 實例

- 2015-12：ResNet 提出殘差連線，成為之後 Transformer 的標準配備。
- 2017-06：Transformer 把殘差連線與 attention 結合。
- 2021：Anthropic 的 transformer circuits 研究（Elhage 等）提出以 residual stream 分析模型：模型由 token embedding、一串殘差區塊、token unembedding 組成；attention 與 MLP 各自透過線性投影從 residual stream「讀」，再把結果以線性投影「加」回去，所有元件靠讀寫 stream 的不同子空間互相溝通（官方文章，已對照）。
- 2023-02：LLaMA-7B 為 32 層、4096 維（見 [[parameters]]）。
- 2026-11：Z.ai GLM-5.4 被報導為首個 looped transformer（權重未公開），核心就是在 hidden state 上重複套用同一組層 → [[glm]]、[[looped-transformer]]。
- 2026-12 綜述整理如何用 probe 與干預判斷內部向量是否存有知識 → [[latent-knowledge]]。

## 相關頁面

前一步：[[transformer]]、[[attention]]。 另見 [[embedding]]、[[kv-cache]]、[[parameters]]、[[looped-transformer]]、[[distillation]]、[[quantization]]、[[llm-basics-learning-path]]。

## 來源

- He et al., Deep Residual Learning for Image Recognition (2015) — https://arxiv.org/abs/1512.03385
- Vaswani et al., Attention Is All You Need (2017) — https://arxiv.org/abs/1706.03762
- Touvron et al., LLaMA (2023) — https://arxiv.org/abs/2302.13971
- Elhage et al., A Mathematical Framework for Transformer Circuits (2021) — https://transformer-circuits.pub/2021/framework/index.html（已對照官方原文）
- Sun et al., Massive Activations in Large Language Models (2024) — https://arxiv.org/abs/2402.17762
- Xiao et al., Efficient Streaming Language Models with Attention Sinks (2023) — https://arxiv.org/abs/2309.17453
