---
title: Gemini（Google DeepMind 模型系列）
type: entity
tags: [google-deepmind, model-family, gemini]
prerequisites: [llm-agent, multimodal]
sources: [raw/processed/2026-11/2026-11-28-gemini-quantum-agents.md, https://deepmind.google/blog/finding-faster-quantum-algorithms-with-agents-and-formal-verification/, https://ai.google.dev/gemini-api/docs/changelog]
updated: 2026-11-28
---

# Gemini（Google DeepMind 模型系列）

## 是什麼
Gemini 是 Google（主要由 Google DeepMind 團隊）開發的大型語言模型系列，從一開始就設計成[[multimodal]]（多模態：同一個模型處理文字、圖片、音訊、影片）。透過 Gemini App、Google Cloud／Gemini API 提供。目前世代為 Gemini 4，內部有多個子型號（來源提及 Carbon、Hydrogen、Neon，細節尚未收錄）。

## 核心特色
- **[[multimodal]] 原生設計**。
- **多 agent 協作 + 形式化驗證**：Gemini 4 的 [[llm-agent]] 團隊能獨立研究、共用筆記本、定期開會，並把結果交給 Lean（一種證明輔助工具，可用程式檢查數學／邏輯證明是否正確）驗證——相當於讓模型的輸出通過「編譯器」檢查，降低 [[hallucination]] 的風險。
- 早期世代主打長 [[context-window]] 與 [[mixture-of-experts]] 架構（Gemini 1.5 Pro，2024-02，第三方整理）。

## 時間軸
- 2026-11-23 — **Gemini 4 量子演算法 agent 團隊**（DeepMind × Google Quantum AI）：多組 Gemini 4 agent 獨立研究，共用筆記本，每四小時虛擬開會；成果以 Lean 驗證，Lean 函式庫與已驗證解已開源。
  - 慣性約束核融合模擬：計算成本降 11.8×，記憶體由 5,650 降至 4,338 個糾錯 qubit。
  - 光化學分子模擬 8× 更便宜；Cytochrome P450 模擬 2.5×（qubit 481→333）；Grover 搜尋某實作 2.57×；arcsin 例程 290×。
  - 限制：仍不足以在首批糾錯量子電腦上跑完整科學模擬；量子電路無法在古典電腦或現有小型量子處理器上直接測試，所以驗證才格外重要。
- 2025-03-25 — Gemini 2.5 Pro 實驗版，首個 2.5「thinking」模型（見 [[reasoning-models]]；第三方整理）。
- 2024-02-15 — Gemini 1.5 公布（第三方整理，單一來源）。
- 2023-12-06 — Gemini 1.0（Ultra／Pro／Nano 三檔）發布。

> ⚠️ 待確認：量子成果為廠商自報；Gemini 4 其他子型號（Carbon／Hydrogen／Neon）細節尚未讀取，早期日期取自第三方整理。

## 相關頁面
- [[claude-models]]、[[gpt]]
- [[llm-capability-inflection-points]]（AI for science 的另一個例子見 [[gpt]]）
- [[tool-use]]

## 來源
- raw/processed/2026-11/2026-11-28-gemini-quantum-agents.md
- https://deepmind.google/blog/finding-faster-quantum-algorithms-with-agents-and-formal-verification/
- https://ai.google.dev/gemini-api/docs/changelog
