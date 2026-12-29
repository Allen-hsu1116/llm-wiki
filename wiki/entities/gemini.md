---
title: Gemini（Google DeepMind 模型系列）
type: entity
tags: [google-deepmind, model-family, gemini]
prerequisites: [llm-agent, multimodal]
sources: [raw/processed/2026-12/2026-12-29-google-gemini-exfiltration.md, https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/, raw/processed/2026-12/2026-12-27-gemini-cryptanalysis-safeguards.md, https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/, raw/processed/2026-12/2026-12-21-gpt-6-2-cyber.md, raw/processed/2026-12/2026-12-18-gemini-helium.md, raw/processed/2026-12/2026-12-16-gemini-live-duplex-1.md, raw/processed/2026-12/2026-12-16-gemini-titanium.md, raw/processed/2026-12/2026-12-15-gemini-decision-2.md, raw/processed/2026-12/2026-12-15-lyria-4.md, raw/processed/2026-12/2026-12-05-mmm-bench.md, raw/processed/2026-11/2026-11-28-gemini-quantum-agents.md, https://deepmind.google/blog/finding-faster-quantum-algorithms-with-agents-and-formal-verification/, https://ai.google.dev/gemini-api/docs/changelog, https://blog.google/intl/en-mena/company-news/technology/gemini-4-argon-our-next-era-of-frontier-intelligence/, https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-carbon-now-available/, https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen/, https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/, https://blog.google/technology/ai/google-gemini-ai/, https://blog.google/technology/ai/google-gemini-next-generation-model-february-2024/, https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-model-thinking-updates-march-2025/]
updated: 2026-12-29
---

# Gemini（Google DeepMind 模型系列）

## 是什麼
Gemini 是 Google（主要由 Google DeepMind 團隊）開發的大型語言模型系列，從一開始就設計成[[multimodal]]（多模態：同一個模型處理文字、圖片、音訊、影片）。透過 Gemini App、Google Cloud／Gemini API 提供。開發者是 [[google-deepmind]]。目前世代為 Gemini 4，以化學元素命名子型號：**Argon**（主力旗艦）、**Carbon**（最強、最貴、用最多 [[token]] 推理）、**Neon**（介於 Carbon 與 Hydrogen 之間）、**Hydrogen**（快速便宜的「日常主力」）。

## 核心特色
- **[[multimodal]] 原生設計**。
- **多 agent 協作 + 形式化驗證**：Gemini 4 的 [[llm-agent]] 團隊能獨立研究、共用筆記本、定期開會，並把結果交給 Lean（一種證明輔助工具，可用程式檢查數學／邏輯證明是否正確，見 [[formal-verification]]）驗證——相當於讓模型的輸出通過「編譯器」檢查，降低 [[hallucination]] 的風險。
- **Gemini 4 分級（官方發布文，基準皆為 Google 自報）**：
  | 子型號 | 定位 | 視窗／輸出 | 價格（每百萬輸入／輸出 token） |
  |---|---|---|---|
  | Hydrogen | 速度與成本，agent 工作流的日常主力 | 1M／最高 1M | $1.50／$7.50 |
  | Neon | 兼顧深度與效率：軟體工程、知識工作、科學 | 1M | $3／$15（快取輸入 $0.15） |
  | Carbon | 最強，最困難的多步驟 coding、除錯、開放式科學研究；會跑較長的驗證迴圈 | 未載明 | 導入價 $2／$10，2026-11-30 後 $4／$20 |
  | Argon | 長時間複雜工作流；多數軟體開發與知識工作的建議選擇 | 輸出上限由 64K 增至 1M | 導入價 $2／$10 |
  共通點：支援可調的「思考層級」（thinking level，Low／Medium／High／XHigh，對應 [[reasoning-models]] 願意花多少推理 token）。
- **對資安防禦者分階段開放**：Argon 與 Carbon 先經 Fairwind Program 提供給受信任的資安防禦者（Carbon 另有「Carbon for cyber」版本），與 Claude 的 Mythos 分級開放思路相近，見 [[claude-models]]。
- 早期世代主打長 [[context-window]] 與 [[mixture-of-experts]] 架構（Gemini 1.5 Pro，2024-02，第三方整理）。

## 時間軸
- 2026-12-29 — **資安事件**：Google 公告 12-24／25 有攻擊者入侵一個託管 Gemini 模型的獨立雲端測試環境，利用員工憑證相關漏洞取得 Gemini 4 Hydrogen 與 Carbon 兩版的程式碼副本。自述已封鎖存取，無竄改、內部人員涉入或客戶／使用者／訓練資料外洩跡象，未見未發表的次世代模型被存取，並與執法單位合作；另提及近來有多起針對各家 AI 公司的存取／蒸餾／外洩企圖（見 [[adversarial-distillation]]）。全為 Google 自報，未說明是否含權重、漏洞細節。
- 2026-12-27 — **密碼分析防護**：Google 更新禁止使用政策，明文禁止用模型降低廣泛使用密碼學的安全性，並在 Gemini Carbon 與 Neon 上開始部署護欄，阻擋破解常用加密、削弱密碼學困難度假設等請求；防禦性資安（移植到後量子密碼）、教學與數學證明仍可用。官方自述，未提供誤拒率（見 [[safety-evaluations]]）。
- 2026-12-21 — OpenAI 的 ExploitBench Plus 比較中，Gemini Titanium 達 63.5%，低於 GPT-6.2 Cyber 的 82.7%、且輸出 token 多 5 倍以上（競爭對手自報，見 [[gpt]]）。
- 2026-12-18 — **Gemini Helium**（Gemini 4 家族中比 Hydrogen 更快更便宜的一檔，主打高頻工作流與並行子 agent，見 [[llm-agent]]）：1M [[context-window]]，$1.50／$7.50（每百萬輸入／輸出 token）；思考層級含預設／medium／xhigh，並恢復 minimal。自報：預設層級智慧與 Hydrogen 最高分相當、輸出 token 少逾 40%；Artificial Analysis Intelligence Index v5.1 xhigh 55（Hydrogen 50）、HLE-Diamond 64.7%（58.8%）、GraphWalks 長上下文 86.8%（58.5%）、Agent Arena 中位時間少 43%、每任務 $1.25 對 $2.42；間接 [[prompt-injection]] 攻擊成功率 1.3%（Hydrogen 3.7%）。為新 Gemini agent 預設模型；Gemini API／AI Studio／Antigravity／Gemini app／Search AI Mode 上線。比較對象幾乎只有 Hydrogen，多為內部或自選基準，未揭露架構與參數。
- 2026-12-16 — **Gemini Live 1／Live Duplex 1**（即時語音＋視訊對話，見 [[multimodal]]）：Live 1 面向量產語音 agent（70+ 語言、2,000+ 聲音，Tau-Bench 3.0 Voice 88.0%，前代 79.2%），驅動 Gemini app Live 更新；Duplex 1 是首個全雙工模型，同時處理使用者影像、使用者音訊與模型語音三條串流，可邊聽邊給應聲、插話（主要英文；Full-Duplex-Bench v1.5 平均 88.4%，Artificial Analysis S2S Index 第 1）。隱式 context caching 對快取輸入折扣 95%，音訊含 SynthID；Google 另提 LiveAV-Bench（全部自報）。
- 2026-12-16 — **Gemini Titanium**（資安防禦專用前沿模型，見 [[safety-evaluations]]）：僅經 Fairwind Beacon 層給經審核的關鍵基礎設施、盟友政府與授權紅隊；定價 $6／$30（每百萬 token）。自報 SEC-bench Pro 92.2%、SRE-Bench 逆向 99.2%，Chromium 驗證漏洞數為同級 5 倍（含 140 個新漏洞），Gray Swan 間接 [[prompt-injection]] 基準 1.0 攻擊成功率 0.0%；多為內部／夥伴自測，未獨立驗證。
- 2026-12-15 — **Gemini Decision 2**（決策模型，見 [[decision-model]]）：輸入文字／圖片／音訊／影片／PDF 加固定問題，一次回傳各選項機率、不生成文字；自報 Artificial Analysis Decision Index 79 分（與榜首並列、較前代 +13）、API 延遲 120–170 ms，價格同 Decision 1（輸入 $0.10／百萬 token、輸出 $0，共用輸入只計費一次），AI Studio 有免費額度；用於 YouTube、Google Shopping，自稱已評分超過 300 億次決策。同日 **Lyria 4** 音樂模型：先產生含段落、BPM、配器、歌詞的時間戳大綱，可用哼唱或分軌當參考、局部重寫、換曲風、保留人聲翻唱，48 kHz，輸出帶 SynthID 浮水印；Flow Music、Gemini API、AI Studio 已開放（自報、無基準；[[multimodal]]）。
- 2026-12-10 — **Gemini Transcribe 1／Transcribe Live 1**（語音轉文字，新命名規則首批）：Live 1 做串流與 8kHz 電話音質（88 語言），Transcribe 1 做最長 8 小時批次、逐字時間戳、15 分鐘內最多 8 位說話者分離（93 語言）；皆支援 1,000 個自訂詞彙。自報 Artificial Analysis 非串流 WER 2.2%（前代 2.6%）、串流 2.6%；於 Gemini API、AI Studio、Gemini app 與 YouTube 自動字幕上線，無價格資訊（[[multimodal]]）。
- 2026-12-08 — **Nano Banana 3**（圖像模型）：點選／塗鴉選取物件只改該物件、圖層拆分並補全被遮區域、hex 色碼與字體控制、透明背景、可編輯 SVG 輸出；原生 1K／2K、可升至 4K／8K；所有圖含 SynthID 與 C2PA 標記。於 Gemini app、Search、Gemini API（付費）、AI Studio、Flow、Adobe／Figma Weave／Comfy 分階段開放（自報、無基準分數；[[multimodal]]）。
- 2026-12-05 — MMM-Bench：Gemini 4 Neon 平均 −$256、1 筆銷售，兩次捏造生日、承諾未提供服務；見 [[benchmark]]。
- 2026-12-01 — DeepMind 的開源 CellGemma（基於 Gemma 4 E4B，非 Gemini 本體）發表，把基因當 token、預測細胞對治療的反應；詳見 [[google-deepmind]]。
- 2026-11-30 — 一份獨立預印本稱其「weights as code」模型的查表編譯程式由 Gemini 4 Neon 設計（作者說法，見 [[pretraining]]）。
- 2026-11-24 — DeepMind 發表 Mass Spec Skills for Google Antigravity：Gemini agent 搭配質譜工具 skills，在 100 個化合物測試達約 97% 準確率，輕量的 Gemini 3.8 Flash 與前沿型號相當（自報；[[llm-agent]]）。
- 2026-11-10 — Gemini Carbon 驅動的 agent 用於 AlphaProof Code，撰寫 Signal 協定的 Lean 證明（[[formal-verification]]）。
- 2026-11-18 — Genie 4 世界模型與 Project Genie agent（以 Gemini 產生初始畫面、配樂並在探索中給建議）；詳見 [[google-deepmind]]。
- 2026-11-18 — **Gemini 4 Neon**：介於 Carbon 與 Hydrogen；多模態輸入（文字、試算表、PDF、圖表、音訊、影片）。Google 自報：Artificial Analysis Intelligence Index 第 3 名（xhigh 思考下 61 分）、Coding Agent Index 第 1（58.6）、Terminal-Bench 4.1 為 65.2%、HLE-Diamond 71.3%、SEC-bench Pro（資安）90.5%；Gemini app 的模型選單為 Auto／Everyday help（Hydrogen）／Deeper analysis（Neon）／Code & complex work（Carbon）（後者取自第三方報導）。見 [[benchmark]]。
- 2026-11-12 — **Gemini 4 Hydrogen**：Google 稱它是「agentic 工作流的 daily driver」，價格為三者最低；自報 Artificial Analysis 指數 51（high）、xhigh 54，Terminal-Bench 4.1 為 57%（Gemini 3.8 Flash 為 18.2%），完成任務比 3.8 Flash 快約 2.5 倍。可作為多模型工作流中的執行引擎，由 Carbon／Argon 負責深度推理。
- 2026-11-10 — **Gemini 4 Carbon** 上市：Google 稱「最強模型」；自報在 CursorBench 4.0、Perplexity WANDR、Zapier AutomationBench 居首（每題成本比次佳外部模型低 2 倍以上）；375 題 agentic 誠實度基準通過 92%（Argon 為 70%）；模擬網路攻擊中每次嘗試的突破率由 Argon 的 3.1% 降到 0.8%。符合條件的科學家可申請六個月免費使用。
- 2026-10-01 — **Gemini 4 Argon** 官方文章（MENA 版，日期標 10-01；第三方稱 09-30 公布、10-13 全面可用，未核對）：主打長時間深度推理、軟體工程、企業工作（法律、財務）與資安防禦；在 Gray Swan 間接提示注入（[[prompt-injection]]）基準居首（自報）。
- 2026-11-23 — **Gemini 4 量子演算法 agent 團隊**（DeepMind × Google Quantum AI）：多組 Gemini 4 agent 獨立研究，共用筆記本，每四小時虛擬開會；成果以 Lean 驗證，Lean 函式庫與已驗證解已開源。
  - 慣性約束核融合模擬：計算成本降 11.8×，記憶體由 5,650 降至 4,338 個糾錯 qubit。
  - 光化學分子模擬 8× 更便宜；Cytochrome P450 模擬 2.5×（qubit 481→333）；Grover 搜尋某實作 2.57×；arcsin 例程 290×。
  - 限制：仍不足以在首批糾錯量子電腦上跑完整科學模擬；量子電路無法在古典電腦或現有小型量子處理器上直接測試，所以驗證才格外重要。
- 2025-03-25 — Gemini 2.5 Pro Experimental，首個 2.5「thinking」模型（見 [[reasoning-models]]；Google 官方文章）。
- 2024-02-15 — Gemini 1.5 公布：1.5 Pro 標準 128K token 視窗，私測版最高 1M；建立在 Transformer 與 [[mixture-of-experts]] 研究上（Google 官方文章，Korean 版標 02-16）。
- 2023-12-06 — Gemini 1.0（Ultra／Pro／Nano 三檔）發布（Google 官方文章）。

> ⚠️ 待確認：量子成果與 Gemini 4 基準皆為 Google 自報，未見獨立驗證；Argon 的確切公布日（09-30 或 10-01）與全面可用日為第三方說法。早期版本日期已對照官方文章。

## 相關頁面
- [[google-deepmind]]（開發團隊）、[[formal-verification]]（Lean 驗證）
- [[claude-models]]、[[gpt]]
- [[llm-capability-inflection-points]]（AI for science 的另一個例子見 [[gpt]]）
- [[tool-use]]

## 來源
- https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/
- raw/processed/2026-12/2026-12-10-gemini-transcribe-1.md
- https://blog.google/intl/en-mena/company-news/technology/gemini-4-argon-our-next-era-of-frontier-intelligence/
- https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-carbon-now-available/
- https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen/
- https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/
- https://9to5google.com/2026/11/18/gemini-4-neon/ （第三方：模型選單）
- https://blog.google/technology/ai/google-gemini-ai/ 、https://blog.google/technology/ai/google-gemini-next-generation-model-february-2024/ 、https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-model-thinking-updates-march-2025/
- raw/processed/2026-11/2026-11-28-gemini-quantum-agents.md
- https://deepmind.google/blog/finding-faster-quantum-algorithms-with-agents-and-formal-verification/
- https://ai.google.dev/gemini-api/docs/changelog
- https://deepmind.google/blog/interpreting-mass-spectra-with-google-antigravity/
- https://weights-as-code.pages.dev/
