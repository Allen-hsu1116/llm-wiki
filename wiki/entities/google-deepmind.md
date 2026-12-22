---
title: Google DeepMind
type: entity
tags: [company, google, deepmind, gemini]
prerequisites: [multimodal, reinforcement-learning]
sources: [raw/processed/2026-12/2026-12-22-deepmind-security-oversight-agent.md, https://deepmind.google/blog/introducing-alphaproof-code/, https://blog.google/innovation-and-ai/models-and-research/google-deepmind/genie-4-now-available-project-genie/, https://en.wikipedia.org/wiki/Google_DeepMind, https://deepmind.google/blog/finding-faster-quantum-algorithms-with-agents-and-formal-verification/]
updated: 2026-12-22
---

# Google DeepMind

## 是什麼
Google DeepMind 是 Google 旗下的 AI 研究與產品團隊。DeepMind 於 2010 年 11 月在英國由 Demis Hassabis、Shane Legg、Mustafa Suleyman 創立，2014 年被 Google 收購；2023 年 4 月與 Google Brain 合併為 Google DeepMind，總部在倫敦（Wikipedia）。它既做基礎研究，也開發 Google 的旗艦模型 [[gemini]]。

## 核心特色
- **模型系列**：[[gemini]]（多模態、含 Gemini 4 的 Argon／Carbon／Neon／Hydrogen）；開放權重的 Gemma（2024-02 首次發布，見 [[open-weights]]）。
- **科學 AI 傳統**：AlphaGo（2016 年擊敗李世乭，以 [[reinforcement-learning]] 訓練）、AlphaFold（蛋白質結構預測，Hassabis 與 John Jumper 以此共同獲得 2024 年諾貝爾化學獎）。這個傳統延續到 2026-11 的量子演算法 agent 研究：多組 Gemini 4 agent 搭配 Lean 驗證（[[formal-verification]]）。
- 與 Google Quantum AI 等團隊合作做 AI for science。

## 時間軸
- 2026-12-22 — 發表**安全監督 agent**：在 agent 動作執行前以確定性規則＋選擇性 LLM 判斷給出 Allow／Ask／Deny，自報攻擊成功率比純 AI 監控低約 4 倍、約 99% 動作不被打斷，先用於 Antigravity Auto mode 與 Gemini app 程式碼執行（細節與限制見 [[prompt-injection]]、[[llm-agent]]；廠商自報）。
- 2026-12-16 — 發表 Gemini Live 1／Live Duplex 1（全雙工語音視訊）與資安模型 Gemini Titanium（Fairwind Beacon 限定），細節見 [[gemini]]。
- 2026-12-15 — 發表 Gemini Decision 2（決策模型）與 Lyria 4（音樂模型），細節見 [[gemini]]；同日另有〈How Gemini 4 is helping scientists accelerate their research〉未能讀取全文，未收錄。
- 2026-12-08 — 發表圖像模型 Nano Banana 3（精確編輯、圖層、SVG 輸出；詳見 [[gemini]]）。
- 2026-12-07 — Import AI 484 補充 CellGemma 細節：以 10 個資料集（15,905 種擾動、235 株細胞）微調，自報在 32 個分佈外評測中以前代 27B 模型約六分之一大小捕捉 49% 真實訊號（群體平均基線 33%），單張工作站 GPU 可跑。
- 2026-12-01 — 發表 **CellGemma**：以 Gemma 4 E4B 架構、Apache 2.0 開放的細胞反應預測模型，訓練於 5.64 億個細胞狀態，可預測藥物／cytokine／CRISPR 擾動；在 GPNMB 的 CAR T 概念驗證中，預測藥物於甲狀腺癌細胞株增加標靶表現（自報，單一癌種）。
- 2026-11-24 — Mass Spec Skills for Google Antigravity：用 agent 工作流程註解質譜「暗物質」，並提供 1 萬名科學家六個月最高用量方案（[[gemini]]、[[llm-agent]]）。
- 2026-11-18 — Genie 4 於 Project Genie 推出：互動世界模型，首度加入即時原生音訊，限 Google AI Ultra 訂閱者（[[multimodal]]）。
- 2026-11-10 — AlphaProof Code：以 Lean 驗證 Signal 協定實作（[[formal-verification]]）。
- 2026-11-23 — 與 Google Quantum AI 發表 agent 團隊改進量子演算法（[[gemini]]、[[formal-verification]]）。
- 2026-11-18／12／10 — Gemini 4 Neon／Hydrogen／Carbon 陸續發布（[[gemini]]）。
- 2026-10-01 — Gemini 4 Argon 官方公告。
- 2023-12-06 — Gemini 1.0。
- 2023-04 — DeepMind 與 Google Brain 合併。
- 2016 — AlphaGo 勝李世乭。

## 相關頁面
[[gemini]]、[[formal-verification]]、[[openai]]、[[anthropic]]、[[updates/2026-11]]

## 來源
- https://en.wikipedia.org/wiki/Google_DeepMind
- https://deepmind.google/blog/finding-faster-quantum-algorithms-with-agents-and-formal-verification/
- https://deepmind.google/blog/interpreting-mass-spectra-with-google-antigravity/
- https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/
