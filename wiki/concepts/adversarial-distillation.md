---
title: 對抗式蒸餾 (Adversarial Distillation)
type: concept
tags: [security, distillation, safety, openai]
sources: [raw/processed/2026-11/2026-11-28-adversarial-distillation.md]
updated: 2026-11-28
---

# 對抗式蒸餾

未經授權以他人前沿模型的輸出訓練自己的模型，可能連帶繞過原模型的安全防護（尤其資安、生物領域）。

## 重點
- 受保護的推理軌跡價值高：OpenAI 內部資安研究中，用完整推理軌跡訓練的學生模型在 SFT 後勝過僅用摘要者；RL 後在最大推理預算下仍領先，低預算下摘要訓練者較佳。
- 防禦分兩層：請求層（對抗訓練、輸入／輸出分類器、API 限制）與活動層（調查協同萃取、處置帳號網路、與其他供應商共享 IoC）。
- 自適應紅隊中，還原先前請求推理的成功率由 54.0%（GPT-6 Astra）降至 0.2%（GPT-6.2 Astra）。
- 建議：保護整段互動中的私有推理、把萃取攻擊紀錄當回歸測試、結合兩層防禦、與部署夥伴協調。

> ⚠️ 待確認：數據與對 DeepSeek、Moonshot AI 的指稱皆為 OpenAI 單方說法，未見第三方驗證。

## 相關頁面
- [[safety-evaluations]]
- [[openai-gpt-6-protein-design]]（同為 GPT-6 系列的安全／雙重用途討論）

## 來源
- raw/processed/2026-11/2026-11-28-adversarial-distillation.md
