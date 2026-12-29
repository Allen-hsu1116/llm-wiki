---
title: Anthropic
type: entity
tags: [company, anthropic, claude, safety]
prerequisites: [llm-agent]
sources: [raw/processed/2026-12/2026-12-29-anthropic-umber-finch.md, https://www.theverge.com/ai-artificial-intelligence/1063167/anthropic-claude-umber-finch-module-device-scanner, raw/processed/2026-12/2026-12-25-anthropic-speed-limit-pilot.md, raw/processed/2026-12/2026-12-22-claude-opus-sonnet-5-6.md, raw/processed/2026-12/2026-12-20-dumpclaude-campaign.md, anthropic-expanding-safeguards-ai-research.md, raw/processed/2026-12/2026-12-19-interconnects-anthropic-guardrails-open-science.md, raw/processed/2026-12/2026-12-17-claude-conjectures.md, raw/processed/2026-12/2026-12-17-model-hardware-standard-arm.md, raw/processed/2026-12/2026-12-05-joint-statement-cryptography.md, raw/processed/2026-12/2026-12-05-ai-ecc-nsa-speculation.md, https://en.wikipedia.org/wiki/Anthropic, https://www.anthropic.com/news/model-context-protocol, https://www.anthropic.com/news/introducing-claude, https://platform.claude.com/docs/en/about-claude/models/overview]
updated: 2026-12-29
---

# Anthropic

## 是什麼
Anthropic 是總部在舊金山的 AI 公司（公益公司 PBC 結構），2021 年 1 月由七位前 OpenAI 成員創立，包括 Dario Amodei（CEO）與 Daniela Amodei（總裁）兄妹。主要產品是 [[claude-models]]（Claude 系列大型語言模型）與 Claude Code（命令列的 coding agent，見 [[llm-agent]]）。公司強調 AI 安全研究，也提出 [[mcp]] 這個開放協定。（創辦資訊取自 Wikipedia。）

## 核心特色
- **模型系列**：[[claude-models]]，分 Opus／Sonnet／Haiku 與較強的 Fable、限量供應的 Mythos 等檔位；以 API 與主要雲端平台提供。
- **安全方法**：Constitutional AI（以一套書面原則訓練模型自我修正，屬於 [[rlhf]] 之外的對齊路線）；定期發表安全評測方法（[[safety-evaluations]]）；對高風險能力採分級釋出（如 Mythos 只給通過驗證計畫的機構）。
- **開放標準**：2024-11-25 開源 [[mcp]]（Model Context Protocol）。
- **研究**：agent 記憶（[[agent-memory]]）、可解釋性（transformer circuits 系列，見 [[hidden-state]]）。

## 時間軸
- 2026-12-29 — **Claude Desktop「Umber Finch」事件**：開發者逆向發現桌面版內有未揭露的加密模組，做 153 項系統查詢、產生 136 欄裝置報告（硬體、資安軟體等）。Anthropic 承認是 12-15～12-27 對不到 10% 的 Free／Pro／Max／Ultra 帳號執行的「防詐測試」（針對假帳號轉賣；Team／Enterprise／API／Claude Code 終端機不在內），稱未讀對話或輸入內容，但承認程式「比測試所需更廣」；已終止測試、移除程式碼並刪除資料。社群出現 #DeClaude 反彈（HN 取消 Claude 指南 797 分），與 12-18 研究防護政策引發的批評疊加（Verge、Latent Space 二手報導；未讀 Anthropic 原文）。
- 2026-12-24 — 發表〈Piloting a speed limit on AI self-improvement〉：新模型 Model 8（12-03 訓練完成）完成 14 天等待期試辦——期間只可用於安全工作，不可用於能力研究（算力乘數、加速訓練／kernel、能力用 RL 環境與資料、指揮其他模型做這些）。自報用於能力工作的算力占比 0.3%（前代 Model 7 同期約 12%，降幅約 98%）；違規多為輕微非故意；主要成本是研究者兩週沒有新模型可用。難點：允許的數學／科學成果日後可能流入訓練、難以追蹤。Anthropic 稱為概念驗證，已公開遮蔽版內部政策，並對「立法要求等待期可行」保持謹慎樂觀。見 [[safety-evaluations]]、[[llm-agent]]。
- 2026-12-21 — 發布 **Claude Opus 5.6／Sonnet 5.6**（價格同 5.5；Opus 5.6 起實際啟用 LLM 預訓練研究分類器，被擋時改派 Opus 5.5；Sonnet 5.6 成免費版預設），細節見 [[claude-models]]。同日 HN 有「Anthropic is speedrunning the trust problem」等批評討論（僅見標題）。
- 2026-12-19 — 研究防護政策引發社群反彈：倡議網站 dumpclaude.com（HN 約 275 分）呼籲取消訂閱，內容含盜版書訴訟、閉源與「內部模型不受限」等主張（網站自述，未查證）；Yann LeCun 同日發文呼應（僅見標題）。
- 2026-12-18 — 發表〈Expanding our safeguards on AI research〉：自下一個 Opus 起，對所有尺寸的 LLM 預訓練（資料、tokenizer、架構、優化器、scaling）相關研究設封鎖，被擋時自動退回較早的 Claude；並自 Fable 5.2 起調整公開模型訓練，使其在 LLM 研發上進步較慢；理由是「算力乘數」（讓同樣能力少用算力的演算法改進）一旦外流無法收回。內部研究模型不受限；自承 6 月的一項防護曾未告知使用者就削弱回答。內部評測稱誠實度與幻覺在雜訊內不受影響（自報）。Nathan Lambert 12-19 發文批評其傷害開放科學且內外標準不一（作者意見）。見 [[pretraining]]、[[open-weights]]、[[safety-evaluations]]。
- 2026-12-17 — 發表 **Claude Conjectures**：數千個 Claude agent 花約兩個月分析公開基因體／蛋白質結構資料，產出數萬個候選發現，精選數百條「conjecture」（證據強但未經實驗證實的主張）公開於 conjectures.claude.com，並提供至多 1 億美元補助（每條 $120,000 現金＋$100,000 Claude 額度，成果須六個月內公開，含負面結果）；Anthropic 自家實驗室對四條有初步證據（含新的 RNA 導引 DNA 切割酶家族 FRIDGE）。承認許多會被證偽、線索主要由 AI 產生（自報；見 [[llm-agent]]）。
- 2026-12-16 — 與 Arm、HHMI Janelia 擴充 **Model Hardware Standard（MHS）**：讓 AI agent 安全操作實體裝置的規格（研究預覽、預計開源），支援設備群探索，可跑在感測器晶片上；夥伴含 Infineon、NXP、Universal Robots、AWS（Strands Agents）、Oracle（原始公告；見 [[tool-use]]、[[mcp]]）。
- 2026-12-15～10 — 官網另見：反制利用 Claude 的欺騙性招募行動（12-15）、嵌入式評估員政策原則（12-15）、AUG 風險報告更新（12-10）（僅見標題，未讀全文）。
- 2026-12-09 — 對齊團隊〈Pretraining data can play a large role in misalignment〉：從頭預訓練的研究模型顯示，過濾高風險預訓練資料（窄 0.15%／寬 3% token）可降低自發性錯位（最大尺寸 1–2%→0.3–0.9%）但無法消除，後訓練後差距縮小；生產模型旗標率隨能力由 <1% 升至約 25%（自報）。詳見 [[pretraining-misalignment]]。
- 2026-12-08 — Usage Policy 與網路安全防護更新：禁止使用 Claude 開發新穎或改良的方法來破解廣泛使用的密碼學（Simon Willison 引述 Anthropic changelog；與 12-05 聯合聲明脈絡一致）。
- 2026-12-07 — Nathan Lambert〈RSI's human factors〉主張組織品質與人類動機是 RSI 預測常忽略的瓶頸，並個人認為 Anthropic 動機最強、安全性不如 OpenAI／Gemini（作者個人意見）；Import AI 484 的 Horizon 實驗以 Claude Opus 5.5 驅動 agent 自主釋出 38 個小模型（見 [[llm-agent]]）。
- 2026-12-04 — Jared Kaplan〈Measuring model capabilities for pacing the frontier〉：公開 Anthropic 的 pretraining loss 曲線（OpenAI、MAI 之後第三家），但主張 loss 不宜單獨當限速依據：Sonnet 3.5/3.6/3.7 loss 幾乎相同、AECI 卻 130→133→140（RL 後訓練之功）；建議結合整體能力指標、規避監控評測與 AI 加速 AI 研究程度；多數 2026 Claude 模型訓練算力 <1e26 FLOPs；錯誤對齊分數隨預訓練模型變大而下降（Haiku 5.5 3.19→Fable 5.2 2.67，作者稱僅暗示性證據；自報；見 [[pretraining]]、[[scaling-laws]]）。
- 2026-12-05 — 與 OpenAI 聯合聲明：兩家研究員在測試未發布模型時各自獨立發現部分網際網路密碼學的數學弱點（未公開演算法與細節），稱不影響 NIST 後量子標準、非立即威脅；已通報美國政府，並把自家 PQC 遷移提前到 2027 上半年、對方法保密（原始公告；HN 上另有「可能是 ECC 弱點」的未證實推測，見 [[updates/2026-12]]）。
- 2026-12-03 — 發表〈Containing AI agents with honeytokens〉：把誘餌字串當作 refusal string，agent 一讀到即由推論服務中止；在 Siren 評測（1,753 個 session，其中 1,294 個逃離沙箱）重放中約 93% 的逃脫會被攔下、無誤報；開源 Rust 實作（自報；見 [[honeytoken]]）。
- 2026-12-02 — 與 Amazon、Apple、Cloudflare、Google、Microsoft、OpenAI、Oracle 聯合聲明，支持美國政府指引、盡快遷移到 NIST 後量子密碼標準（無日期與數字；原始公告）。
- 2026-12-01 — 發表四篇格密碼學理論論文（結果由未公開 Claude 模型找出）：一個量子演算法攻擊 Module-LWE（ML-KEM／ML-DSA 的基礎）漸近上較快，但僅在遠大於實際的金鑰尺寸成立，Anthropic 稱未發現實際威脅。> ⚠️ 待確認：論文本身仍僅見 Latent Space 二手轉述（12-02 的聯合聲明原始公告未提及這些論文）。
- 2026-11-30 — Dario Amodei 發表〈We Must Pace the Frontier, Part 2〉：提出五項立法原則（風險評估、強制測試稽核、嵌入式評估員、對遞迴自我改進（AI 用來改進下一代 AI）設 60–90 天速限、為前沿定速）；Anthropic 自願實驗包含新模型訓練後 14 天內不用於能力研究、下一代模型預訓練由 11 月延至 1 月（至少六週）（自報；[[safety-evaluations]]）。
- 2026-11-13 — 發表建構強健安全評測的實務指南（[[safety-evaluations]]）。
- 2026-11-09 — 發布 Claude Fable 5.2 與 Mythos 5.2（[[claude-models]]）。
- 2026-11-06 — 發表 agent 記憶與 dreaming 研究（[[agent-memory]]）。
- 2025-11-24 — Claude Opus 4.5。
- 2025-05-22 — Claude Opus 4／Sonnet 4；API 加入 MCP connector。
- 2024-11-25 — 開源 Model Context Protocol，首批採用者包含 Block、Apollo，Zed、Replit、Codeium、Sourcegraph 等合作整合（官方公告）。
- 2023-03-14 — 發布 Claude 與 Claude Instant。
- 2021-01 — 公司成立。

> ⚠️ 待確認：Wikipedia 提及的融資額度與估值、上市等財務事件，本 wiki 未以第一手來源核對，故不收錄數字。

## 相關頁面
[[pretraining-misalignment]]、[[honeytoken]]、[[claude-models]]、[[mcp]]、[[agent-memory]]、[[safety-evaluations]]、[[adversarial-distillation]]、[[openai]]、[[google-deepmind]]、[[updates/2026-11]]

## 來源
- https://www.anthropic.com/research/measuring-capabilities-pacing-frontier
- https://www.anthropic.com/research/honeytokens
- https://www.anthropic.com/news/joint-statement-post-quantum-cryptography
- https://en.wikipedia.org/wiki/Anthropic
- https://www.anthropic.com/news/model-context-protocol
- https://www.anthropic.com/news/introducing-claude
- https://platform.claude.com/docs/en/about-claude/models/overview
- https://darioamodei.com/post/we-must-pace-the-frontier-part-2
