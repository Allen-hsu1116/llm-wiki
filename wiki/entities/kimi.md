---
title: Kimi（Moonshot AI）
type: entity
tags: [model, open-weights, moonshot, kimi]
prerequisites: [open-weights, llm-agent]
sources: [raw/processed/2026-12/2026-12-31-qwen-image-3-5-audio-4.md, raw/processed/2026-12/2026-12-31-raschka-state-of-llms-2026.md, raw/processed/2026-12/2026-12-22-kimi-k3-2-flash.md, raw/processed/2026-12/2026-12-21-openai-voyager-gpt-ada.md, raw/processed/2026-12/2026-12-19-raschka-roundup-looped-qwen4.md, raw/processed/2026-12/2026-12-12-search-engine-bench.md, raw/processed/2026-12/2026-12-09-aisi-kimi-k3-1-cyber-ranges.md, raw/processed/2026-12/2026-12-09-harnesstax-coding-agent-harness.md, https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges]
updated: 2026-12-31
---

# Kimi（Moonshot AI）

## 是什麼
Kimi 是中國公司 Moonshot AI（月之暗面）的大型語言模型系列，近代版本以[[open-weights]]（公開權重，可自行下載執行）釋出，主打 agent 與程式任務。本 wiki 目前只有零散記錄，資料不足處待補。

## 核心特色
- 開放權重但能力接近封閉前沿：英國 AISI 的測試顯示 Kimi K3.1 Pro 在資安攻擊模擬上與封閉的 [[claude-models]] Mythos 5 相當（見 [[safety-evaluations]]）。
- 被 vLLM v0.35.0 列為新支援模型（[[vllm]]）；Artificial Analysis 指數中被 [[ergo]] 頁面稱為最高的開放權重模型之一。
- 學術研究常拿 Kimi K3 當「開放權重」代表，與 Claude、GPT 對照（如 HarnessTax，見 [[agent-harness]]）。

## 時間軸
- 2026-12-31 — Raschka 年度回顧以 Kimi K3.1 Pro 作為開放權重最強代表（Progress Index v1 336.8 分），與同分專有模型 Claude Fable 5.1 相差約 113 天（見 [[open-weights]]）。
- 2026-12-30 — Latent Space 彙整：Kimi K3.2 Flash 為 335B 參數開放權重，Modal 首發託管；Modal 自報在 APEX-Agents 勝 Claude Opus 5.5 且每任務成本為 K3.1 Pro 的三分之一；某公司 CI 審查比較中 Terminal-Bench 60.6 vs Sonnet 5.6 的 67.9，但每次審查 $0.036 vs $0.25（第三方自報）。另推出 Life Science Plugin（20 項科學技能）。
- 2026-12-22 — 發表 **Kimi K3.2 Flash**（系列首個 Flash 檔）：1M token 上下文、圖片／影片輸入；API 每百萬 token 輸入 $0.30／輸出 $1.20／快取輸入 $0.006；官方承認 K3.1 Pro 在難任務仍較強，並列出過度解釋、Max 檔想太多、越界探索檔案等限制；API 與開放權重「即將提供」（無日期）。架構與參數未公開。
- 2026-12-21 — OpenAI 以 GPT-Ada 最佳化 Kimi K3.1-Pro 的 GB300 NVL72／MI355X 推理程式，自報（SemiAnalysis 驗證）1 億美元硬體預算最低可降至 2,800 萬（見 [[gpt]]）。
- 2026-12-19 — Raschka 比較：Intelligence Index Kimi K3.1 Pro 46.6 vs DeepSeek V4.1 Flash 1214 的 40.6；每任務成本 $3.68 vs $0.86，但 Kimi 輸出約 72k token、DeepSeek 約 208k；Coding Agent Index（原生 harness）兩者約 49（部落格轉述，見 [[deepseek]]）。
- 2026-12-14 — DeepSeek-V4.1-Flash-1214 模型卡的對照表：Kimi K3.1 Pro Terminal-Bench 4.1 68.2（高於 DeepSeek 61.1）；Interconnects 指 Kimi 大模型採用較慢（[[deepseek]]）。
- 2026-12-10 — Search-Engine Bench：Kimi K3.1 Pro 26.6、Kimi K3 25.4（開放權重第 2、3）；K3 在「模型訓練」類任務 41.9，高於 Fable 5.2 的 39.0（論文自報）。見 [[benchmark]]。
- 2026-12-08 — AISI 發布：Kimi K3.1 Pro（2026-10 發布、11 月釋出權重）在 Doing Life 資安 range 3/10 次完整攻破（Mythos 5 為 2/10）；最難的 Zero Energy 兩者皆未攻破；不拒絕資安任務，成功 run 平均 API 費用約 $42。AISI 認為封閉模型與開放權重的差距約 4.5 個月，落在先前估計的 4–7 個月內。
- 2026-12-08 — vLLM v0.35.0 新增支援 Kimi K3.1 Pro。

## 相關頁面
- [[open-weights]]、[[safety-evaluations]]、[[claude-models]]、[[vllm]]、[[ergo]]、[[updates/2026-12]]

## 來源
- raw/processed/2026-12/2026-12-09-aisi-kimi-k3-1-cyber-ranges.md
- https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges
