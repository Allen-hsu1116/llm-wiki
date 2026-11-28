---
title: 強化學習 (Reinforcement Learning)
type: concept
tags: [training, rl, reasoning]
prerequisites: [fine-tuning]
sources: [https://arxiv.org/abs/2411.15124, https://arxiv.org/abs/2501.12948, https://arxiv.org/abs/2402.03300]
updated: 2026-11-28
---

# 強化學習 (Reinforcement Learning)

> 先備知識：[[fine-tuning]]

## 一句話說明
強化學習（RL）讓模型自己嘗試、根據「結果好不好」的獎勵分數調整行為；用在 LLM 時，若獎勵來自可自動檢驗的結果（答案對不對、測試過不過），就稱為 RLVR（Reinforcement Learning with Verifiable Rewards）。

## 為什麼需要它（它解決什麼問題）
SFT（見 [[fine-tuning]]）只能模仿既有範例，上限是範例的品質；而且很多任務（數學、寫程式、長鏈推理）我們很難寫出「完美的思考過程」，但容易檢查「最終答案對不對」。RL 讓模型靠試錯自己找出有效的解題策略。

## 怎麼運作（可用程式類比；必要時附簡單虛擬碼或圖示說明）
RL 的基本元素：策略（policy，這裡就是語言模型）、動作（產生 token）、獎勵（reward）。類比：像 CI 流程——模型提交一份解答，測試套件給出 pass/fail，模型據此調整，往更容易 pass 的方向走。

```
for problem in problems:
    answers = [model.generate(problem) for _ in range(G)]   # 取樣多個解答
    rewards = [verifier(problem, a) for a in answers]       # 例如答案正確=1
    # 與同組平均比較：高於平均的強化，低於的抑制（GRPO 的核心想法）
    model.update(answers, advantage = rewards - mean(rewards))
```

**RLVR**：獎勵由程式驗證——數學答案比對、單元測試、格式檢查。不需要訓練會被鑽漏洞的獎勵模型。Tulu 3（2024-11）以此名稱稱呼其方法。

**GRPO**（Group Relative Policy Optimization）：DeepSeekMath（2024-02）提出，對同一題取樣一組答案，用組內相對分數當優勢，省去額外的價值模型，節省記憶體。

**與 [[rlhf]] 的關係**：兩者都是用 RL 微調語言模型，差別在獎勵來源。RLHF 的獎勵來自「人類偏好訓練出的獎勵模型」（主觀、可被鑽漏洞，適合開放式對話）；RLVR 的獎勵來自「客觀驗證器」（精確、難作弊，但只適用有標準答案的領域）。實務上常兩者並用。

**湧現的推理行為**：DeepSeek-R1（2025-01）報告，只用規則式獎勵做大規模 RL，模型就自行發展出更長的思考鏈、自我檢查與回頭修正（自報）。這是 [[reasoning-models]] 的重要技術來源。

## 優點與代價
- 優點：可超越示範資料上限；獎勵客觀時訓練訊號乾淨；能提升多步推理與 [[llm-agent]] 的任務完成率。
- 代價：只適用能自動驗證的任務；取樣成本高（每題要生成很多條）；獎勵設計不良會被鑽漏洞；訓練不穩；稀疏獎勵（只有最終對錯）導致訊號弱。

## 與相似方法的比較
- SFT：模仿；RL：試錯。
- [[rlhf]]：人類偏好獎勵；RLVR：可驗證獎勵。
- [[distillation]]：讓小模型學大模型的推理軌跡，成本常比直接對小模型做 RL 低（DeepSeek-R1 論文也有此觀察）。

## 實例
- 2024-02 DeepSeekMath 提出 GRPO。arXiv 2402.03300。
- 2024-11 Tulu 3：SFT → DPO → RLVR，開放完整配方。arXiv 2411.15124。
- 2025-01 DeepSeek-R1：純 RL 激發推理能力。arXiv 2501.12948。
- 2026-11 Anthropic 稱 Fable 5.2 在 FrontierCode 2.0 與 OSWorld 2.1 等任務有強表現（廠商自報），這類可驗證的程式與電腦操作任務正是 RL 常用的訓練場 → [[claude-models]]。（RL 是否為其訓練方式為推測，非來源所述。）

## 相關頁面
- [[rlvr]]（可驗證獎勵）、[[formal-verification]]
[[rlhf]]、[[fine-tuning]]、[[distillation]]、[[reasoning-models]]、[[llm-agent]]、[[benchmark]]、[[llm-capability-inflection-points]]

## 來源
- https://arxiv.org/abs/2411.15124 （Tulu 3，RLVR）
- https://arxiv.org/abs/2501.12948 （DeepSeek-R1）
- https://arxiv.org/abs/2402.03300 （DeepSeekMath，GRPO）
