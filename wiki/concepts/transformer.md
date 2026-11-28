---
title: Transformer 架構 (Transformer)
type: concept
tags: [architecture, foundation, attention]
prerequisites: [token, embedding]
sources: [https://arxiv.org/abs/1706.03762, https://arxiv.org/abs/1512.03385, https://arxiv.org/abs/2104.09864, https://arxiv.org/abs/2005.14165]
updated: 2026-11-28
---

# Transformer 架構

> 先備知識：[[token]]、[[embedding]]

## 一句話說明

Transformer 是 2017 年提出的神經網路架構：把輸入切成一串 [[token]]，轉成向量後，反覆堆疊「讓每個位置互相看彼此（[[attention]]）＋各自獨立加工（前饋網路）」的區塊；幾乎所有現代大型語言模型（LLM）都是它的變體。

## 為什麼需要它（它解決什麼問題）

在 Transformer 之前，處理文字的主流是 RNN（遞迴神經網路），它像一個 `for` 迴圈：一個字一個字讀，把「到目前為止的記憶」塞進一個固定大小的狀態。這有兩個工程痛點：

1. **無法平行化**：第 t 步必須等第 t-1 步算完，GPU 大量的平行算力用不上，訓練很慢。
2. **遠距離資訊容易遺失**：第 1 個字的資訊要經過幾百次迭代才傳到第 500 個字，像傳話遊戲一樣逐步失真。

2017 年 Vaswani 等人的論文〈Attention Is All You Need〉主張：完全拿掉遞迴，只靠 attention，讓任意兩個位置「一步直達」。他們在 WMT 2014 英德翻譯拿到 28.4 BLEU（翻譯品質指標），英法翻譯 41.8 BLEU，且只用 8 張 GPU 訓練 3.5 天（論文自報）。重點不只是分數，而是**訓練可以大規模平行**，這使得後來把模型與資料放大成百上千倍變得可行。

## 怎麼運作

### 整體流程

```
文字 --切分--> token ids --查表--> embedding 向量序列
   + 位置資訊
   -> [ Block 1 ] -> [ Block 2 ] -> ... -> [ Block N ]
   -> 輸出層 -> 對「下一個 token」的機率分佈
```

一個 **Block（區塊／層）** 內有兩個子層，且各自包一層「殘差連線」（residual connection，ResNet 提出的技巧，`x = x + f(x)`，見 [[hidden-state]]）：

```python
def block(x):                       # x: [序列長度, 維度d] 的向量序列
    x = x + self_attention(norm(x)) # 子層1：各位置互相交換資訊
    x = x + feed_forward(norm(x))   # 子層2：每個位置各自獨立做非線性加工
    return x
```

- **Self-attention**：每個位置根據「與其他位置的相關程度」從它們那裡取資訊。類比：每個位置拿一個查詢（query）去查一張 hash map，但查詢是「軟性」的——不是只命中一個 key，而是依相似度加權混合所有 value。細節見 [[attention]]。
- **前饋網路（feed-forward network, FFN）**：對每個位置獨立套用同一個兩層小型神經網路。大致上，attention 負責「搬運資訊」，FFN 負責「加工、儲存知識」；多數 [[parameters]] 其實落在 FFN。
- **LayerNorm**：把向量數值拉回穩定範圍，避免深層網路數值爆炸。
- **位置編碼**：attention 本身不知道順序（打亂輸入，結果只是跟著打亂），所以要額外注入位置。原論文用正弦函數加在 [[embedding]] 上；現代 LLM 多用 RoPE（旋轉位置編碼，2021，arXiv:2104.09864）這類把位置寫進 attention 計算內部的做法。

### 三種常見形態

| 形態 | 做什麼 | 代表 |
|---|---|---|
| Encoder-only | 雙向看整段文字，用於理解／分類 | BERT |
| Decoder-only | 每個位置只能看「自己和左邊」（causal mask，因果遮罩），逐 token 生成 | GPT 系列、LLaMA、Claude 等主流 LLM |
| Encoder-Decoder | 先編碼輸入再解碼輸出 | 原論文的翻譯模型、T5 |

現今聊天型 LLM 幾乎都是 decoder-only：訓練目標就是「預測下一個 token」，生成時把剛產出的 token 接回輸入再預測下一個（自回歸，autoregressive）。為了不要每步重算，會把已算過的 key/value 快取起來，即 [[kv-cache]]（類似 memoization）。

### 規模長什麼樣

原論文的 base 模型是 6 層、向量維度 512、8 個 attention head，約數千萬級參數；GPT-3（2020-05）則是 96 層、維度 12288、175B 參數（論文自報 175 billion）。架構骨架一樣，差別主要是層數、維度、資料量，這正是 [[scaling-laws]] 研究的對象。

## 優點與代價

優點：
- 訓練時整段序列可平行計算，吃滿 GPU。
- 任意兩 token 一步連通，長距離依賴好學。
- 架構統一、簡單，易於放大，也容易擴展到圖像、音訊（見 [[multimodal]]）。

代價：
- Attention 的計算量與記憶體隨序列長度 n 成 O(n²)，長上下文昂貴（見 [[attention]]、[[context-window]]）。
- 推論時每生成一個 token 都要讀取全部權重與 KV cache，常被記憶體頻寬卡住（見 [[inference]]）。
- 不保證可解釋、也會 [[hallucination]]（一本正經地編造）。

## 與相似方法的比較

| | RNN/LSTM | Transformer |
|---|---|---|
| 序列處理 | 逐步，無法平行訓練 | 整段平行 |
| 遠距離資訊 | 經過多步，易衰減 | 一步直達 |
| 推論每步成本 | 固定（狀態大小不變） | 隨已生成長度增長（需讀 KV cache） |
| 長度成本 | O(n) | O(n²)（可用 FlashAttention 等降低實際開銷） |

近年有 Mamba 等狀態空間模型試圖找回 RNN 的 O(n) 成本。另一支研究方向是 [[mixture-of-experts]]：把 FFN 換成多個「專家」，每個 token 只啟動其中幾個，以較少計算換取更多參數。[[looped-transformer]] 則讓同一組層重複套用多次。

> ⚠️ 待確認：Mamba 等替代架構目前是否在最強閉源模型中使用，本頁未查證，僅作為研究方向提及。

## 實例

- 2017-06：原始 Transformer 論文（機器翻譯）。
- 2020-05：GPT-3，decoder-only，175B 參數，證明放大後可僅靠提示（[[prompting]]）完成多種任務。
- 2023-02：LLaMA（7B–65B），開放研究用權重的 decoder-only Transformer，帶動開源生態（見 [[open-weights]]）。
- 2024-01：Mixtral 把 FFN 換成 MoE，總參數 47B、每 token 啟用 13B（論文自報）。
- 2026-11：Z.ai 的 GLM-5.4 被報導為首個 looped transformer（權重未公開）→ [[glm]]、[[looped-transformer]]。
- 實作上，多數人透過 Hugging Face 的 [[transformers-library]] 載入這些模型。

## 相關頁面

學習路徑：[[token]] → [[embedding]] → [[attention]] → **transformer** → [[hidden-state]] → [[parameters]] → [[context-window]] → [[pretraining]]。
另見 [[kv-cache]]、[[mixture-of-experts]]、[[looped-transformer]]、[[llm-basics-learning-path]]。

## 來源

- Jay Alammar, The Illustrated Transformer (2018) — https://jalammar.github.io/illustrated-transformer/ （圖解版入門：Q/K/V 與 softmax 加權、8 個 head 並行再拼接、正弦位置編碼、每個子層外的殘差連線＋layer norm、decoder 的 masked self-attention 與 encoder-decoder attention；已對照）

- Vaswani et al., Attention Is All You Need (2017) — https://arxiv.org/abs/1706.03762
- He et al., Deep Residual Learning for Image Recognition (2015) — https://arxiv.org/abs/1512.03385
- Su et al., RoFormer: Rotary Position Embedding (2021) — https://arxiv.org/abs/2104.09864
- Brown et al., Language Models are Few-Shot Learners (2020) — https://arxiv.org/abs/2005.14165
- Jiang et al., Mixtral of Experts (2024) — https://arxiv.org/abs/2401.04088
