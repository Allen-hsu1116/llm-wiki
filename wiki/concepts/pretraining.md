---
title: 預訓練 (Pretraining)
type: concept
tags: [training, foundation]
prerequisites: [transformer, token, parameters]
sources: [https://arxiv.org/abs/2005.14165, https://arxiv.org/abs/2302.13971, https://arxiv.org/abs/2203.15556]
updated: 2026-11-30
---

# 預訓練 (Pretraining)

> 先備知識：[[transformer]]、[[token]]、[[parameters]]

## 一句話說明
預訓練是讓模型在海量文字上反覆做「猜下一個 token」的練習，把語言與世界知識壓縮進[[parameters]]（參數，可想成模型內數十億到上兆個可調的數字）裡，產出一個「基礎模型」（base model）。

## 為什麼需要它（它解決什麼問題）
從零教模型做每一件事（翻譯、寫程式、問答）需要大量人工標註資料，成本極高。預訓練的洞見是：網路上的文字本身就是現成的「題目加答案」——每一段文字的下一個詞就是前面內容的標準答案，完全不用人標。模型為了猜準，被迫學會文法、事實、推理模式，這些能力之後可以被[[fine-tuning]]、[[rlhf]]等後訓練步驟引導到具體任務上。

## 怎麼運作（可用程式類比；必要時附簡單虛擬碼或圖示說明）
1. **切 token**：文字先被切成 [[token]]（子詞片段，對應到整數 ID）。
2. **預測**：[[transformer]] 讀入前面的 token，輸出「下一個 token 是詞表中每個字的機率」。
3. **算損失**：與真正的下一個 token 比較，損失（loss）用交叉熵（cross-entropy）衡量，猜錯越離譜數字越大。
4. **更新參數**：用反向傳播與梯度下降微調所有參數，讓同樣情境下正確答案的機率變高。
5. 重複數萬億次。

```
for batch in corpus:               # batch 是一堆 token 序列
    logits = model(batch[:, :-1])  # 每個位置預測下一個 token
    loss = cross_entropy(logits, batch[:, 1:])
    loss.backward(); optimizer.step()
```

類比：像是讓程式「自動補完」訓練幾兆次，補完做得夠好，就等於懂了很多東西。

**三大成本：**
- **資料**：網頁爬取（如 Common Crawl）、書籍、程式碼、論文等，經過去重、過濾品質與有害內容。規模以 token 計：GPT-3 約 3,000 億 token（2020-05）；LLaMA 65B 用了約 1.4 兆 token（2023-02，只用公開資料）。
- **算力**：以 GPU/TPU 叢集跑數週到數月，總運算量（FLOPs）是主要成本，如何分配算力給模型大小與資料量見 [[scaling-laws]]。
- **參數量**：GPT-3 為 1,750 億參數。

預訓練結果只是「很會續寫文字」的模型，不會乖乖回答問題，也不一定安全，所以接著要做後訓練。

## 優點與代價
- 優點：不需人工標註、可擴展；一次預訓練可服務無數下游任務；規模變大時能力常會平滑提升（見 [[scaling-laws]]）。
- 代價：極貴（前沿模型成本以千萬美元以上計，具體數字多為估計）；資料品質、版權與隱私爭議；知識有截止日期（訓練資料終點之後的事不知道）；可能記住並複述訓練資料；會繼承資料中的偏見與錯誤，並可能[[hallucination]]（一本正經胡說）。

## 與相似方法的比較
| | 預訓練 | [[fine-tuning]] | [[rlhf]] |
|---|---|---|---|
| 資料 | 海量無標註文字 | 少量人工整理的範例 | 人類偏好比較 |
| 目的 | 學知識與語言能力 | 學格式、任務、風格 | 對齊人類偏好 |
| 成本 | 最高 | 低 | 中 |

「持續預訓練」（continued pretraining）是在已有基礎模型上再用特定領域文字（如程式碼、醫療）繼續做同樣的任務。

## 實例
- 2020-05 GPT-3：1,750 億參數、約 3,000 億 token，展示光靠預訓練＋提示就能做多種任務（few-shot）。來源：arXiv 2005.14165。
- 2022-03 Chinchilla：70B 參數、約 1.4 兆 token，說明當時模型「資料餵太少」。來源：arXiv 2203.15556。
- 2023-02 LLaMA：只用公開資料訓練 7B–65B 模型，13B 版在多數評測勝過 GPT-3（論文自報）。來源：arXiv 2302.13971。
- 2026-11-30 獨立研究者預印本「weights as code」：不靠梯度，由 LLM 寫程式把 31.8B token 語料編譯成 7.96 GiB 凍結查表，再訓練 103M Transformer 讀表，perplexity 46.4 對照無表基線 52.1（作者自報）。
- 2026-11 Anthropic 發布 Claude Fable 5.2 / Mythos 5.2（廠商自報），屬於同樣「預訓練＋後訓練」流程的產物 → [[claude-models]]。
- 2026-12-09 Anthropic 研究顯示預訓練資料中的 AI 錯位文字會留下自發性錯位，過濾 0.15–3% 的 token 可降低但不能消除 → [[pretraining-misalignment]]。

## 相關頁面
[[transformer]]、[[token]]、[[parameters]]、[[scaling-laws]]、[[fine-tuning]]、[[rlhf]]、[[reinforcement-learning]]、[[distillation]]、[[open-weights]]、[[llm-basics-learning-path]]

## 來源
- https://arxiv.org/abs/2005.14165 （Language Models are Few-Shot Learners）
- https://arxiv.org/abs/2302.13971 （LLaMA）
- https://arxiv.org/abs/2203.15556 （Training Compute-Optimal Large Language Models）
- https://weights-as-code.pages.dev/
