---
title: GLM（Z.ai 模型系列）
type: entity
tags: [z-ai, model-family, glm, open-weights]
prerequisites: [open-weights, looped-transformer]
sources: [raw/processed/2026-12/2026-12-23-glm-5-4-weights.md, https://huggingface.co/zai-org/GLM-4.5, raw/processed/2026-11/2026-11-28-glm-5-4.md, https://docs.z.ai/guides/llm/glm-4.5, https://simonwillison.net/2025/Jul/28/glm-45/]
updated: 2026-12-23
---

# GLM（Z.ai 模型系列）

## 是什麼
GLM 是 [[z-ai]]（前身為智譜 Zhipu AI）的大型語言模型系列。過去的世代以 [[open-weights]]（公開權重，可下載自行部署）聞名，是開放模型中強調 [[tool-use]] 與 coding 的代表之一。

## 核心特色
- **[[mixture-of-experts]] 架構**：GLM-4.5（2025-07）為 MoE 模型，約 3,550 億 [[parameters]]（Z.ai 文件），並提供「思考模式」與「快速回應模式」。
- **[[looped-transformer]]**：GLM-5.4 是 Z.ai 第一個採此設計的模型：一組權重共享的層重複執行，逐次精煉 [[hidden-state]]，不增加參數即可加深有效深度。

## 時間軸
- 2026-12-23 — **GLM-5.4 權重釋出**於 Hugging Face：754B 參數，模型卡稱為首個旗艦級 Loop Transformer、「智力相當 2T–3T 參數模型」（自述，無 benchmark）；Transformers 內 model type 為 `glm_loop`；授權欄僅標「other」（⚠️ 待確認條款）；可用 vLLM／SGLang／Transformers 部署。
- 2026-12-02 — GLM-5.4 於 Mistral Cloud 上架（day zero），標示 1M-token context、圖片輸入（[[mistral]]）。
- 2026-11-23 — **GLM-5.4**：首個 looped transformer。權重尚未公開，Z.ai 表示完成安全強化後會開源（無時程與授權細節）；目前僅經 Coding Plan 訂閱使用，與 Responses API 相容。來源文中無參數量與正式 [[benchmark]]。
- 2025-07-28 — GLM-4.5 與 GLM-4.5-Air 以公開權重發布。

> GLM-4.5 授權已對照 Hugging Face 官方模型卡：MIT（355B 總參數／32B 活躍；Air 版 106B／12B）。
> ⚠️ 待確認：GLM-5.4 的 loop 設計效益仍缺乏 benchmark 數據。

## 相關頁面
- [[z-ai]]（開發公司）
- [[looped-transformer]]、[[transformers-library]]（同期 looped 模型 Inkling 2 Mini、Dory）
- [[llm-capability-inflection-points]]

## 來源
- https://huggingface.co/zai-org/GLM-4.5 （MIT 授權、355B／32B 活躍）
- raw/processed/2026-11/2026-11-28-glm-5-4.md
- https://docs.z.ai/guides/llm/glm-4.5
- https://simonwillison.net/2025/Jul/28/glm-45/
