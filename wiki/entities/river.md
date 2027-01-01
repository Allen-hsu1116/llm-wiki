---
title: River（River-1-Base）
type: entity
tags: [company, open-weights, moe, river]
prerequisites: [mixture-of-experts, open-weights, attention]
sources: [raw/processed/2027-01/2026-12-31-river-1-base.md, https://river.ai/river-1-base, https://simonwillison.net/2026/Dec/31/grok-5-river-1/]
updated: 2027-01-01
---

# River（River-1-Base）

## 是什麼
River 是 2026 年新創公司，執行長為 Igor Babuschkin（xAI 共同創辦人之一）。2026-12-31 釋出開放權重基礎模型 River-1-Base。所謂「base（基礎）模型」是只做完預訓練、尚未做指令微調的版本，不能直接當聊天助理用。

## 核心特色
- **超稀疏 [[mixture-of-experts]]**：總參數 2.66T、每 token 只啟用 52.8B（稀疏比約 50×）；1,536 個路由專家每次選 16 個，另有 2 個共享專家，路由不用輔助負載平衡損失。
- **混合注意力**：3 層局部滑動窗口（每個 token 只看最近 2,048 個 token）配 1 層全域 MLA（把 [[kv-cache]] 壓成低維向量的 [[attention]] 變體），支援 1M token [[context-window]]。
- **低成本訓練（自報）**：4 人團隊、約 60 天、2,304 張 GB300、15.42T token、約 $750 萬。
- **授權**：River Open Model License，可商用、微調、蒸餾（[[distillation]]）與再散布，衍生模型名稱須含「River」，見 [[open-weights]]。
- **自報基準**：對 DeepSeek-V4-Pro-Base，SWE-bench Verified Func 59.9 vs 44.4、MATH 82.2 vs 71.2、LongBench-v2 58.3 vs 45.8；但 SimpleQA／TriviaQA 等知識問答落後。

## 時間軸
- 2026-12-31 — **River-1-Base** 開放權重釋出（權重約 5.32 TB，Hugging Face）。公司自述前 20 層約 25.5% 的 SwiGLU 單元（前饋層的門控神經元）仍休眠；所有數字未經獨立驗證；尚無指令微調版。

## 相關頁面
- [[mixture-of-experts]]、[[open-weights]]、[[deepseek]]、[[grok]]、[[updates/2026-12]]

## 來源
- raw/processed/2027-01/2026-12-31-river-1-base.md
- https://river.ai/river-1-base
- https://simonwillison.net/2026/Dec/31/grok-5-river-1/
