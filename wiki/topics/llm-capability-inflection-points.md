---
title: LLM 能力躍進時間線（2025-11 至 2026-11）
type: topic
tags: [coding-agent, frontier-models, timeline]
prerequisites: [llm-agent, benchmark, reasoning-models]
sources: [raw/processed/2026-11/2026-11-28-llm-inflection-points.md, raw/processed/2026-11/2026-11-28-gpt-6-2-astra-history.md]
updated: 2026-11-28
---

# LLM 能力躍進時間線（2025-11 至 2026-11）

## 概觀
這一頁整理 Simon Willison 觀察到的三次（可能四次）LLM／coding agent 能力躍進，以及幾個佐證案例。它是**單一作者的主觀判斷**，不是系統性評測；價值在於提供「從工程師實際使用感受看，過去一年發生了什麼」。讀這頁前，建議先懂 [[llm-agent]]（能自己呼叫工具、反覆嘗試的 LLM 程式）與 [[benchmark]]（為什麼官方跑分不足以描述這種體感變化）。

## 主要內容
1. **2025-11：coding agent 變可靠。** Claude Opus 4.5（2025-11-24）是作者第一個覺得預設輸出通常正確的 coding 模型；GPT-5.1／Codex 有類似效果。日常 coding 輸出多半一次到位。見 [[claude-models]]、[[gpt]]。
2. **2026 年中：「Fable class」。** 給定明確目標與工具（[[tool-use]]），模型能靠持續嘗試直到解決問題；包含 Fable 5／5.1／5.2、Opus 5.5、GPT-6 Astra。Mythos 因進攻性資安能力曾被保留不釋出，Fable 5 則是封鎖資安用途的版本。作者的工作假設：只要能清楚描述軟體，Fable 就能建出來。這類能力與 [[reasoning-models]]（會長時間推理的模型）密切相關。
3. **2026 秋：3D 建模與遊戲設計。** 前沿模型在 Blender／Three.js 3D 建模，以及判斷遊戲「好不好玩」的調整上大幅進步。
4. **可能的第四次：** [[claude-models]] 的 Fable 5.2（2026-11-09），作者自述尚不確定。

## 佐證案例
- 歷史學者 Mark Humphries 用 GPT-6.2 Astra（[[gpt]]）以極少提示、約 22 分鐘辨識出耶魯 Beinecke 圖書館一本 1808 年匿名素描本的作者線索，並找到一份冷門史料佐證，之後查證成立；他預期史學界將出現類似數學界的「信心危機」。
- 同期 AI for science 案例：蛋白質設計（[[gpt]]）、量子演算法 agent 團隊（[[gemini]]）。
- 同期架構動向：[[looped-transformer]]（GLM-5.4 等）。

## 比較表
| 階段 | 時間 | 代表模型 | 體感變化 |
|---|---|---|---|
| 可靠的 coding agent | 2025-11 | Opus 4.5、GPT-5.1/Codex | 預設輸出多半正確 |
| Fable class | 2026 年中 | Fable 5 系列、Opus 5.5、GPT-6 Astra | 給目標就能持續做到解 |
| 3D／遊戲設計 | 2026 秋 | 前沿模型 | Blender／Three.js、遊戲調整 |
| 可能的第四次 | 2026-11 | Fable 5.2 | 作者尚不確定 |

## 目前的爭議或未解問題
> ⚠️ 待確認：以上皆為單一作者主觀判斷與個案，非系統性評測；各模型自報的 [[benchmark]] 數據亦未經獨立驗證。體感進步如何量化、是否存在「信心危機」式的專業衝擊，仍有待觀察。

## 相關頁面
- [[claude-models]]、[[gpt]]、[[gemini]]、[[glm]]
- [[llm-agent]]、[[reasoning-models]]、[[agent-memory]]、[[looped-transformer]]
- [[llm-basics-learning-path]]

## 來源
- raw/processed/2026-11/2026-11-28-llm-inflection-points.md
- raw/processed/2026-11/2026-11-28-gpt-6-2-astra-history.md
