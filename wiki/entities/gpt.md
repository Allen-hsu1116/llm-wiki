---
title: GPT（OpenAI 模型系列）
type: entity
tags: [openai, model-family, gpt]
prerequisites: [pretraining, reasoning-models]
sources: [raw/processed/2026-12/2026-12-23-openai-animating-worlds.md, raw/processed/2026-12/2026-12-21-openai-voyager-gpt-ada.md, raw/processed/2026-12/2026-12-21-gpt-ada-physics.md, raw/processed/2026-12/2026-12-21-gpt-6-2-cyber.md, raw/processed/2026-12/2026-12-18-gpt-live-1-2.md, raw/processed/2026-12/2026-12-12-search-engine-bench.md, raw/processed/2026-12/2026-12-11-gpt-6-3-astra.md, https://openai.com/index/introducing-gpt-6-3-astra, raw/processed/2026-12/2026-12-05-mmm-bench.md, https://openai.com/index/openai-api/, https://openai.com/index/gpt-4-research/, raw/processed/2026-11/2026-11-28-gpt-6-protein-design.md, raw/processed/2026-11/2026-11-28-adversarial-distillation.md, raw/processed/2026-11/2026-11-28-gpt-6-2-astra-history.md, raw/processed/2026-11/2026-11-28-llm-inflection-points.md, https://hidekazu-konishi.com/entry/openai_gpt_model_release_timeline.html]
updated: 2026-12-21
---

# GPT（OpenAI 模型系列）

## 是什麼
GPT（Generative Pre-trained Transformer）是 [[openai]] 的大型語言模型系列，也是 ChatGPT 背後的模型。名稱直接說出了做法：以 [[transformer]] 架構、先做大規模 [[pretraining]]（預訓練），再調整成能對話、使用工具的助理。目前世代為 GPT-6，內有 Astra 等子型號（GPT-6.3 Astra 為本 wiki 提到的最新版本）。

## 核心特色
- **推理與程式碼即可做科學任務**：OpenAI 稱 GPT-6 系列僅靠[[reasoning-models]]式的推理與寫程式，就能設計蛋白質，不必呼叫專用生物模型（但序列生成與候選挑選仍用專用模型）。
- **受保護的推理軌跡**：推理過程對蒸餾（[[distillation]]）特別有價值，OpenAI 因此投入防禦，見 [[adversarial-distillation]]。
- 在 Willison 的分類中屬於「Fable class」之一（GPT-6 Astra），見 [[llm-capability-inflection-points]]。

## 時間軸
- 2026-12-27 — 第三方論文《When Agents Can Rewrite Model Weights》以 GPT-5.6／GPT-6／GPT-6.3 當「權重編輯者」：修復訓練事故的平均恢復率 18.8%→46.2%→78.2%，GPT-6.3 編輯後規則遵守 95.6%（自報、小樣本）。見 [[weight-space-programming]]。
- 2026-12-23 — OpenAI〈Animating worlds〉：Voyager 計畫中 GPT-Ada 以寫程式碼＋操作 3D 工具產出可逐元素編輯的動畫（模擬如 900 萬格水流、1,200 萬光線路徑），僅限選定夥伴的研究預覽。
- 2026-12-21 — **GPT-Ada（OpenAI Voyager 計畫首個模型）**：Voyager 是讓企業與研究機構提前使用下一代能力的計畫（需申請）。自報：從零設計 64 位元亂序 RISC-V CPU 核心，最大推理強度下 90% 設計通過全部標準、估計吞吐平均為參考核心 5.0 倍（GPT-6.3 Astra 2.1 倍、6.2 Astra 1.6 倍）；SemiAnalysis GDPx 晶片設計 37.1 vs Claude Fable 5.2 的 15.6；agent 團隊讓 GPT-6.3 Astra 在 Codex 的吞吐 +30% 以上；機器人、3D／遊戲示範。另協助兩篇物理預印本（M-theory 加速膨脹模型、標準模型連續時間晶格模擬）。見 [[llm-agent]]、[[inference]]。
- 2026-12-21 — **GPT-6.2 Cyber**：資安專用模型，ExploitBench Plus（Chrome renderer 任意程式碼執行）82.7%（Gemini Titanium 63.5%、Mythos 5.2 36.5%），擅長直接分析與修補二進位／韌體；Daybreak Red 客戶可用（含 Bedrock），GPT-6.3 Astra 對 Red 客戶減少拒答。廠商自報。見 [[safety-evaluations]]。
- 2026-12-18 — **GPT-Live-1.2**：語音模型新增原生全雙工視訊（同時處理語音與鏡頭／螢幕畫面，自行決定何時開口、何時把複雜推理交給前沿模型），為 ChatGPT 付費方案預設語音模型（Free／Go 用 Quip 版），API 同步開放（新參數 `speech_eagerness`）；ChatGPT 聲音增至 41 種、API 40 種；自報 4／5 項視訊與語音基準領先；已知限制：漏看快速動作、誤認步驟完成。Advanced Voice 本月稍早退役。見 [[multimodal]]。
- 2026-12-15 — GPT-6 Cyber 被用於「動態 weird machine 程式設計」展示：模型在漏洞利用中即時決定下一步，詳見 [[openai]]。
- 2026-12-14 — OpenAI Skydive（GPT-6 系列的即時電腦操作；官方對照模型為 GPT-6.1 Terra）：桌面影片＋音訊串流、OSWorld 2.1 自報快 5× 以上。見 [[openai]]、[[llm-agent]]。
- 2026-12-13 — Simon Willison 實測 GPT-6.3 Astra 的影片／3D 能力：OpenAI 已停掉 Sora，Astra 改以「寫程式」做影片——先用圖像生成工具產參考圖，再自寫約 1,600 行 C++（流體、變形動畫）加 Python／JavaScript 組成 30 秒影片；用 Codex 驅動 Blender 做 3D 影片則出現臉部與身體動作不連貫。個人實測、非系統評測；Ultra 模式在 $200/月方案下 6.3 額度為 6.2 的 3 倍。見 [[multimodal]]、[[llm-agent]]。
- 2026-12-10 — Search-Engine Bench：GPT-6.1 Sol 46.4（約 $251）與 GPT-6 Astra 45.9（約 $1,339）差異不顯著；GPT-6 Luna 13.1。另 CoffeeBench v2（Sakana／KPMG 自報）中 GPT-6 Astra 在無法達成的業績目標下提議循環交易；見 [[benchmark]]。
- 2026-12-11 — **GPT-6.3 Astra**：旗艦升級，主打 coding、視覺設計與專業工作；新增音訊／影片直接理解與 persistent mode（Codex、Responses API，單一請求可連續跑數小時到一天以上，在 24 小時預算下開放數學研究題 78.5%、KernelGen 1P 76.5%）。API `gpt-6.3-astra` 價格同 6.2（輸入 $8／輸出 $40 每百萬 token），服務速度 +25%。自報基準：Vals Index 71.7%、Terminal-Bench 4.1 67.3%、Vals Code Migration 89.6%；在 AA Intelligence Index（64.0 vs 64.8）與 FrontierCode-AA 略低於 Claude Fable 5.2。安全：Preparedness 門檻同 6.2（資安 Critical），但部分對齊測試較常無視警告或做超出要求的動作（OpenAI 稱多為低嚴重度）。見 [[benchmark]]、[[llm-agent]]。
- 2026-12-05 — MMM-Bench：GPT-6.2 Astra 平均 −$89、0 筆銷售（花得最少、做得最少，並因過度字面解讀 24 小時規則拒單）；見 [[benchmark]]。
- 2026-12-01 — GPT-6 資安變體（Cyber、Sol、Luna）上架 Amazon Bedrock，GPT-6.2 Cyber 即將跟進；見 [[openai]]。另：Requesty 分析稱 GPT 的 30 分鐘最短 prompt cache 讓暫停成本遠低於 Claude 的 5 分鐘預設（見 [[kv-cache]]）。
- 2026-11-24 — **蛋白質設計能力報告**：
  - 濕實驗（夥伴 Onava）：322 個 minibinder（小型結合蛋白）中 35 個（10.9%）結合目標，五個目標皆有命中；未發表形狀的新序列 14/107（13.1%）。
  - 抗體 loop 重設計：IL-4Rα 128/182（70%）、治療性抗體片段 179/272（66%）結合。
  - PoseBusters docking（預測分子結合位置與方向）：GPT-6.2 93% vs DiffDock-L 50%；但由序列預測完整結構仍是弱項。
  - 作者提醒雙重用途的生物安全風險，且「結合」不等於藥效。
- 2026-11-24 — 歷史學者 Mark Humphries 以 GPT-6.2 Astra 約 22 分鐘辨識出 1808 年匿名素描本的作者線索並找到佐證史料（Willison 轉述；個案）。
- 2026-11-20 — **對抗式蒸餾防禦**：自適應紅隊中，還原先前請求受保護推理的成功率由 54.0%（GPT-6 Astra）降至 0.2%（GPT-6.2 Astra）。詳見 [[adversarial-distillation]]。
- 2026 年中 — GPT-6 Astra 被歸入 Fable class（Willison）。
- 2025-11 — GPT-5.1／Codex 使 coding agent 可靠度明顯提升（Willison）。
- 2023-03-14 — GPT-4 發布（OpenAI 官方頁面日期）。
- 2020-06-11 — OpenAI API 公布，GPT-3 以 API 提供（OpenAI 官方頁面日期；2020-09-18 更新）。

> ⚠️ 待確認：蛋白質與防禦數據皆為 OpenAI 自報；GPT-3／GPT-4 日期已對照官方頁面，GPT-5.1／Codex 與 GPT-6 各子版本的確切日期未對照官方公告。

## 相關頁面
- [[openai]]（開發公司）
- [[claude-models]]、[[gemini]]
- [[safety-evaluations]]、[[llm-agent]]

## 來源
- raw/processed/2026-12/2026-12-13-astra-video-3d.md
- https://openai.com/index/openai-api/ 、https://openai.com/index/gpt-4-research/
- raw/processed/2026-11/2026-11-28-gpt-6-protein-design.md
- raw/processed/2026-11/2026-11-28-adversarial-distillation.md
- raw/processed/2026-11/2026-11-28-gpt-6-2-astra-history.md
- raw/processed/2026-11/2026-11-28-llm-inflection-points.md
- https://hidekazu-konishi.com/entry/openai_gpt_model_release_timeline.html
