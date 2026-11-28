---
url: https://openai.com/index/combatting-adversarial-distillation
source: OpenAI News
published: 2026-11-20
fetched: 2026-11-28
---

## 摘要
OpenAI 說明如何對抗「對抗式蒸餾」：未經授權以他人模型輸出訓練模型，可能繞過原有安全防護，尤其在資安與生物領域。文章指出受保護的推理軌跡（reasoning traces）對蒸餾特別有價值，並介紹請求層與帳號網路層的防禦及成效。

## 重點
- 內部資安研究：以完整推理軌跡訓練的學生模型，SFT 後勝過只用推理摘要者；RL 後在最大推理預算下仍領先。
- 防禦：對抗訓練、輸入／輸出分類器（含 tool-call 參數）、API 限制；另有活動層級調查、帳號網路處置、與其他供應商共享 IoC。
- 自適應紅隊：還原先前請求受保護推理的攻擊成功率 54.0%（GPT-6 Astra）→ 0.2%（GPT-6.2 Astra）；當前請求 22.9% → 0.9%。
- 今年看到多起未授權蒸餾活動，每週處置帳號數千至數萬；OpenAI 稱曾向國會簡報 DeepSeek 嘗試蒸餾美國前沿模型，並稱九月報告將一起被阻斷活動的核心部分歸因於與 Moonshot AI 相關人士（廠商說法）。

## 可能相關的 wiki 頁面
- [[adversarial-distillation]]
- [[safety-evaluations]]
