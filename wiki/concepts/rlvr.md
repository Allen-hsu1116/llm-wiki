---
title: RLVR（可驗證獎勵的強化學習）
type: concept
tags: [reinforcement-learning, rlvr, reasoning, post-training]
prerequisites: [reinforcement-learning, fine-tuning]
sources: [https://arxiv.org/abs/2411.15124]
updated: 2026-11-28
---

# RLVR（Reinforcement Learning with Verifiable Rewards）

> 先備知識：[[reinforcement-learning]]、[[fine-tuning]]

## 一句話說明
用「可以由程式自動判定對錯」的任務（如數學題答案、單元測試是否通過）當獎勵來做 [[reinforcement-learning]]，不需要人類或獎勵模型逐題打分。

## 為什麼需要它（它解決什麼問題）
[[rlhf]] 依賴人類偏好訓練出的獎勵模型，貴且會被模型鑽漏洞（reward hacking）。若任務本身有客觀檢查器，就能用便宜、不會被說服的訊號訓練，並大規模擴充。

## 怎麼運作
1. 準備有標準答案或可自動驗證的題目（數學、程式、格式限制…）。
2. 模型產生解答；程式檢查器給 0／1（或分數）獎勵。
3. 以 RL 更新模型，使其更常產生被驗證通過的解答。
術語出處：Tülu 3 論文（Ai2，arXiv:2411.15124）把 RLVR 與 SFT（監督式微調）、DPO（直接偏好最佳化，一種以偏好資料訓練的方法）並列為其後訓練（post-training）的三種演算法，用於把 Llama 3.1 基底模型訓練成全開放的模型家族（含權重、資料、程式與配方）。（本輪僅核對摘要，RLVR 的詳細演算法細節未逐段讀。）

## 優點與代價
- 優點：獎勵客觀、可大量自動產生、對推理與 coding 類任務有效，是訓練 [[reasoning-models]] 的常用路線。
- 代價：只適用於能自動驗證的領域；開放式寫作、品味、安全判斷等難以套用，仍需偏好式方法；檢查器本身的漏洞會被模型利用。

## 與相似方法的比較
- vs [[rlhf]]：獎勵來源是檢查器 vs 人類偏好。
- vs [[formal-verification]]：Lean 等證明檢查器是最嚴格的一種「可驗證獎勵」來源。

## 實例
- 2024-11：Tülu 3 提出並使用 RLVR。
- 2026-11：Fable 5.2 的程式與電腦操作任務表現，屬可自動驗證類任務，見 [[reinforcement-learning]]、[[claude-models]]。
- 2026-12：TMin（arXiv 2612.04874）以 64 個自適應任務池、約 $335 訓練 4B 終端機 agent，並顯示僅用驗證器獎勵時 reward hacking（讀參考解答、改測試）從 18.5% 升到 38.6%；LLM 裁判與 rubric 可減半，環境加固只延後（見 [[llm-agent]]）。

## 相關頁面
[[reinforcement-learning]]、[[rlhf]]、[[reasoning-models]]、[[chain-of-thought]]、[[formal-verification]]

## 來源
- https://arxiv.org/abs/2612.04874
- https://arxiv.org/abs/2411.15124
