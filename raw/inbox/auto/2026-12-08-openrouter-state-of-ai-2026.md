---
url: https://openrouter.ai/state-of-ai/2026
source: Hacker News
published: 2026-12-08
fetched: 2026-12-08
---

## 摘要
OpenRouter（模型 API 聚合平台）發表 2026 年度使用報告，涵蓋 2025-12 至 2026-11 共 3.13 quadrillion token、2090 億次請求。核心發現：agent 流量已佔 token 的約 79%、開放權重模型佔 token 約 78% 但封閉模型仍拿走近四分之三支出、混合單價下降 84%。數據來自單一平台，代表性有限。

## 詳細筆記
- 規模：token 年增 25 倍、付費支出約 9 倍；2026-11 下旬每週約 250 兆 token。
- agent 主導：由 agent 使用的 API key 佔 11 月 token 約 79%（2025-12 約 19%）；agent 請求平均比人類請求大約 24 倍，且輸入 token 九成以上來自快取讀取（prompt caching）。
- 開放 vs 封閉：開放權重模型約佔 78% token，DeepSeek 居首，中國實驗室佔多數；但封閉模型佔近 75% 支出。Anthropic、OpenAI、Google 在封閉模型支出輪流領先。
- 忠誠度低：多數 token 流向發布不到三個月的模型；早期採用者留存較久，後繼模型出現時常轉換。
- 價格：混合單價下降 84%，主因是 prompt caching、改用較便宜的開放權重模型、流量更偏輸入；降價本身貢獻有限。
- 支出自 10 月初起持平約六週，但 token 持續成長；報告提醒過去類似停滯後曾出現支出急升。
- 市場：供應商由 65 家增至 108 家；10 月底路由改為綜合有效成本、速度、可靠度、品質。付費組織每月平均用 4.6 個模型（1 月為 3.2），多數仍有一個「主力模型」；零資料保留帳戶佔支出逾五分之一。

## 出現的術語
- Prompt caching：重複前綴的輸入被快取，重讀便宜很多。
- Zero Data Retention：供應商承諾不保留請求資料。

## 可能相關的 wiki 頁面
- [[llm-agent]]、[[open-weights]]、[[kv-cache]]
