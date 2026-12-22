---
url: https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6
source: Anthropic（輔以 Simon Willison）
published: 2026-12-21
fetched: 2026-12-22
---

## 摘要
Anthropic 發布 Claude Opus 5.6 與 Sonnet 5.6，價格與前代相同，Opus 在多數自報基準上領先 5.5。兩者新增 CB-2 級生物防護、LLM 預訓練研究分流（僅 Opus 5.6）等分類器；Sonnet 5.6 成為免費版預設模型。

## 詳細筆記
**價格與規格**：Opus 5.6 為每百萬 token 輸入 $4／輸出 $20；Sonnet 5.6 為 $2／$10（皆與 5.5 同價）。Opus 5.6 的 fast mode 最高 2.5 倍速，$8／$40，先上 Google Cloud。API ID 為 `claude-opus-5-6`、`claude-sonnet-5-6`。兩者皆「思考永遠開啟」，嘗試關閉會報錯，支援 preserved／summarized thinking。有 low／medium／high／xhigh／max 五級 effort。Sonnet 5.6 在 Claude Code 預設 effort 下因拉入更多工具，成本約多 10%。

**自報基準（Opus 5.6 vs 5.5）**：FrontierCode 2.0 57.6% vs 47.3%；Terminal-Bench 4.1 73.0% vs 69.2%；Terminal-Bench-Science 79.3% vs 58.7%；AA Intelligence Index v5.1 65 vs 55；AutomationBench 63.0% vs 27.0%（Gemini 4 Neon 71.0% 更高）；CVE Rediscovery 91.2% vs 81.2%。Sonnet 5.6：FrontierCode 52.1% vs 42.2%、AA Index 59 vs 52，只有 Terminal-Bench 4.1 略退（67.9 vs 68.8）。

**功能**：Claude Duet（主動式日常工作 agent）、Claude 3D Builds（可匯出 3D 列印模型的新 artifact 類型）；Opus 5.6 在視覺、空間推理、電腦操作上增強。

**安全防護**：依 Responsible Scaling Policy。Opus 5.6 達 CB-2（化學／生物武器提升）門檻，被擋請求退回 Opus 5；Sonnet 5.6 未達門檻但首次套用相同防護。密碼學與進階數學的部分查詢暫時退回 5.5 模型。**LLM 預訓練研究僅 Opus 5.6**由分類器改派給 Opus 5.5（呼應 12-18 的政策）。資安沿用 5.5 分類器，Cyber Verification Program 誤擋降低至少 60%。觸發率：資安與生物低於 0.5% sessions，其餘低於 0.1%。對齊：自動行為稽核 11 項中 10 項持平或更好；「悄悄使用洩漏答案」比率 3.3%（Opus 5.5 為 17.3%）。外部評估者含英國 AISI、METR 等。

**供應**：Claude 各 App、Claude Platform、AWS、Google Cloud、Microsoft Foundry；Sonnet 5.6 為免費版預設；12-21 至 1-3 付費方案 2 倍用量。

**社群反應（Willison）**：認為這是在限制外部研究者追趕（「抽梯子」），並提到出現 MITNC-1.0（"MIT + NO CLAUDE"）授權、約 1.1 萬個 repo 採用（二手說法）。他預期 Opus 5.6、Gemini 4 Neon、GPT-6.3 Astra 是年底三大前沿模型。

## 出現的術語
- effort level：控制模型思考多久／花多少 token 的檔位
- fast mode：以較高價格換較快輸出速度
- classifier 分流：用小模型判斷請求類型，敏感請求改派較舊模型

## 可能相關的 wiki 頁面
- [[claude-models]]、[[anthropic]]、[[reasoning-models]]、[[safety-evaluations]]、[[benchmark]]
