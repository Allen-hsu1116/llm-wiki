---
title: Jev（TypeSafe AI）
type: entity
tags: [decision-model, system-one, typesafe-ai, api]
prerequisites: [decision-model]
sources: [https://simonwillison.net/2026/Sep/21/jev/, https://www.techtarget.com/it-infrastructure/news/366650696/Jev-decision-model-touted-as-quicker-cheaper-LLM-alternative, https://huggingface.co/vllm-sr/d3-ultra]
updated: 2026-11-30
---

# Jev（TypeSafe AI）

## 是什麼
Jev 是 TypeSafe AI 推出的商用 [[decision-model]]（決策模型），透過 API 提供。它不生成文字，對你的問題直接回傳數字：yes/no 機率、各選項的機率分布或評分。TypeSafe AI 稱它為「System One model」。它出現後，「決策模型」成為一個新的模型類別，後續的開源實作與研究大多以「Jev-style」稱呼。

TypeSafe AI 於 2026-09-15 結束隱身期，同日發布 Jev。創辦人 Diogo Almeida 據 TechTarget 報導是前 OpenAI 研究員。

## 核心特色
- **三種問題類型**：noul（yes/no，名稱取自 Bernoulli）、choice（多選一的機率分布）、score（沿有序等級的分數）。
- **輸入**：一個 `state`（字串、字串陣列或 key-value），加上一或多個問題；各問題平行評估。
- **定價**（廠商自報）：輸入每百萬 [[token]] $0.042，輸出免費。對照同期的 [[claude-models]] Fable 5.1 為 $10／$50。
- **工具**：Simon Willison 的 `llm-typesafe` 外掛，例：`llm -m jev '<訊息>' -s '<是非題>'`。
- **已知弱點**（官方文件自述）：數字、日期與對抗性內容。

### 業界評價
- 分析師認為它解決了 [[llm-agent]] 工作流程中路由與決策的兩個痛點：成本，以及輸出格式不固定（Omdia 的 Torsten Volk）。
- 批評：沒有推理過程，看不到理由；格式固定但內容仍非確定性，重跑可能得到不同機率；Arize 的 Laurie Voss 認為它「護城河不深」，預期前沿實驗室很快會推出同類產品。
- 建議架構：決策和路由交給 Jev，文字生成才交給 LLM。

## 時間軸
- 2026-12-10 — Latent Space 守門員比較：Jev 1.14 最快（中位 199 ms）最便宜（約 $23／百萬決策），但在困難層預設閾值下漏掉 43.1% 的劫持呼叫、相同輸入重跑一致率僅 33.6%；作者建議在標註資料上調閾值並把邊界分數升級（見 [[decision-model]]）。
- 2026-11-27 — 相關研究 LightDecision-1 沿用 Jev 生態的 OpenJevData-140K 訓練資料，推出多模態決策模型（見 [[decision-model]]）。
- 2026-10 — 開源與研究跟進：論文〈LLM-as-Jev〉主張現成 LLM 就能做 Jev 式決策；Nokia 開源 AnyJev；[[vllm-semantic-router]] 的 d3-ultra 在自家評測 SR-Text 上以 87.2 對 Jev 1.14 的 73.1 勝出（d3 團隊自報，測試集未公開）。
- 2026-09-22 — Vercel AI Gateway 免費提供 Jev 至 9/25；Vercel 自報 24 小時內 13% 的付費 Gateway 用戶用過。
- 2026-09-21 — Simon Willison 撰文介紹，採用「decision models」一詞；社群出現 Kev（以 Qwen 3.5 0.8B／4B／9B 重現的開源權重版）等專案。
- 2026-09-15 — TypeSafe AI 發布 Jev，同日結束隱身期。

> ⚠️ 待確認：TypeSafe AI 官方發布文（typesafe.ai/blog）尚未直接閱讀，定價與命名資訊取自 Simon Willison 與 TechTarget 的轉述。版本號（如 jev-1.14.0）取自 d3-ultra 模型卡的對照評測。

## 相關頁面
- [[decision-model]]（概念）
- [[vllm-semantic-router]]（開源的同類模型 d3 系列）
- [[llm-monitoring]]、[[llm-as-judge]]

## 來源
- raw/processed/2026-12/2026-12-10-decision-models-security.md
- https://simonwillison.net/2026/Sep/21/jev/
- https://www.techtarget.com/it-infrastructure/news/366650696/Jev-decision-model-touted-as-quicker-cheaper-LLM-alternative
- https://huggingface.co/vllm-sr/d3-ultra
- https://arxiv.org/abs/2611.37375
