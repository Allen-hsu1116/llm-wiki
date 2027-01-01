# Index

> 由 Claude 維護。每次 ingest / lint 後更新。新手請從 [[llm-basics-learning-path]] 開始。

## Topics

- [[llm-basics-learning-path]] — 由淺入深串起 27 個基礎概念的建議閱讀順序
- [[llm-capability-inflection-points]] — 2025-11 至 2026-11 LLM／coding agent 三次能力躍進
- [[llm-monitoring]] — 輸出不固定時怎麼監控 GenAI 應用：分層監控、trace、評估方法、pass@k／pass^k、離線與線上評估

## Concepts

### 基礎：模型結構
- [[token]] — 模型讀寫的最小單位與 tokenization
- [[embedding]] — 把 token 變成向量，讓語意可計算
- [[attention]] — 讓每個 token 參考上下文其他 token 的機制
- [[transformer]] — 現代 LLM 的主流架構
- [[hidden-state]] — 各層之間傳遞的中間向量表示
- [[parameters]] — 模型的權重數量（7B／70B）與記憶體估算
- [[context-window]] — 模型一次能讀入的 token 上限

### 基礎：訓練
- [[pretraining]] — 預測下一個 token 的大規模預訓練
- [[scaling-laws]] — 模型、資料、算力與表現的經驗法則
- [[fine-tuning]] — 在基底模型上繼續訓練（含 SFT／指令微調）
- [[lora]] — 只訓練小型附加矩陣的高效微調
- [[reinforcement-learning]] — 以獎勵訊號訓練（含可驗證獎勵）
- [[rlhf]] — 以人類偏好對齊模型
- [[distillation]] — 讓小模型學大模型

### 基礎：執行與部署
- [[inference]] — 生成回答的過程，與訓練的差別
- [[kv-cache]] — 重用已算過的 attention 結果（類似 memoization；含 KVBits 跨層 2 KB 壓縮）
- [[quantization]] — 用較少位元表示權重
- [[speculative-decoding]] — 小草稿先猜、大模型一次驗證的無損加速
- [[mixture-of-experts]] — 稀疏啟用的專家混合架構（含 Nested-MoE 巢狀子模型）
- [[open-weights]] — 公開權重的模型與授權（含 Raschka 2026 回顧：落後 3–6 個月；含 Epoch 筆電級落後前沿約 11 個月估算）
- [[multimodal]] — 同時處理文字、圖片、音訊等

### 基礎：使用與評估
- [[prompting]] — system prompt、few-shot、思維鏈與 context engineering
- [[hallucination]] — 模型自信地編造不實內容
- [[rag]] — 檢索增強生成
- [[tool-use]] — function calling（含 Anthropic／OpenAI 官方流程）
- [[mcp]] — Model Context Protocol：連接工具與資料來源的開放標準
- [[llm-agent]] — 迴圈式使用工具完成任務的系統
- [[reasoning-models]] — 先長時間推理再回答的模型
- [[benchmark]] — 能力基準測試及其限制

### 進階
- [[agent-memory]] — agent 跨 session 記憶與 dreaming 背景整理機制
- [[linear-attention]] — 以固定大小遞迴狀態取代全注意力（DeltaNet 系列、Qwen4 混合、ReSink）
- [[looped-transformer]] — 權重共享層重複執行的架構（GLM-5.4、Inkling 2 Mini、Dory；等計算量對照：增益來自算力非共享）
- [[safety-evaluations]] — 安全評測的設計、執行與報告實務（含對齊測量）、Gemini 密碼分析護欄
- [[adversarial-distillation]] — 未經授權蒸餾前沿模型的風險與 OpenAI 防禦
- [[chain-of-thought]] — 先寫出推理步驟再回答
- [[rlvr]] — 以可自動驗證的獎勵做強化學習
- [[formal-verification]] — 形式化驗證與 Lean：用機械檢查取代信任模型
- [[prompt-injection]] — 把惡意指令藏進模型讀到的內容
- [[flash-attention]] — 精確且更省記憶體搬運的 attention 實作
- [[jepa]] — 在表示空間預測的自監督訓練（360°-JEPA）
- [[llm-compression]] — 用 LLM 機率做算術編碼的無損壓縮（ilogs）
- [[decision-model]] — 不生成文字、直接回傳選項機率的決策模型（System One／Jev 式；Gemini Decision 2）
- [[agent-harness]] — harness 與 context 自管理：Freehand、Self-Context
- [[honeytoken]] — 誘餌資料兼拒絕字串：偵測並中止越界的 AI agent
- [[llm-as-judge]] — 用另一個 LLM 依 rubric 評分開放式輸出
- [[unlearning]] — 讓訓練完的模型忘掉特定知識；壓抑 vs 抹除、Erasure Index、後訓練「遺忘」量測的取樣雜訊
- [[weight-space-models]] — 以神經網路權重當資料的模型（Theta）
- [[weight-space-programming]] — 讓 agent 直接編輯權重（不靠梯度）：行為控制、檢查點修復
- [[pretraining-misalignment]] — 預訓練資料造成的自發性錯位與資料過濾（Anthropic）
- [[latent-knowledge]] — 模型學過但取不到／用不上的知識：probe 與干預的證據強弱（含 Goodfire probe 抓作弊）

