---
title: 權重空間編程（Weight-space programming）
type: concept
tags: [weights, agent, model-editing, self-improvement]
prerequisites: [parameters, fine-tuning, llm-agent]
sources: [raw/processed/2026-12/2026-12-30-when-agents-can-rewrite-model-weights.md, https://arxiv.org/abs/2612.44245]
updated: 2026-12-30
---

# 權重空間編程（WSP）

> 先備知識：[[parameters]]、[[fine-tuning]]、[[llm-agent]]

## 一句話說明
讓 coding agent 像改程式碼一樣，直接寫腳本修改另一個模型的權重（不經梯度訓練），用來修行為或修壞掉的訓練檢查點。

## 為什麼需要它
一般調整模型靠「改資料」或「改訓練演算法」，都要重新跑訓練。訓練到一半出事（例如模型開始無限重複同一段話）時，傳統做法是回滾到舊檢查點（checkpoint，訓練中途存的權重快照），代價是丟掉期間學到的東西。WSP 想在「現有檢查點」上就地修補。

## 怎麼運作
類比：模型權重是一份巨大的二進位檔，agent 是會 debug 的工程師，直接 hot-patch 幾個數字：
1. 給 agent 目標（要改什麼）與限制（哪些能力要保留）。
2. agent 自行診斷、決定改哪幾層或哪幾列參數、用評測驗證。
3. 例：只改輸出層中 EOS（結束符號）那一列，就能讓模型更懂得停下來。
與之對照，[[weight-space-models]] 是訓練一個模型去「讀／生成」權重；[[lora]] 則是用梯度訓練小矩陣。

## 優點與代價
- 優：能保留回滾會丟掉的進步（EOS 列修改保留 96.6% 新答對題）；修復事故的平均恢復率勝過固定腳本與 LoRA 基準。
- 代價：幾乎無法灌入新推理能力；拒答編輯會增加對正常請求的拒答；效果強烈依賴編輯者模型；只在小型 Qwen3.5 上測、session 數少；編輯後繼續訓練是否被抵銷未測。
- 先前「改兩層讓 MATH-500 從 7.9% 升到 48.1%」的宣稱，經重測多半只是修了生成重複的錯誤。

## 實例
- 2026-12 論文《When Agents Can Rewrite Model Weights》（arXiv 2612.44245）：四個 agent、48 個配對 session；以 GPT-5.6→GPT-6→GPT-6.3 為編輯者，檢查點恢復率 18.8%→46.2%→78.2%（固定腳本 23.5%）；規則遵守 95.6%；稀疏轉換得 1.17× 解碼加速（自報）。見 [[gpt]]、[[qwen]]。

## 相關頁面
- [[weight-space-models]]、[[lora]]、[[agent-harness]]、[[fine-tuning]]

## 來源
- https://arxiv.org/abs/2612.44245
- raw/processed/2026-12/2026-12-30-when-agents-can-rewrite-model-weights.md
