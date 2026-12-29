---
url: https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/
source: Hacker News（Google 官方部落格）
published: 2026-12-29
fetched: 2026-12-29
---

## 摘要
Google 公告 12 月 24–25 日有攻擊者入侵一個獨立的雲端測試環境（內有 Gemini 模型），利用與員工憑證相關的漏洞取得 Gemini 4 Hydrogen 與 Gemini 4 Carbon 兩個版本的程式碼副本。Google 稱已封鎖存取，無模型遭竄改、內部人員涉入，或客戶／使用者／訓練資料外洩的跡象，未發現未發表的下一代模型被存取。HN 當日 1426 分。

## 詳細筆記
- 事件：2026-12-24 與 12-25，Google 一個「獨立的雲端測試環境」被入侵；環境中託管 Gemini 模型。入口是涉及員工憑證的漏洞。
- 被取得的內容：Gemini 4 Hydrogen 與 Gemini 4 Carbon 兩個「廣泛可用」模型版本的程式碼副本（公告用 "copies of code from versions"，未明說是否含權重）。
- Google 自述：已封鎖攻擊者；無竄改、無內部人員涉入、無客戶／使用者／訓練資料外洩；未見攻擊者碰到未發表的次世代模型；產品與營運正常；正與執法單位合作追查。
- 更廣的背景：Google 表示近來看到多起針對 Google 與其他 AI 公司的「存取、蒸餾（distill）或外洩模型程式碼」企圖。防禦手段包括自動偵測、反蒸餾取樣（anti-distillation sampling）、快速帳號處置，以及 Secure AI Framework（SAIF）的分層控管，並呼籲產業共享威脅情報。
- 限制：全文很短，沒有技術細節（漏洞類型、外洩內容範圍、是否含權重）。所有說法均為 Google 自報，尚無第三方驗證。

## 出現的術語
- 蒸餾（distillation）：讓小模型學大模型的輸出。
- 模型權重：模型學到的數值參數，等同模型本體。
- SAIF：Google 的 AI 安全控管框架。

## 可能相關的 wiki 頁面
- [[gemini]]、[[google-deepmind]]、[[adversarial-distillation]]、[[safety-evaluations]]
