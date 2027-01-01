---
title: 開放權重 (Open Weights)
type: concept
tags: [licensing, ecosystem, open-source]
prerequisites: [parameters, pretraining]
sources: [raw/processed/2026-12/2026-12-31-raschka-state-of-llms-2026.md, raw/processed/2026-12/2026-12-28-deepseek-engineer-year-review.md, raw/processed/2026-12/2026-12-21-commontraces.md, raw/processed/2026-12/2026-12-19-raschka-roundup-looped-qwen4.md, raw/processed/2026-12/2026-12-19-meta-muse-glimmer-1-5.md, raw/processed/2026-12/2026-12-19-interconnects-anthropic-guardrails-open-science.md, raw/processed/2026-12/2026-12-15-interconnects-hf-downloads.md, raw/processed/2026-12/2026-12-12-trace-act-open-weights.md, https://opensource.org/ai/open-source-ai-definition, https://arxiv.org/abs/2302.13971, https://arxiv.org/abs/2307.09288, https://ai.meta.com/llama/license/, https://huggingface.co/deepseek-ai/DeepSeek-R1, https://huggingface.co/Qwen/Qwen2.5-7B-Instruct, https://arxiv.org/abs/2508.06471]
updated: 2027-01-01
---

# 開放權重 (Open Weights)

> 先備知識：[[parameters]]、[[pretraining]]

## 一句話說明
開放權重指模型訓練好的 [[parameters]]（權重檔）可以公開下載、自己執行，但訓練資料與完整訓練程式不一定公開，授權條款也不一定等同開源。

## 為什麼需要它（它解決什麼問題）
閉源模型（如透過 API 才能用的 GPT、Claude，見 [[gpt]]、[[claude-models]]）你只能「呼叫」，看不到內部、也不能改。開放權重讓你能：
- 在自己的機器或內網執行（隱私、合規、離線）；
- 做 [[fine-tuning]]、[[quantization]]、[[distillation]]；
- 研究模型內部行為與安全性；
- 避免被單一供應商綁定或漲價。

程式類比：閉源 = SaaS（只有 API）；開放權重 = 拿到編譯好的二進位檔，可以執行、可以 patch，但看不到原始碼與建置流程；真正開源 = 連原始碼與建置腳本都有。

## 怎麼運作
一個模型要被「重現」大致需要四樣東西：

| 項目 | 閉源 | 開放權重 | 完全開源 |
|---|---|---|---|
| 權重檔 | 無 | 有 | 有 |
| 推論程式碼 | 無 | 通常有 | 有 |
| 訓練資料與訓練程式 | 無 | 通常沒有 | 有 |
| 授權 | 服務條款 | 自訂或寬鬆授權 | OSI 認可授權 |

因為權重是模型的「成品」，拿到它就能跑 [[inference]]（用 [[llama-cpp]]、[[vllm]]、[[transformers-library]] 等），但無法完整重現訓練，也看不出資料裡有什麼。

### 授權差異
開放權重的授權光譜很寬，使用前務必讀條款：
- **寬鬆授權（Apache 2.0、MIT）**：可商用、可改、可再散布。例如 DeepSeek-R1 的模型權重採 MIT 授權（2025-01）；Mixtral 採 Apache 2.0；許多 Qwen 模型也採 Apache 2.0（不同尺寸不同，需逐一確認）。
- **社群授權（如 Llama License）**：Llama 2（2023-07）允許商用，但有附加限制，例如月活躍用戶超過 7 億的公司須另申請授權，並有可接受使用政策的限制。
- **非商用或研究用授權**：如最初的 LLaMA（2023-02）僅供研究；2026-11 transformers v5.24.0 新增的 Lara Mini 為非商用授權（raw 筆記）。
> ⚠️ 待確認：Llama 2 授權的 7 億月活門檻細節與後續 Llama 版本條款是否變動，請以官方授權頁為準（本輪未能核對授權全文，保留）。

### 與「開源 AI」的差別
開源促進會（OSI）的 Open Source AI Definition（v1.0）要求使用者擁有四項自由：為任何目的使用、研究與檢視、修改、分享（含修改版）；並要求提供修改所需的「偏好形式」，即三類組件：**資料資訊**（足以讓有能力的人建出實質等價的系統）、**完整的訓練與執行原始碼**、**模型參數**。只釋出權重不符合這個定義，因此多數「開放權重」模型嚴格說並不是開源 AI，用「open-weights」比較精確。（來源：OSI 官方頁面，已對照。）

## 優點與代價
- 優點：可自架、可客製、可審查、社群生態（量化版、微調版、工具）繁榮。
- 代價：
  - 自己負責硬體、部署與安全（[[safety-evaluations]]）；廠商無法在發布後收回或加防護。
  - 權重一旦公開就難以撤回，濫用風險是持續爭議。
  - 授權複雜，容易誤用。
  - 前沿能力通常仍領先於開放模型（但差距隨時間變化）。

## 與相似方法的比較
- **閉源 API**：能力常最強、免維運，但黑盒、按量計費。
- **完全開源**：可重現，但很少見（需公開資料）。
- 「權重待公開」：廠商有時先以 API 發表、之後再釋出權重，或始終不釋出。

## 實例
- 2026-12-31 — River-1-Base（2.66T MoE、1M context）開放權重，授權要求衍生模型名稱含 "River"；自報在程式與數學基礎基準勝 DeepSeek-V4-Pro-Base → [[river]]
- 2026-12-31 — Raschka 年度回顧：2026 年共 98 個主要開放權重發布（12 月最多）；以 Artificial Analysis Progress Index 計，Kimi K3.1 Pro 對應的專有模型是 9/1 的 Claude Fable 5.1，落差約 113 天，DeepSeek V4.1 Flash 1214 約 152 天；兩者 Coding Agent Index 同為 49，但每任務成本 $0.43 vs $2.94。他估計落差維持 3–6 個月，並猜測實驗室內部模型領先公開版 6–9 個月（純猜測；見 [[kimi]]、[[deepseek]]）。
- 2026-12-28 — DeepSeek 一位 kernel 工程師的年終文章主張開源路線較能把 AI 進步轉為一般人的生活改善，並批評少數封閉公司壟斷最先進模型的風險（個人觀點，見 [[deepseek]]）。
- 2026-12-22 — Epoch AI 以 ECI 估算：<40B 的最佳開放模型平均晚前沿約 11.2 個月（90% CI 9.8–12.2），但落後逐年拉大（6.3→16.2 個月）；agentic coding／STEM 只差約 5–7 個月，離線事實記憶（SimpleQA Verified）差約 28 個月，主要取決於參數量。48GB MacBook Pro 上 Muse Glimmer 1.5、Inkling 2 Mini、Qwen4-35B-A3B 皆能在一小時內跑完 coding agent 任務（Epoch 自測；見 [[meta-muse]]、[[qwen]]、[[quantization]]）。
- 2026-12-21 — commontraces：眾包真實 coding agent 軌跡（CC0），目標是補上開放權重社群缺少的真實使用資料（見 [[llm-agent]]）。
- 2026-12-19 — Raschka 以 Artificial Analysis Progress Index 量測開放權重落後專有模型的天數：Llama 3.1 405B 71 天、DeepSeek-R1 130、Kimi K3 95、Amazon Ergo 175；至 12-16 最佳開放模型落後 106 天，中美領先者約差三個月（見 [[qwen]]、[[kimi]]、[[deepseek]]）。同日 Lambert 批評 Anthropic 的 AI 研究封鎖會傷害開放科學（作者意見，見 [[anthropic]]）。
- 2026-12-18 — Meta Muse Glimmer 1.5：30B dense、Apache 2.0 的多模態 agent 模型，可在本機 GPU／Mac 執行（自報基準，見 [[meta-muse]]）。
- 2026-12-17 — Mistral 5 Nano／Flash 以修改版 MIT「Mistral Ecosystem Open-Weight 5」釋出權重：一般免費、對高營收公司與模型代管商有限制；Flash 輸出 $0.60／百萬 token（自報；見 [[mistral]]）。
- 2026-12-15 — Nathan Lambert 指出 Hugging Face 下載數不再可靠：vLLM（8/10）、Transformers（9/30）、Diffusers v0.41.0 起，命中本機快取的載入不再計數，他追蹤的約 1,900 個核心模型下載量自 7 月起大幅下滑，但 GGUF／MLX 等本機格式採用度今年快速上升；結論是開放模型使用仍在成長、下載放緩主要是量測變更（付費文，僅讀前段；[[quantization]]、[[transformers-library]]、[[vllm]]）。
- 2026-12-14 — DeepSeek-V4.1-Flash-1214（MIT）：參數量據報約 550B 的 MoE；以平行工具呼叫縮短 agent 任務耗時，自報 Terminal-Bench 4.1 61.1，科學／數學仍落後封閉模型（[[deepseek]]）。
- 2026-12-09～11 — 美國國會 TRACE Act（Gottheimer、Moolenaar）與 SAFE AI Act 討論稿：前者要求平台對下載特定（外國實體相關或超過規模門檻）權重者驗證身分、罰款平台最高 5 萬／使用者 1 萬美元；後者擬在 CAISI 發出調查結果函後禁止權重釋出，並把量化、蒸餾、微調視同前沿模型。門檻以總參數計，4-bit 量化或 MoE 只啟用 3B 皆不降低（例：[[qwen]] Qwen4-35B-A3B）。兩案尚非法律，許多細節來自社群轉述、立場爭議大（Latent Space 彙整）。
- 2026-12-04 — Qwen4-35B-A3B（35B／3B active，Apache-2.0，1M context）釋出，當日 transformers、llama.cpp、vLLM 皆支援（[[qwen]]）。
- 2026-12-03 — MiniMax-M4（2.74T MoE）宣布「即將」釋出權重，授權未載明（[[minimax]]）；Mistral 預計 2027-01 釋出 Crashtral 開放權重（[[mistral]]）。
- 2026-12-01 — Amazon Ergo：首個 Amazon 開放權重模型，商用允許但 MaaS 超過 2,000 萬美元營收需另簽（[[ergo]]）。
- 2023-02：Meta 發表 LLaMA（7B–65B），權重以研究授權提供給申請者，隨後外流，引爆社群微調與 [[llama-cpp]] 等本機推論專案（LLaMA 論文）。
- 2023-07：Llama 2 開放並允許商用（有條件）。
- 2025-01：DeepSeek-R1（[[reasoning-models]]）以 MIT 授權釋出權重與蒸餾版小模型。
- Alibaba 的 Qwen 系列提供大量尺寸，多為 Apache 2.0 開放權重（以各模型卡為準）。
- 2025-08：Z.ai 發表 GLM-4.5 系列，含開放權重版本（GLM-4.5 技術報告）。
- 2026-11-23：Z.ai GLM-5.4（首個 looped transformer）**權重尚未公開**（raw 筆記，見 [[glm]]、[[looped-transformer]]）。後續是否公開待觀察。
- 2026-11-21：Omnilingual ASR、Lara Mini 等開放模型被納入 transformers v5.24.0（[[transformers-library]]）。
- 2026-11-26：Hugging Face 上發現惡意 GGUF 模型（chat template 毒化、檔尾夾帶木馬），提醒下載開放權重檔本身也有供應鏈風險（見 [[prompt-injection]]、[[llama-cpp]]）。
- 2026-11-29：**TrojanMaxxing**（arXiv:2611.27425）示範另一種供應鏈風險：攻擊者下載開放權重的視覺語言模型（能讀圖的 LLM），讓 LLM agent（Claude Opus 5.5、Mythos 5.2）不經訓練、直接讀懂並修改權重植入圖像觸發後門——5 個模型中內容審核類成功率 93–100%、OCR 類 78–100%，只改動 0.0003%–0.023% 的權重，成本約 $9–30，乾淨輸入表現幾乎不變。4／8-bit [[quantization]] 不能可靠消除後門；反過來，讓 agent 唯讀審查權重可抓出所有被改的模型且無誤報。（論文自報，僅測 5 個小模型。）
- 2026-11：一篇 HN 熱門個人文章主張商用 agent 最終服務開發公司而非使用者，故傾向在自家伺服器跑本地開放權重模型；屬個人觀點與單一軼事，未經實測。
- 2026-12-08 英國 AISI：Kimi K3.1 Pro 在資安 range 與封閉的 Claude Mythos 5 相當，開放權重落後封閉前沿約 4.5 個月，不拒絕任務 → [[kimi]]、[[safety-evaluations]]。

## 相關頁面
[[parameters]]、[[fine-tuning]]、[[quantization]]、[[distillation]]、[[inference]]、[[llama-cpp]]、[[vllm]]、[[glm]]、[[claude-models]]、[[gpt]]

## 來源
- raw/processed/2026-12/2026-12-26-epoch-laptop-open-models.md
- https://epoch.ai/data-insights/laptop-open-models-eci-gap
- https://opensource.org/ai/open-source-ai-definition （OSI Open Source AI Definition 1.0）
- https://arxiv.org/abs/2302.13971
- https://arxiv.org/abs/2307.09288
- https://ai.meta.com/llama/license/
- https://huggingface.co/deepseek-ai/DeepSeek-R1
- https://huggingface.co/Qwen/Qwen2.5-7B-Instruct
- https://arxiv.org/abs/2508.06471
- raw/processed/2026-11/2026-11-28-glm-5-4.md
- raw/processed/2026-11/2026-11-28-transformers-v5-24-0.md
- https://michaelharley.net/posts/2026/11/01/llm-agents-work-for-their-parent-companies-not-for-you/
- https://malspark.com/blog/malicious-gguf-models-hugging-face/
