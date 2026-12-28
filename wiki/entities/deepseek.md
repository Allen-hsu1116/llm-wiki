---
title: DeepSeek
type: entity
tags: [company, model-family, open-weights, moe, china]
prerequisites: [mixture-of-experts, open-weights, tool-use]
sources: [raw/processed/2026-12/2026-12-19-raschka-roundup-looped-qwen4.md, raw/processed/2026-12/2026-12-14-deepseek-v41-flash-1214.md, https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214, https://www.interconnects.ai/p/latest-open-artifacts-26-new-deepseek, raw/processed/2026-12/2026-12-28-deepseek-engineer-year-review.md]
updated: 2026-12-28
---

# DeepSeek

## 是什麼
DeepSeek（深度求索）是中國的 AI 公司，以高品質的[[open-weights]]（公開權重，可自行下載執行）模型聞名，授權多為 MIT。旗艦系列為 V 系列（V4、V4.1）通用模型；也釋出過 R1（推理模型）、Coder、Prover（數學證明）、OCR 等專用模型。Nathan Lambert 評為「今年秋天中國最穩定的開放模型廠」。

## 核心特色
- **[[mixture-of-experts]]**：V4.1-Flash-1214 據 Interconnects 為 550B 參數的 MoE（官方模型卡未寫參數數字）。
- **KV cache 壓縮**：V4.1-Flash 的引用標題為「Pushing the Limits of KV Cache Compression」，主打壓縮 [[kv-cache]] 以支援 1M token 的 [[context-window]]（技術細節尚未讀到）。
- **平行工具呼叫**：1214 版讓一回合同時發出多個 [[tool-use]] 呼叫，減少 [[llm-agent]] 的來回次數與等待時間。
- 輸入支援文字＋圖片，權重為 FP8（8 位元浮點，見 [[quantization]]）。

## 時間軸
- 2026-12-28 — 內部工程師觀點：kernel 研究員劉胜与（負責 V4.1 主要 attention kernel）發表年終長文，指 AI 已接手自己的 kernel 開發工作，卻仍選擇留下、教模型寫 kernel；提出對「大睡理論」的反駁、預期 2027 年遞迴自我改進（RSI）加速，並主張開源路線、批評封閉壟斷（個人主觀立場，經 Fred Gao 英譯；非公司官方立場）。見 [[open-weights]]。
- 2026-12-19 — Raschka：V4.1 Flash 1214 Intelligence Index 40.6（Kimi K3.1 Pro 46.6），每任務 $0.86、約 208k 輸出 token；約 41% 的 Terminal-Bench-Science 嘗試撞 1M token 上限，改用自報分數估計約 44；Coding Agent Index 兩者約 49（見 [[kimi]]）。
- 2026-12-14 — **DeepSeek-V4.1-Flash-1214**（MIT）：升級自 V4.1-Flash 與 1017 版。自報（agent 類用 Claude Code harness 評測）：Terminal-Bench 4.1 61.1（前版 39.2；Kimi K3.1 Pro 68.2、Claude Opus 5.5 66.4、GPT 6.2 Sol 61.5）、Terminal-Bench Science 46.5（前版 11.3，GPT 6.2 Sol 67.1）、SWE-sweep 13.1、OSWorld V2.1 83.3（離線子集）、THU-ResearchMath（私有 65 題）65.7（GPT 6.2 Sol 86.2）。輸出長度與前版相當但耗時大減；建議 max_tokens ≥ 256K、context 1M。同時釋出 prompt 編碼參考實作與 Rust 函式庫 deepseek-recipe。仍落後頂尖封閉模型，科學／數學差距尤大。見 [[benchmark]]。
- 2026-10-17 — V4.1-Flash-1017（前一版；日期由命名推測）。
- 背景：美國 DoD 承包商禁用 DeepSeek 模型的動向被 Interconnects 視為可能擴大到所有中國模型的滑坡；TRACE Act 擬對開放權重下載做 KYC，見 [[open-weights]]。

> ⚠️ 待確認：參數量 550B 僅來自 Interconnects；V4.1-Flash 與 V4 其他版本的發布日期、技術報告內容尚未讀取。

## 相關頁面
- [[kimi]]、[[minimax]]、[[qwen]]、[[thinking-machines-lab]]、[[open-weights]]、[[updates/2026-12]]

## 來源
- raw/processed/2026-12/2026-12-14-deepseek-v41-flash-1214.md
- https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214
- https://www.interconnects.ai/p/latest-open-artifacts-26-new-deepseek
