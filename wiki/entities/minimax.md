---
title: MiniMax
type: entity
tags: [company, model-family, open-weights, moe]
prerequisites: [mixture-of-experts, open-weights]
sources: [raw/processed/2026-12/2026-12-03-minimax-m4.md, https://github.com/MiniMax-AI/MiniMax-M4]
updated: 2026-12-03
---

# MiniMax

## 是什麼
MiniMax 是開發 MiniMax 系列模型的 AI 公司，以大型開放權重模型聞名。2026-12 公布 MiniMax-M4。（本 wiki 僅有 M4 的來源，公司背景未收錄。）

## 核心特色
- **[[mixture-of-experts]]**：M4 總參數 2.74T、每 token 啟用 66B；1M token 的 [[context-window]]；原生[[multimodal]]（模態細節未載明）。
- **省記憶體設計**：MSA2（Sparse Attention 2）緩解 GPU 記憶體容量限制；MFlashKV 把 [[kv-cache]] 卸載到 SSD，宣稱無延遲代價。
- **訓練**：跨叢集 RL（[[reinforcement-learning]]），領域專家平行訓練後以 MOPD（多老師 on-policy [[distillation]]）合併。
- 宣稱長時程 coding 與 agentic 任務有競爭力，並稱在 Ascend 950DT 上吞吐高於 GB300 上較小的開放模型（皆無數字、自報）。

## 時間軸
- 2026-12-03 — 公布 MiniMax-M4（GitHub；HN 369 分）。權重「即將釋出」，授權、日期、基準分數未載明（[[open-weights]]）。

> ⚠️ 待確認：權重是否實際釋出與授權條款；技術報告數字尚未讀取。

## 相關頁面
[[mixture-of-experts]]、[[open-weights]]、[[ergo]]、[[glm]]、[[updates/2026-12]]

## 來源
- raw/processed/2026-12/2026-12-03-minimax-m4.md
- https://github.com/MiniMax-AI/MiniMax-M4
