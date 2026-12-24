---
title: Mistral AI
type: entity
tags: [company, mistral, open-weights, physics-model]
prerequisites: [open-weights, transformer]
sources: [raw/processed/2026-12/2026-12-22-mistral-discovery.md, raw/processed/2026-12/2026-12-17-mistral-5-nano-flash.md, https://mistral.ai/news/mistral-5/, raw/processed/2026-12/2026-12-05-mistral-vibe.md, raw/processed/2026-12/2026-12-03-mistral-crash-dynamics.md, https://mistral.ai/news]
updated: 2026-12-24
---

# Mistral AI

## 是什麼
Mistral AI 是法國的 AI 公司，提供開放權重模型與雲端平台 Mistral Cloud。2026 年起也推出 Forged 系列「物理基礎模型」（以模擬資料預訓練、預測物理現象），以及語音模型 Voxtral。

## 核心特色
- **Forged 系列**：Timestral、Clipstral 與 Crashtral（Mistral Crash Dynamics）。Crashtral 是基於 [[transformer]]（Armadillo 架構）的整車碰撞預測模型：將數百萬節點的有限元素網格壓成數千個 token，4 萬+ 次模擬預訓練，29M／358M／1.5B 三種尺寸，呈現類似 LLM 的 [[scaling-laws]]；數秒出結果（傳統模擬需數小時至 24 小時）；可 [[fine-tuning]]（單張 H200 處理 3,000 萬節點）。
- **Mistral 5**：2026-12 預覽的 Nano／Flash MoE 開放權重模型（見時間軸）。
- **平台**：Mistral Cloud 亦代管他家模型（如 [[glm]]）。
- **語音**：Voxtral Transcribe 3（50+ 語言、即時轉錄與說話者分離）。

## 時間軸
- 2026-12-24 — 黃仁勳訪談把 Mistral 5 Nano／Flash（與 Nemotron 團隊共同預訓練）視為 Nvidia 開放模型聯盟的證據；Nano 模型卡：95.2B 總參數／6.7B 啟動、1M 上下文、單張 H100 可跑、修改版 MIT 授權（年營收逾 10 億美元或提供 MaaS 需另約）。見 [[nvidia]]。
- 2026-12-22 — 成立 **Mistral Discovery** 科學發現團隊（約十餘人）：自報 Mistral 5 Flash／Nano 在 CritPt、RiemannBench 勝 Claude Fable 5.1，IMO 2026 Flash 42/42 成本不到 $1（Claude $51），Nano 在筆電上不到 $3 產出四個 Erdős 問題解；夥伴含 CERN、ASML、Samsung、École Polytechnique。未列授權與定價，數字皆自報。見 [[reasoning-models]]、[[benchmark]]。
- 2026-12-17 — **Mistral 5 預覽版**：Nano（約 95B 總參數／7B 啟用，單張 Hopper GPU 可跑）與 Flash（約 422B／24B 啟用）兩個開放權重 [[mixture-of-experts]]，支援多模態輸入、agent、推理與程式；與 NVIDIA Nemotron 團隊合作預訓練、Mistral 負責後訓練。自報：Artificial Analysis Index Flash 40.4／Nano 35.6；內部 coding 評測 Flash 77%（Large 4 為 60%）；Surge AI 盲測勝 Kimi K3.1 68%、勝 DeepSeek-Flash-4.1-1214 64%。價格每百萬 token：Flash $0.21 入／$0.60 出、Nano $0.105／$0.30。授權為修改版 MIT（Mistral Ecosystem Open-Weight 5，高營收者與代管商受限）；攻擊性資安用途需 KYC。基準多為內部測試、無獨立驗證（見 [[kimi]]、[[deepseek]]）。
- 2026-12-05 — Le Chat 與 coding agent 整併為 **Mistral Vibe**：工作助理＋CLI／VS Code／JetBrains／Zed（ACP）編碼 agent，非同步 agent 可夜間開 PR，100+ 連接器與 MCP，介面使用 Mistral Large 4；Pro $14.99／月、Team $24.99／人／月（官方頁面；見 [[llm-agent]]、[[mcp]]）。
- 2026-12-03 — 發表 Crashtral 早期預覽；開放權重預計 2027-01 上 Hugging Face（[[open-weights]]）；Stellantis 評估中（廠商自報）。
- 2026-12-02 — GLM-5.4 於 Mistral Cloud day-zero 上架（1M context、圖片輸入）；另發表 watermark 技術 Keyrings／TextOrca 與內容真實性工具（僅見標題）。
- 2026-12-01 — Voxtral Transcribe 3 技術深度文（僅見標題與摘要）。

## 相關頁面
[[open-weights]]、[[glm]]、[[z-ai]]、[[scaling-laws]]、[[updates/2026-12]]

## 來源
- raw/processed/2026-12/2026-12-03-mistral-crash-dynamics.md
- https://mistral.ai/news/mistral-crash-dynamics/
- https://mistral.ai/news
