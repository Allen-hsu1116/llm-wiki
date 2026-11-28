---
title: 形式化驗證（Formal Verification）與 Lean
type: concept
tags: [formal-verification, lean, proof, agent, verification]
prerequisites: [llm-agent, hallucination]
sources: [https://deepmind.google/blog/introducing-alphaproof-code/, https://lean-lang.org/about/, https://deepmind.google/blog/finding-faster-quantum-algorithms-with-agents-and-formal-verification/, raw/processed/2026-11/2026-11-28-gemini-quantum-agents.md]
updated: 2026-11-28
---

# 形式化驗證（Formal Verification）與 Lean

> 先備知識：[[llm-agent]]、[[hallucination]]

## 一句話說明
形式化驗證是用數學方式、由程式「機械檢查」某個主張（定理、演算法正確性）是否成立；Lean 是目前常被拿來和 AI 搭配的證明工具。

## 為什麼需要它（它解決什麼問題）
LLM 會 [[hallucination]]：給出看似合理、其實錯的推導。對數學、密碼學、量子電路這類「錯一步就全錯」的領域，人工審查又很貴。如果模型產出的證明能交給一個**不會被說服**的檢查器——證明要嘛通過、要嘛不通過——就不必信任模型本身。類比：模型是會寫出 bug 的開發者，Lean 是型別檢查器／編譯器；通過編譯的程式至少滿足型別系統保證的性質。

## 怎麼運作
- **Lean**：開源的程式語言兼證明助理（proof assistant）。你用同一種語言寫程式與證明，Lean 檢查證明；它使用依賴型別（dependent types，型別可以依賴值），因此能寫出精確的規格並證明軟體符合規格，也能編譯成原生程式碼。
- **Mathlib**：Lean 社群維護的數學函式庫，官方稱有超過一百萬行形式化數學（代數、分析、拓樸、機率、電腦科學）。AI 可以引用已被驗證的定理來組合新證明。
- **Lean FRO**：支撐 Lean 開發與社群的非營利研究組織，目標是讓 Lean 成為形式化數學、軟硬體驗證的公共基礎設施。
- **與 LLM 搭配**：模型負責「提出猜想與證明草稿」（創造性、可能出錯），Lean 負責「判定對錯」（嚴格、不會被騙）。失敗時錯誤訊息還可回饋給模型修正，這是一種可驗證的回饋，與 [[rlvr]] 的精神相近。

## 優點與代價
- 優點：結論的可信度不依賴模型；可與 agent 迴圈結合反覆嘗試。
- 代價：
  - 把問題「形式化」（翻譯成 Lean 能理解的精確陳述）本身困難，若陳述寫錯，證明再正確也沒意義（驗證的是你寫的規格，不是你心裡想的）。
  - 只適用於能形式化的領域；多數日常任務沒有現成的檢查器。
  - 驗證證明正確 ≠ 結果在物理世界有用。

## 與相似方法的比較
- **形式化驗證 vs 測試**：測試只能證明「這些輸入沒問題」；證明涵蓋所有輸入。但量子電路無法在古典電腦或現有小型量子處理器上直接測試，這正是形式化驗證格外有價值之處。
- **vs 模型當裁判**（見 [[benchmark]]）：後者便宜但有偏差；Lean 嚴格但適用範圍窄。

## 實例
- 2026-11-23：Google DeepMind 與 Google Quantum AI 以多組 Gemini 4 agent 團隊（獨立研究、共用筆記本、每四小時虛擬開會）改進量子演算法，產出較省資源的量子電路，並用 Lean 證明其正確性；Lean 函式庫與已驗證的解已開源（廠商自報）。見 [[gemini]]、[[google-deepmind]]、[[llm-agent]]。
- 2026-11-10：DeepMind 的 AlphaProof Code（多 LLM agent 框架，Gemini Carbon 寫證明）用 Lean 驗證 Signal 加密協定的實際程式碼：agent 產出逾 600 萬行 Lean，人類只審約 1%，耗時 4 週；人類專家負責決定「證什麼」（規格），並以重新植入兩個已修補漏洞測試系統能證明其不安全。限制：範圍僅 Signal 核心密碼學、保證品質取決於規格（廠商自報）。

## 相關頁面
[[hallucination]]、[[llm-agent]]、[[gemini]]、[[google-deepmind]]、[[reinforcement-learning]]、[[rlvr]]

## 來源
- https://lean-lang.org/about/
- https://deepmind.google/blog/introducing-alphaproof-code/
- https://deepmind.google/blog/finding-faster-quantum-algorithms-with-agents-and-formal-verification/
- raw/processed/2026-11/2026-11-28-gemini-quantum-agents.md
