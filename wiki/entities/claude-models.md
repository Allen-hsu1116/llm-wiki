---
title: Claude（Anthropic 模型系列）
type: entity
tags: [anthropic, model-family, claude]
prerequisites: [llm-agent, context-window, benchmark]
sources: [raw/processed/2026-11/2026-11-28-claude-fable-mythos-5-2.md, raw/processed/2026-11/2026-11-28-components-of-agent-memory.md, raw/processed/2026-11/2026-11-28-building-strong-safety-evaluations.md, raw/processed/2026-11/2026-11-28-llm-inflection-points.md, https://en.wikipedia.org/wiki/Claude_(language_model), https://aireleasetracker.com/md/company/anthropic]
updated: 2026-11-28
---

# Claude（Anthropic 模型系列）

## 是什麼
Claude 是 Anthropic 開發的大型語言模型（LLM，能讀寫文字與程式碼的 AI 模型）系列，透過網頁／App、API 與雲端平台（AWS、Google Cloud、Azure）提供。對工程師來說，最常見的用法是兩種：把它當 API 呼叫，或使用以它為核心的 coding agent（見 [[llm-agent]]，例如 Claude Code）。

模型以「系列＋世代」命名（本 wiki 依規則以系列為 entity，版本差異寫在時間軸）。目前世代中有幾個「檔位」：**Opus**（通用主力）、**Fable**（更強、面向所有使用者）、**Mythos**（與 Fable 共用底層模型，但僅限通過驗證計畫的機構，因進攻性資安能力較強）。

## 核心特色
- **長時間自主工作的 agent 能力**：被 Simon Willison 歸為「Fable class」——給定目標與工具即可持續嘗試直到解決，見 [[llm-capability-inflection-points]]、[[llm-agent]]、[[tool-use]]。
- **雙角色用法**：Fable 5.2 可當 Advisor（輔助較小模型）或 Orchestrator（分派子任務給其他模型）。
- **分級安全防護**：同一底層模型依對象開放不同能力（Fable 5.2 擋較多資安／生物用途；Mythos 5.2 經驗證計畫提供）。Anthropic 稱 Fable 5.2 誤擋合法請求比 5.1 少約 55%，並稱 anti-distillation 保護可減少 90–99% 被收割的資料（皆為廠商自報；背景見 [[adversarial-distillation]]、[[distillation]]）。
- **記憶研究**：Anthropic 以 Claude 系列研究 agent 如何寫筆記與「dreaming」整理，見 [[agent-memory]]。
- **評測方法**：Anthropic 公開整理安全評測實務，見 [[safety-evaluations]]。

## 時間軸
- 2026-11-09 — **Fable 5.2 / Mythos 5.2**：兩者共用底層模型。定價 $8／$40（每百萬輸入／輸出 [[token]]）；fast mode $16／$80、最高 2.5 倍生成速度；輸出速度較 Fable 5.1 快最多 30%；API ID `claude-fable-5-2`。廠商自報基準（見 [[benchmark]]）：FrontierCode 2.0 49.1%（Fable 5.1 為 32.4%、Opus 5.5 為 45.5%）、OSWorld 2.1 89.3%（電腦操作任務）、Humanity's Last Exam（含工具）74.2%；Mythos 5.2 的 CVE Rediscovery 89.6%。Anthropic 建議一般日常程式與知識工作先用 Opus 5.5。Simon Willison 推測它可能是第四次能力躍進，但自述尚不確定。
- 2026-11-06 — 發表 agent 記憶研究：Fable 5 只存「畫面看不到的資訊」，在 Pokémon Red 得 4 徽章，Sonnet 3.7 存 413 個檔案僅 1 徽章（見 [[agent-memory]]）。
- 2026-11-13 — 發表建構強健安全評測的實務文章（見 [[safety-evaluations]]）。
- 2026 年中 — Fable 5 系列、Opus 5.5 等「Fable class」模型出現；Mythos 因進攻性資安能力曾被保留不釋出，Fable 5 為封鎖資安用途的版本（來源：Willison）。
- 2025-11-24 — Claude Opus 4.5：Willison 第一個覺得預設輸出通常正確的 coding 模型。
- 2025-05-22 — Claude Opus 4 與 Sonnet 4 發布（第三方追蹤站資料）。
- 2023-03-14 — Claude 1 首次發布（第三方追蹤站資料）。

> ⚠️ 待確認：Fable 5.2 的基準與安全數據皆為廠商自報，未見獨立驗證；早期版本日期取自第三方整理站，未對照 Anthropic 官方公告。

## 相關頁面
- [[gpt]]、[[gemini]]（同級競爭系列）
- [[agent-memory]]、[[safety-evaluations]]、[[adversarial-distillation]]
- [[llm-capability-inflection-points]]、[[reasoning-models]]

## 來源
- raw/processed/2026-11/2026-11-28-claude-fable-mythos-5-2.md
- raw/processed/2026-11/2026-11-28-components-of-agent-memory.md
- raw/processed/2026-11/2026-11-28-building-strong-safety-evaluations.md
- raw/processed/2026-11/2026-11-28-llm-inflection-points.md
- https://en.wikipedia.org/wiki/Claude_(language_model)
- https://aireleasetracker.com/md/company/anthropic
