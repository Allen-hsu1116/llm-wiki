---
title: 對抗式蒸餾 (Adversarial Distillation)
type: concept
tags: [security, distillation, safety, openai]
prerequisites: [distillation, reasoning-models, fine-tuning, reinforcement-learning]
sources: [raw/processed/2026-11/2026-11-28-adversarial-distillation.md, https://arxiv.org/abs/1503.02531]
updated: 2027-01-01
---

# 對抗式蒸餾 (Adversarial Distillation)

> 先備知識：[[distillation]]、[[reasoning-models]]、[[fine-tuning]]、[[reinforcement-learning]]

## 一句話說明
未經授權，以他人前沿模型的輸出去訓練自己的模型（[[distillation]]），並因此可能連帶繞過原模型的安全防護，尤其在資安與生物領域。

## 為什麼需要它（它解決什麼問題）
蒸餾本身是正當技術：讓小模型（學生）模仿大模型（老師）的輸出以降低成本（Hinton 等人 2015 年的經典論文）。問題在於：若有人大量呼叫別家 API、收集回答來訓練自己的模型，既可能侵犯智財，又可能把「有能力但沒有安全防護」的模型放出來——老師有的拒答與防護，不一定會被學生學走。因此這成為前沿實驗室必須防禦的威脅類別。

## 怎麼運作
攻擊面（類比：爬蟲大量抓取你的 API，再拿來訓練競品）：
- 收集前沿模型的輸出，尤其是**推理軌跡**（[[reasoning-models]] 在給出答案前的思考過程），因為它資訊量大、對訓練價值高。
- OpenAI 的內部資安研究：用完整推理軌跡訓練的學生模型，SFT（[[fine-tuning]] 的一種，用範例監督訓練）後勝過只用推理摘要者；再經 RL（[[reinforcement-learning]]）後，在最大推理預算下仍領先，低預算下則摘要訓練者較佳。

防禦分兩層：
1. **請求層**：對抗訓練、輸入／輸出分類器（含 tool-call 參數，見 [[tool-use]]）、API 限制。
2. **活動層**：調查協同萃取、處置帳號網路、與其他供應商共享 IoC（入侵指標）。

OpenAI 建議：保護整段互動中的私有推理、把萃取攻擊紀錄當回歸測試、結合兩層防禦、與部署夥伴協調。

## 優點與代價
- 防禦代價：隱藏或摘要推理軌跡會降低使用者的透明度與可除錯性；分類器可能誤擋合法請求。
- 攻擊者角度：成本低、規模可大（OpenAI 稱每週處置帳號數千至數萬）。

## 與相似方法的比較
- 一般 [[distillation]]：自家老師、授權使用、目的是壓縮；對抗式則未經授權且規避防護。
- 越獄（jailbreak）：針對單次回答繞過防護；對抗式蒸餾是把能力「複製」出去。

## 實例
- 2026-12-31 — NYT 報導稱 SpaceX 蒸餾自 Anthropic 模型（有爭議）；SemiAnalysis 認為 Grok 5 的行為輪廓與 Claude 不同，無定論 → [[grok]]
- 2026-12-29 — Google 公告 Gemini 測試環境遭入侵後，提到近來有多起針對各家 AI 公司的存取、蒸餾或外洩模型程式碼的企圖，防禦含自動偵測、反蒸餾取樣與快速帳號處置（見 [[gemini]]）。
- 2026-11-20 — OpenAI 公布防禦成效：自適應紅隊中，還原先前請求受保護推理的成功率由 54.0%（GPT-6 Astra）降至 0.2%（GPT-6.2 Astra）；當前請求 22.9% → 0.9%（見 [[gpt]]）。
- 2026-11-09 — Anthropic 稱 Fable 5.2 的 anti-distillation 保護可減少 90–99% 被收割的資料（見 [[claude-models]]）。

> ⚠️ 待確認：OpenAI 稱曾向國會簡報 DeepSeek 嘗試蒸餾美國前沿模型，並將一起被阻斷活動的核心歸因於與 Moonshot AI 相關人士；皆為 OpenAI 單方說法，未見第三方驗證。

## 相關頁面
- [[distillation]]、[[reasoning-models]]、[[safety-evaluations]]
- [[gpt]]、[[claude-models]]

## 來源
- raw/processed/2026-12/2026-12-29-google-gemini-exfiltration.md
- raw/processed/2026-11/2026-11-28-adversarial-distillation.md
- https://arxiv.org/abs/1503.02531 （Distilling the Knowledge in a Neural Network）
