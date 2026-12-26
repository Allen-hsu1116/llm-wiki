---
title: Meta Muse
type: entity
tags: [meta, muse, multimodal, model-series]
prerequisites: [multimodal, context-window]
sources: [raw/processed/2026-12/2026-12-19-meta-muse-glimmer-1-5.md, https://dev.meta.ai/models/muse-glimmer, raw/processed/2026-12/2026-12-17-muse-ember-1-1.md, https://dev.meta.ai/models/muse-ember]
updated: 2026-12-26
---

# Meta Muse

## 是什麼
Muse 是 Meta（Meta Superintelligence Labs）的多模態模型系列，透過 Meta Model API、Muse Code 訂閱方案，以及 OpenRouter、Google Cloud 提供。頁面上可見 Muse Glimmer（本機開放權重）、Muse Spark、Muse Wonder（較大、負責規劃與推理）、Muse Ember（最小最便宜）、Muse Image 與 Muse Video。本頁依官方模型頁整理，未揭露的規格（參數量、架構、授權、是否開放權重）一律未知。

## 核心特色
- **Ember 定位**：用於大量平行的 agent 子任務（程式修改、工具呼叫、文件擷取），建議與大模型搭配：大模型規劃與協調、Ember 執行（見 [[llm-agent]]、[[tool-use]]）。
- **原生多模態**：同時處理文字、圖片、音訊、影片（見 [[multimodal]]）。
- **低價長上下文**：Ember 1.1 的 [[context-window]] 為 1M token；每百萬 token 輸入 $0.07、輸出 $0.35、快取輸入 $0.002（快取價是重用先前計算結果的折扣，概念類似 [[kv-cache]]）。

## 時間軸
- 2026-12-22 — Epoch AI 將 Glimmer 1.5（ECI 156.3）列為當時 <40B 開放模型紀錄，並在 48GB MacBook Pro 上實測可跑 coding agent（見 [[open-weights]]）。
- 2026-12-18 — **Muse Glimmer 1.5**（HN 736 分）：30B 參數 dense（非 MoE，每個 token 用全部參數）的多模態模型，**Apache 2.0 開放權重**，主打本機（支援的 GPU／Mac）agent 與 coding：工具呼叫、跨重啟持久狀態、自我管理記憶、螢幕與文件理解。自報（xhigh）DeepSWE v1.1 74.1（Qwen4-35B-A3B 63.0）、AutomationBench-AA 65.0（57.9）、OSWorld v2.1 32.1（Qwen 3.8-27B 22.4）、HLE Diamond-AA 24.7；ScreenSpot Pro 輸給 Inkling 2 Mini；Terminal-Bench 4.1-AA 僅 34.9。支援 [[vllm]]、[[llama-cpp]]、ExecuTorch（手機／邊緣），附[[quantization]]與[[speculative-decoding]]指南。> ⚠️ 待確認：頁面未載發布日期、context 長度與記憶體需求；基準皆 Meta 自報。見 [[open-weights]]。
- 2026-12-16 — **Muse Ember 1.1**（HN 熱議）：自報 AutomationBench-AA 42.2（1.0 為 37.8）、Terminal-Bench 4.1-AA 54.0（41.9）、Coding Agent Index-AA 46、OSWorld 2.1 75.7（部分計分）／39.1（二元計分）、Artificial Analysis Index 41；對比 Claude Haiku 5.5 與 GPT-6 Luna 多數項目領先，但 FrontierCode 2.0.1-AA 29.7 低於 Haiku 5.5 的 34.9。客戶背書皆為廠商挑選。> ⚠️ 待確認：頁面未載發布日期（以 HN 日期為準）、參數量與授權。

## 相關頁面
[[multimodal]]、[[llm-agent]]、[[claude-models]]、[[gpt]]、[[updates/2026-12]]

## 來源
- raw/processed/2026-12/2026-12-17-muse-ember-1-1.md
- raw/processed/2026-12/2026-12-19-meta-muse-glimmer-1-5.md
- https://dev.meta.ai/models/muse-ember
- https://dev.meta.ai/models/muse-glimmer
