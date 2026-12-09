---
title: 蒸餾 (Distillation)
type: concept
tags: [training, compression, efficiency]
prerequisites: [fine-tuning, parameters]
sources: [https://arxiv.org/abs/1503.02531, https://arxiv.org/abs/1910.01108, https://arxiv.org/abs/2501.12948]
updated: 2026-11-28
---

# 蒸餾 (Distillation)

> 先備知識：[[fine-tuning]]、[[parameters]]

## 一句話說明
蒸餾是讓小而便宜的「學生模型」（student）去模仿大而強的「老師模型」（teacher）的輸出，用較少的[[parameters]]換取接近的能力。

## 為什麼需要它（它解決什麼問題）
大模型準確但慢、貴、難部署（見 [[inference]]）。我們想要手機或單張 GPU 就能跑、回應快的模型。直接從零訓練小模型通常不如「向大模型學」：老師的輸出比人工標籤包含更多資訊。

## 怎麼運作（可用程式類比；必要時附簡單虛擬碼或圖示說明）
**經典做法（Hinton 等，2015-03）**：老師輸出的不只是「答案是 A」，而是整個機率分佈（例如 A 80%、B 15%、C 5%），這些「軟標籤」透露類別之間的相似關係（暗知識）。學生的損失就是讓自己的分佈貼近老師的分佈。類比：不只拿到測試的 pass/fail，還拿到老師對每個選項的信心度。

```
for x in data:
    p_teacher = softmax(teacher(x) / T)     # T 為溫度，讓分佈更平滑
    p_student = softmax(student(x) / T)
    loss = KL(p_teacher, p_student)
```

**LLM 時代的常見做法：資料蒸餾**。讓強模型生成大量回答（含推理過程），用這些輸出對小模型做 SFT（見 [[fine-tuning]]）。這在只能取得老師的文字輸出（無法拿到機率）時也可行，因此可透過 API 進行。

**與 [[adversarial-distillation]] 的關係**：本頁談的是蒸餾作為一般技術（許多是合法且常見的，如廠商自家把大模型蒸餾成小型版本）。[[adversarial-distillation]]講的是「未經授權」大量取得他人前沿模型輸出來訓練自己的模型，可能連帶繞過原模型的安全防護，是蒸餾被濫用時的安全議題。

## 優點與代價
- 優點：模型小、推論快、成本低；可把推理能力「移植」給小模型。
- 代價：學生通常難以超越老師，在最難的任務上差距明顯；會繼承老師的錯誤與偏見；用他人模型輸出訓練可能違反服務條款，也引發智慧財產與安全爭議。

## 與相似方法的比較
- [[quantization]]：不改架構，降低數字精度來縮小模型；蒸餾是訓練一個新的小模型，兩者可疊加。
- 剪枝（pruning）：移除不重要的參數。
- 一般 [[fine-tuning]]：資料來自人類或任意來源；蒸餾資料來自老師模型。
- [[reinforcement-learning]]：自己試錯；蒸餾：學別人現成的成果。

## 實例
- 2015-03 Hinton 等提出知識蒸餾。arXiv 1503.02531。
- 2019-10 DistilBERT：比 BERT 小 40%、快 60%，保留約 97% 語言理解能力（論文自報）。arXiv 1910.01108。
- 2025-01 DeepSeek-R1：以 R1 產生的推理資料蒸餾出基於 Qwen 與 Llama 的小型推理模型並開放權重。arXiv 2501.12948。
- 2026-11-20 OpenAI 討論對抗式蒸餾的防禦（廠商單方說法）→ [[adversarial-distillation]]、[[gpt]]。
- 小型混合專家模型等小模型的訓練也常借助大模型產出的資料（[[mixture-of-experts]]）。
- 2026-12 ECOS（arXiv 2612.09310）：on-policy self-distillation（學生對自己取樣的輸出學習，老師為看得到正確答案的自己）加 reward extrapolation 會出現「探索崩潰」（輸出變短、熵近 0）；ECOS 在更新前限制熵減幅度，Qwen3 1.7B/4B/8B 平均準確率 62.5／69.1／70.3，勝過 ExOPSD 2.3／1.6／3.2 點（自報；多數增益在 2 點內）→ [[rlvr]]。

## 相關頁面
[[adversarial-distillation]]、[[fine-tuning]]、[[quantization]]、[[inference]]、[[reinforcement-learning]]、[[open-weights]]、[[safety-evaluations]]

## 來源
- https://arxiv.org/abs/1503.02531 （Distilling the Knowledge in a Neural Network）
- https://arxiv.org/abs/1910.01108 （DistilBERT）
- https://arxiv.org/abs/2501.12948 （DeepSeek-R1）
