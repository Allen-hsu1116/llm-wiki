---
title: 人類回饋強化學習 (RLHF)
type: concept
tags: [training, alignment, post-training]
prerequisites: [fine-tuning, reinforcement-learning]
sources: [https://arxiv.org/abs/1706.03741, https://arxiv.org/abs/2203.02155, https://arxiv.org/abs/2305.18290]
updated: 2026-11-28
---

# 人類回饋強化學習 (RLHF)

> 先備知識：[[fine-tuning]]、[[reinforcement-learning]]

## 一句話說明
RLHF（Reinforcement Learning from Human Feedback）先讓人類對模型的多個回答排序，據此訓練一個「評分模型」，再用[[reinforcement-learning]]讓語言模型朝高分方向調整，使回答更有用、誠實、無害。

## 為什麼需要它（它解決什麼問題）
「好回答」很難寫成明確規則，也很難為每個問題寫出標準答案給 SFT 用；但人類很擅長「比較兩個回答哪個比較好」。RLHF 把這種比較式判斷變成訓練訊號。它也修正[[pretraining]]模型「只會續寫、不管有沒有幫助」的問題。

## 怎麼運作（可用程式類比；必要時附簡單虛擬碼或圖示說明）
典型三步（InstructGPT，2022-03）：
1. **SFT**：用人工示範做[[fine-tuning]]，得到起點模型。
2. **訓練獎勵模型（reward model）**：對同一個提示，模型產生多個回答，人類排序；獎勵模型（一個輸出單一分數的模型）學著預測人類偏好。類比：訓練一個自動化的 code reviewer 打分數。
3. **強化學習優化**：用 PPO 等演算法讓模型產生回答、被獎勵模型打分、更新參數；同時加一項 KL 懲罰，避免模型偏離 SFT 模型太遠（防止為了騙高分而輸出怪文字）。

```
for prompt in prompts:
    answer = policy.generate(prompt)
    r = reward_model(prompt, answer) - beta * KL(policy, sft_model)
    policy.update(r)         # PPO
```

**DPO 簡述**（Direct Preference Optimization，2023-05）：直接用「偏好對（較好、較差）」資料，以一個簡單分類式損失調整模型，不需另訓獎勵模型，也不跑 RL 迴圈，工程上簡單穩定得多，許多開源模型因此改用 DPO。

**已知風險**：獎勵模型只是人類偏好的近似，模型可能「鑽漏洞」（reward hacking），例如學會寫得很長、很諂媚。

## 優點與代價
- 優點：能對齊難以明文規範的偏好；少量比較資料就有明顯效果。InstructGPT 中 1.3B 模型的輸出被人類評為優於 175B 的 GPT-3（論文自報）。
- 代價：人工標註貴且有主觀偏差；RL 訓練不穩；reward hacking；對齊的是「標註者的偏好」，不等於真實或安全。

## 與相似方法的比較
- SFT：模仿示範；RLHF：優化偏好分數，可超越示範品質。
- DPO：RLHF 的簡化替代。
- RLAIF / Constitutional AI：用 AI 而非人類給回饋（概念相近，本 wiki 尚無獨立頁面）。
- [[reinforcement-learning]]中的 RLVR：獎勵來自可自動驗證的結果，而非人類偏好，見該頁。

## 實例
- 2017-06 Christiano 等人提出從人類偏好學習（早期用於遊戲／機器人）。arXiv 1706.03741。
- 2022-03 InstructGPT：RLHF 首次大規模用於語言模型，是 ChatGPT 的技術前身。arXiv 2203.02155。
- 2023-05 DPO 論文。arXiv 2305.18290。
- 現代助手如 [[claude-models]]、[[gpt]] 都經過某種形式的偏好對齊後訓練（細節多未公開）。

- 2026-12：一份 HN 熱門指南（577 分）認為 RLHF 的「浮誇陷阱」（快速評分者偏好看起來費工的輸出）加上訓練資料的分布收斂，是 LLM 生成介面常出現紫色漸層、虛假狀態徽章等「UI slop」的成因之一（作者個人論述，非實驗證據；https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb）。

## 相關頁面
[[reinforcement-learning]]、[[fine-tuning]]、[[pretraining]]、[[distillation]]、[[safety-evaluations]]、[[hallucination]]、[[reasoning-models]]

## 來源
- https://arxiv.org/abs/1706.03741 （Deep RL from Human Preferences）
- https://arxiv.org/abs/2203.02155 （InstructGPT）
- https://arxiv.org/abs/2305.18290 （DPO）
