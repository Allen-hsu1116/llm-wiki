---
title: Grok（SpaceX Super Intelligence）
type: entity
tags: [model-family, grok, spacex]
prerequisites: [looped-transformer, pretraining, benchmark]
sources: [raw/processed/2027-01/2026-12-31-grok-5.md, https://simonwillison.net/2026/Dec/31/grok-5-river-1/, https://latent.space/p/ainews-grok-5/]
updated: 2027-01-01
---

# Grok（SpaceX Super Intelligence）

## 是什麼
Grok 是 SpaceX Super Intelligence（前身 SpaceXSI）開發的大型語言模型系列。本頁資料來自第二手整理（Simon Willison、Latent Space），多數規格為公司自述或分析師估算，官方原文未讀。

## 核心特色
- **Looped 架構**：Grok 5 據稱是 1.8T 參數的 [[looped-transformer]]（同一組層重複執行、權重共享），100T token 的[[pretraining]]（預訓練）。
- **公開算力細節**：約 22 萬張 GB300 GPU、11 天；機櫃功耗利用率 86%。GPU 數與 FLOPs 部分為分析師估算。
- **第三方評測**：Artificial Analysis 指數 60（比 Grok 4.7 高 25 分，約與 Gemini 4 Neon 持平）；SemiAnalysis GDPx 第 3（詳見 [[benchmark]]）。
- **定價**（報導值）：輸入 $2／輸出 $6 每百萬 token，context 500K。

## 時間軸
- 2027-01-01 — （前日）2026-12-31 **Grok 5** 申請制早期 beta：公司稱內部工程評測勝過所有公開模型（自報）；AA 指數 60；SemiAnalysis GDPx 29.9%（Claude Opus 5.6 33.7%、GPT-Ada 33.6%、GPT-6.3 Astra 29.3%）；幻覺率 6%。另有 3.6T looped 模型預訓練中（報導）。NYT 報導稱曾蒸餾 Anthropic 模型，有爭議，SemiAnalysis 認為行為輪廓不同（見 [[adversarial-distillation]]）。

> ⚠️ 待確認：架構（1.8T looped）與訓練規模為公司／分析師說法，未獨立驗證；公眾尚不能自由使用。

## 相關頁面
- [[looped-transformer]]、[[benchmark]]、[[adversarial-distillation]]、[[river]]、[[updates/2026-12]]

## 來源
- raw/processed/2027-01/2026-12-31-grok-5.md
- https://simonwillison.net/2026/Dec/31/grok-5-river-1/
- https://latent.space/p/ainews-grok-5/
