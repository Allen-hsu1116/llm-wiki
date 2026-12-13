---
title: Token 與分詞 (Token / Tokenization / BPE)
type: concept
tags: [foundation, tokenization, bpe]
prerequisites: []
sources: [https://arxiv.org/abs/1508.07909, https://arxiv.org/abs/2005.14165, https://arxiv.org/abs/2302.13971]
updated: 2026-12-13
---

# Token 與分詞

> 先備知識：無（這是入門第一頁）

## 一句話說明

Token 是 LLM 處理文字的最小單位：一段文字先被「分詞器」（tokenizer）切成一串片段，每個片段對應一個整數編號；模型看到的、吐出的、計費的，全都是這些編號。

## 為什麼需要它（它解決什麼問題）

神經網路只能做數字運算，所以文字必須先變成數字。有三種粗暴做法，各有問題：

- **以「字元」為單位**：詞彙表很小（幾百到幾千），但序列變得極長（一篇文章數萬個字元），而 [[attention]] 的成本隨長度平方成長，太貴。
- **以「單字」為單位**：序列短，但詞彙表爆炸（英文有數十萬詞形變化），而且遇到沒見過的字（人名、新詞、拼錯）就只能標成 `<UNK>`（未知），資訊全丟。
- **折衷：子詞（subword）**：常見的詞整個保留（`the`、` function`），罕見的詞拆成幾塊（`tokenization` → `token` + `ization`）。詞彙表大小適中（常見 3 萬到 20 多萬），序列也不太長，而且任何字串都能被表示（最差退化成單一位元組或字元）。

現代 LLM 全部採用子詞。

## 怎麼運作

### 1. 訓練分詞器：BPE（Byte-Pair Encoding）

BPE 原本是資料壓縮演算法，Sennrich 等人在 2015 年（arXiv:1508.07909）把它用到機器翻譯，解決罕見字問題。概念像「反覆把最常一起出現的相鄰符號合併成一個新符號」：

```python
vocab = 所有單一字元（或位元組）
corpus = 用單字元切開的訓練文字
while len(vocab) < 目標大小:
    pair = 找出語料中最常相鄰出現的兩個符號
    vocab.add(pair 合併後的新符號)
    把語料中所有該 pair 替換為新符號
    merges.append(pair)        # 記下合併順序
```

最後得到：一張詞彙表（token ↔ 整數 id）＋一份有序的合併規則。例如 `l o w e r` 可能依序合併成 `lo`、`low`、`lower`。

### 2. 使用時：編碼與解碼

編碼（encode）就是依照合併規則把字串切成 token，再查表得到 id；解碼（decode）則反過來。它是**確定性的純函式**，類似編譯器的詞法分析（lexer）。

```
"I love tokenization!" -> ["I", " love", " token", "ization", "!"]
                        -> [40, 3021, 11241, 2065, 0]   （id 僅為示意）
```

注意：空白通常會黏在後面那個詞上（` love` 與 `love` 是不同 token）；大小寫、前後空白不同，切法就不同。

目前主流的是「byte-level BPE」：先把文字轉成 UTF-8 位元組，在位元組上做 BPE，所以任何語言、emoji、亂碼都不會出現未知 token。GPT-2 以來的 OpenAI 系列、LLaMA 系列等分別使用 BPE 或其變體（如 SentencePiece）。

> ⚠️ 待確認：各家最新模型（Claude、Gemini 等）具體使用的分詞器細節多未公開，本頁不下定論。

### 3. 之後呢？

Token id 只是編號，沒有語意。下一步是查表換成向量，這就是 [[embedding]]；之後才進入 [[transformer]] 的各層。輸出時，模型對整個詞彙表給出「下一個 token 是誰」的機率分佈，抽樣出一個 id，解碼成文字，接回輸入再來一輪。

## 優點與代價

優點：
- 詞彙表大小可控，沒有未知詞問題。
- 常見詞一個 token，序列短，省算力。

代價（工程上常踩到）：
- **token ≠ 字、≠ 單字**。英文約 1 個 token ≈ 4 個字元或 0.75 個單字（常見經驗法則，因分詞器而異）；中文、日文、程式碼、罕見語言通常更「費 token」，同樣的意思要花更多 token，也就更貴、更快塞滿 [[context-window]]。
- **模型看不到字母**：它看到的是 token id，所以「strawberry 有幾個 r」「反轉字串」這類任務容易出錯——就像你只拿到 hash 後的值卻被問原字串長什麼樣。數字也被切成不規則片段，影響算術。
- 分詞器與模型綁定：換了分詞器，模型就得重新訓練；不同模型的 token 數不能直接比較。
- 少見字串可能是「訓練中很少看過」的 token，行為較不穩定。

## 與相似方法的比較

| 方法 | 單位 | 問題 |
|---|---|---|
| 字元／位元組級 | 單一字元 | 序列太長 |
| 單字級 | 整個詞 | 詞彙爆炸、未知詞 |
| 子詞（BPE、WordPiece、Unigram/SentencePiece） | 常見片段 | 切法不直覺 |

BPE、WordPiece、Unigram 的差別在於「怎麼挑要合併或保留的片段」，都是子詞法的變種。

## 實例

- 2015-08：Sennrich 等把 BPE 引入神經機器翻譯，在 WMT 15 英德、英俄任務比字典後備基線分別高 1.1 與 1.3 BLEU（論文自報）。
- 2020-05：GPT-3 以 byte-level BPE 處理文字，上下文長度 2048 個 token（見 [[context-window]]）。
- 2023-02：LLaMA 使用 BPE 型分詞器（SentencePiece 實作），7B 到 65B 模型（見 [[parameters]]）。
- 2026-11：Anthropic 的 Claude Fable 5.2 定價為每百萬輸入／輸出 token $8／$40（廠商自報），可見 token 就是 API 的計費單位 → [[claude-models]]。
- 因為費用與速度都以 token 計，[[inference]] 的吞吐量常以「每秒 token 數」衡量；fast mode 最高 2.5 倍速亦是此意義。

- 2026-11（SID Research 估算，多為推估）：2026 年全球 LLM 處理約 200–230Q（Q = 10^15）token，其中輸出約 15Q，約每 15 天產出一個「公開網頁」份量的文字；人類累積數位文字約 8.7Q。這是以 token 作為通用計量單位的例子。

## 相關頁面

下一步：[[embedding]]。 另見 [[transformer]]、[[context-window]]、[[parameters]]、[[llm-basics-learning-path]]、[[multimodal]]（圖像也會被切成類似 token 的「補丁」）。

## 來源
- raw/processed/2026-12/2026-12-13-llm-output-vs-human-text.md

- Sennrich, Haddow, Birch, Neural Machine Translation of Rare Words with Subword Units (2015) — https://arxiv.org/abs/1508.07909
- Brown et al., Language Models are Few-Shot Learners (2020) — https://arxiv.org/abs/2005.14165
- Touvron et al., LLaMA (2023) — https://arxiv.org/abs/2302.13971
