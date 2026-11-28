# Log

> 最新紀錄在最上面。

## 2026-11-28 — rules: bootstrap（規則書改版後的補強）
- **新增 concept（27）**：token、embedding、attention、transformer、hidden-state、parameters、context-window、pretraining、scaling-laws、fine-tuning、lora、reinforcement-learning、rlhf、distillation、inference、kv-cache、quantization、mixture-of-experts、open-weights、multimodal、prompting、hallucination、rag、tool-use、llm-agent、reasoning-models、benchmark。
- **新增 topic**：[[llm-basics-learning-path]]。
- **新增 entity**：[[claude-models]]、[[gpt]]、[[gemini]]、[[glm]]、[[llama-cpp]]（watch：llama.cpp releases，version b12835）。
- **新增**：[[updates/2026-11]]（彙整 11 月 11 條新聞）。
- **合併並刪除**：claude-fable-5-2（舊頁） → [[claude-models]]；gemini-4-quantum-agents → [[gemini]]；openai-gpt-6-protein-design → [[gpt]]；各事件同時寫入相關 concept 的「實例」與 updates。
- **改寫成新標準**：[[vllm]]、[[transformers-library]]（補 `watch:`、`version:`）、[[agent-memory]]、[[looped-transformer]]、[[safety-evaluations]]、[[adversarial-distillation]]、[[llm-capability-inflection-points]]。
- **更新**：[[index]] 改為 Topics／Concepts（基礎、進階）／Entities／Updates。
- **Fetch 說明**：本次未執行一般 Fetch；僅檢查三個 watchlist（vLLM v0.34.1rc0、transformers v5.24.1 為 rc／patch 略過；llama.cpp 為 bNNNN 建置編號，無 major／minor，僅記錄最新）。
- **待補強**：
  - 新增 concept 多數 URL 由 agent 以 WebFetch／WebSearch 查證，但部分數字（如 LoRA 參數縮減倍數、DistilBERT 數據、LLaMA token 數、各頁標註 ⚠️ 者）尚未逐篇對照原文，Lint 時抽查。
  - transformer-circuits.pub、OSI 定義、platform.openai.com 與 modelcontextprotocol.io 文件在本環境連不上，相關說明據一般所知，待補官方來源。
  - Claude／GPT／Gemini 早期版本日期取自第三方整理，待對照官方公告；Gemini 4 子型號（Carbon／Hydrogen／Neon）未收錄。
  - 尚無公司類 entity（Anthropic、OpenAI、Google DeepMind、Z.ai、Thinking Machines）與 Lean／形式化驗證 concept。

## 2026-11-28 — ingest（第三次）
- Fetch：取 3 篇（OpenAI：GPT-6 蛋白質設計、對抗式蒸餾；DeepMind：Gemini 4 量子演算法 agent）。
- 新增頁面：[[adversarial-distillation]]、[[gpt]]、[[gemini]]。
- 本次可連線：HF Daily Papers、Anthropic News/Engineering、OpenAI RSS、DeepMind RSS、Meta AI、Qwen、Mistral、Simon Willison、Lilian Weng、Raschka、Interconnects、Karpathy（無文章）、Import AI、HN Algolia、vLLM／llama.cpp／transformers。
- 失敗：DeepSeek news（404）、Latent Space（latent.space DNS 無法解析）、arxiv.org 與 blog.google（不在允許清單，無法讀取 OS-Omni 論文與 Gemini 4 Neon 內文，故未收錄）。
- 待後續：Gemini 4 系列（Carbon/Hydrogen/Neon）、OS-Omni 基準（HF 113 upvotes）、Import AI 482 尚未收錄。

## 2026-11-28 — ingest（第二次）
- Fetch：取 4 篇（Willison：三次 LLM 躍進、GPT-6.2 Astra 歷史案例、GLM-5.4；transformers v5.24.0）。
- 新增頁面：[[llm-capability-inflection-points]]、[[looped-transformer]]、[[transformers-library]]。
- 本次可連線：Anthropic News、Simon Willison、transformers releases。未嘗試其餘來源（先前已知多數網域被封鎖）。

## 2026-11-28 — ingest
- Fetch：取 4 篇（Anthropic Fable/Mythos 5.2、agent memory、safety evals、vLLM v0.34.0）；其餘評估後略過（詳見 raw/seen.md）。
- 新增頁面：[[claude-models]]、[[agent-memory]]、[[safety-evaluations]]、[[vllm]]。
- 來源抓取失敗（網域不在 session 網路允許清單，DNS 無法解析）：Hugging Face Daily Papers、OpenAI News、Google DeepMind Blog、Qwen Blog、Mistral News、Simon Willison、Interconnects、Latent Space、Hacker News Algolia API。
- 未嘗試：Meta AI Blog、DeepSeek、Lilian Weng、Raschka、Karpathy、Import AI、transformers releases（因多個網域已確定被封鎖，依規則停止嘗試其他外部網站；llama.cpp 成功但無重大更新）。

## 2026-11-28 — init
- 建立 repo 結構與維護規則（CLAUDE.md）。
