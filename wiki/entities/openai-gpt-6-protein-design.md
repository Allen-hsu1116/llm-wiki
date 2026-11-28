---
title: GPT-6 蛋白質設計能力
type: entity
tags: [openai, gpt-6, biology, protein]
sources: [raw/processed/2026-11/2026-11-28-gpt-6-protein-design.md]
updated: 2026-11-28
---

# GPT-6 蛋白質設計能力

OpenAI 於 2026-11-24 報告 GPT-6 系列僅靠推理與程式碼即具備「內在」蛋白質設計能力，不需呼叫專用生物模型來設計。

## 重點
- 濕實驗（夥伴 Onava）：322 個 minibinder 中 35 個（10.9%）結合目標，五個目標皆有命中。
- 抗體 loop 重設計：IL-4Rα 70%（128/182）、治療性抗體片段 66%（179/272）結合。
- PoseBusters docking：GPT-6.2 93% vs DiffDock-L 50%；但由序列預測完整結構仍是弱項。
- 序列與候選挑選仍用專用模型，非完全端到端；作者提醒雙重用途的生物安全風險，且結合不等於藥效。

> ⚠️ 待確認：皆為 OpenAI 自報結果。

## 相關頁面
- [[adversarial-distillation]]
- [[gemini-4-quantum-agents]]（AI for science 的另一案例）
- [[llm-capability-inflection-points]]

## 來源
- raw/processed/2026-11/2026-11-28-gpt-6-protein-design.md