## Entities

### Companies
- [[anthropic]] — Claude 與 MCP 的開發公司
- [[openai]] — GPT／ChatGPT 的開發公司
- [[google-deepmind]] — Gemini 與 AlphaFold 的開發團隊
- [[mistral]] — Mistral AI：Mistral 5 Nano／Flash 開放權重 MoE、Forged 物理模型（Crashtral）、Voxtral
- [[minimax]] — MiniMax：MiniMax-M4（2.74T MoE）
- [[z-ai]] — GLM 系列開發者（智譜 AI）
- [[thinking-machines-lab]] — Inkling 系列與 Tinker

### 模型系列
- [[claude-models]] — Anthropic 的 Claude 系列（含 Opus／Sonnet 5.6、Fable／Mythos 5.2）
- [[gpt]] — OpenAI 的 GPT 系列（含 GPT-6.3 Astra、GPT-Ada／Voyager、GPT-6.2 Cyber、GPT-Live-1.2、蛋白質設計、對抗式蒸餾防禦）
- [[gemini]] — Google DeepMind 的 Gemini 系列（含 Gemini Decision 2、Lyria 4、Live Duplex 1、Titanium 資安模型、 Gemini 4 Argon／Carbon／Neon／Hydrogen／Helium、量子演算法 agent、Transcribe 1、密碼分析護欄）
- [[glm]] — Z.ai 的 GLM 系列（GLM-5.4 為首個 looped transformer，754B 權重已釋出）

### 工具與函式庫
- [[vllm]] — 開源 LLM 推論服務引擎（v0.36.0）
- [[llama-cpp]] — 純 C/C++ 的本機推論函式庫與 GGUF 格式
- [[transformers-library]] — Hugging Face Transformers（v5.27.0；5.27.1 為 patch）
- [[qwen]] — 阿里 Qwen 系列（Qwen-Image-3.5／Audio-4 不開權重；Qwen4-35B-A3B：線性＋稀疏注意力混合 MoE；Qwen-SVG 以程式碼統一生成）
- [[deepseek]] — DeepSeek：V4.1-Flash-1214（MIT、平行工具呼叫、KV cache 壓縮）、工程師年終觀點
- [[nvidia]] — Nvidia 的 Nemotron 與「前沿模型公司」開放模型策略（2026-12）
- [[ergo]] — Amazon 首個開放權重模型（1.1T MoE，2026-12）
- [[context-mode]] — coding agent 外掛：大量工具輸出留本機沙箱、省 context（GitHub Trending）
- [[minimind]] — 從零訓練 64M 參數 LLM 的教學專案（GitHub Trending）
- [[ds4]] — antirez 的本機推論引擎（DeepSeek V4／GLM／Qwen4 專用、低位元量化；GitHub Trending）
- [[llada]] — 螞蟻 inclusionAI 的 LLaDA 系列（LLaDA3.0-Live 全雙工語音模型）
- [[grok]] — SpaceX Super Intelligence 的 Grok 系列（Grok 5：據稱 1.8T looped 模型）
- [[river]] — River（Babuschkin）：River-1-Base 2.66T 開放權重 MoE
- [[vllm-semantic-router]] — vLLM 生態的智慧路由層與 Decision 3.0 決策模型（v0.5.0）

- [[meta-muse]] — Meta 的 Muse 系列（Muse Ember 1.1 小型 agent 模型；Glimmer 1.5 為 30B 本機開放權重）
- [[kimi]] — Moonshot AI 的 Kimi 系列（K3.1 Pro 開放權重、AISI 資安評測）
- [[github-copilot]] — GitHub Copilot 與多模型 agent Fusion
- [[microsoft-mai]] — Microsoft AI 的 MAI 模型（MAI Transcribe 2.5 語音辨識）

### 決策模型
- [[jev]] — TypeSafe AI 的商用決策模型（2026-09）

## Updates

- [[updates/2026-12|2026-12]] — 2026 年 12 月新聞與發布紀錄
- [[updates/2026-11|2026-11]] — 2026 年 11 月新聞與發布紀錄
- [[updates/2026-10|2026-10]] — 2026 年 10 月（事後補登：d3-ultra、AnyJev、LLM-as-Jev）
- [[updates/2026-09|2026-09]] — 2026 年 9 月（事後補登：Jev 發布）
