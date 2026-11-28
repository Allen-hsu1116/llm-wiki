---
title: Claude Fable 5.2 / Mythos 5.2
type: entity
tags: [anthropic, model, claude]
sources: [raw/processed/2026-11/2026-11-28-claude-fable-mythos-5-2.md]
updated: 2026-11-28
---

# Claude Fable 5.2 / Mythos 5.2

Anthropic 於 2026-11-09 發布的兩款共用底層模型的 Claude 版本：Fable 5.2 面向所有使用者，Mythos 5.2 僅限通過驗證計畫的機構。

## 重點
- Fable 5.2 有較強的資安與生物安全防護；Mythos 5.2 經 Cyber／Life Sciences Verification Program 提供。
- 定價 $8／$40（每百萬輸入／輸出 token）；fast mode $16／$80，最高 2.5 倍生成速度。API ID `claude-fable-5-2`。
- 可作為 Advisor（輔助較小模型）或 Orchestrator（分派子任務）。
- 廠商自報基準：FrontierCode 2.0 49.1%、OSWorld 2.1 89.3%、HLE（含工具）74.2%。
- 輸出速度較 Fable 5.1 快最多 30%；Anthropic 建議一般任務先用 Claude Opus 5.5。
- 誤擋合法請求比 Fable 5.1 少約 55%。

> ⚠️ 待確認：以上基準與安全數據皆為廠商自報，未見獨立驗證。

## 相關頁面
- [[agent-memory]]（Fable 5 在記憶顯著性判斷上的表現）
- [[safety-evaluations]]

## 來源
- raw/processed/2026-11/2026-11-28-claude-fable-mythos-5-2.md
