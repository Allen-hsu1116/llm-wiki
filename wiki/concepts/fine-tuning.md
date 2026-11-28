---
title: 微調 (Fine-tuning)
type: concept
tags: [training, post-training, sft]
prerequisites: [pretraining, parameters]
sources: [https://arxiv.org/abs/2109.01652, https://arxiv.org/abs/2203.02155, https://arxiv.org/abs/2106.09685]
updated: 2026-11-28
---

# 微調 (Fine-tuning)

> 先備知識：[[pretraining]]、[[parameters]]

## 一句話說明
微調是拿已預訓練好的模型，用較小的專門資料集接著再訓練一次，讓它變成特定任務、格式或風格的專家；最常見的形式是 SFT（監督式微調）與指令微調。

## 為什麼需要它（它解決什麼問題）
[[pretraining]]出來的基礎模型只會「續寫」：你問「法國首都是哪？」它可能接著寫出更多考題而不是回答。微調把「續寫機」變成「會照指令辦事的助手」，也可以讓通用模型學會公司內部格式、特定領域術語。

## 怎麼運作（可用程式類比；必要時附簡單虛擬碼或圖示說明）
**SFT（Supervised Fine-Tuning）**：準備成對的（輸入, 理想輸出）範例，用與預訓練相同的「猜下一個 token」損失訓練，但只對「回答」部分算損失。類比：預訓練像學完整個程式語言規範，SFT 像拿一批 code review 範例教你照團隊風格寫。

**指令微調（instruction tuning）**：SFT 的一種，資料是涵蓋大量任務的「指令＋回答」。FLAN（2021-09）把許多 NLP 任務改寫成指令形式，發現模型對沒看過的任務也更能照指令做；InstructGPT（2022-03）以人工撰寫示範做 SFT，再接 [[rlhf]]。

```
for (prompt, answer) in sft_data:
    tokens = tokenize(prompt + answer)
    loss = cross_entropy(model(tokens), tokens, mask=only_answer_part)
    loss.backward(); optimizer.step()
```

**全量微調 vs. 參數高效微調**：全量微調更新所有[[parameters]]，需要和預訓練同量級的記憶體（要存參數、梯度、優化器狀態）。PEFT（Parameter-Efficient Fine-Tuning）只訓練極小部分新增參數，代表是 [[lora]]。

**資料品質重於數量**：幾千到幾萬筆乾淨範例往往就夠改變行為（行為格式為主，而非灌入大量新知識；新知識更適合用 [[rag]]）。

## 優點與代價
- 優點：便宜（相比預訓練）、效果直接、可把行為固化進模型（省提示長度）。
- 代價：可能「災難性遺忘」（學了新東西忘了舊能力）；資料壞了模型也壞；每次有新資料都要重訓；用微調灌入事實知識效果不穩，也可能增加[[hallucination]]；模型權重需可存取（閉源模型只提供受限的微調 API）。

## 與相似方法的比較
| 方法 | 改權重？ | 適用 |
|---|---|---|
| [[prompting]] | 否 | 快速試驗，資料少 |
| [[rag]] | 否 | 需要最新或私有知識 |
| SFT / 全量微調 | 是（全部） | 改變行為與風格 |
| [[lora]] | 是（外掛小矩陣） | 低成本客製化 |
| [[rlhf]] / [[reinforcement-learning]] | 是 | 偏好對齊、推理能力 |

## 實例
- 2021-09 FLAN：指令微調提升零樣本表現。arXiv 2109.01652。
- 2022-03 InstructGPT：1.3B 參數的 SFT＋RLHF 模型，在人類評分中優於 175B 的 GPT-3（論文自報）。arXiv 2203.02155。
- 2024-11 Tulu 3 公開完整後訓練配方：SFT → DPO → RLVR。arXiv 2411.15124。
- [[distillation]]中的「學生」常以老師輸出做 SFT。

## 相關頁面
[[pretraining]]、[[lora]]、[[rlhf]]、[[reinforcement-learning]]、[[distillation]]、[[prompting]]、[[rag]]、[[open-weights]]、[[llm-basics-learning-path]]

## 來源
- https://arxiv.org/abs/2109.01652 （FLAN：Finetuned Language Models Are Zero-Shot Learners）
- https://arxiv.org/abs/2203.02155 （InstructGPT）
- https://arxiv.org/abs/2411.15124 （Tulu 3）
