---
title: LLM Agent
type: concept
tags: [agent, tool-use, multi-agent, orchestration]
prerequisites: [tool-use, prompting, context-window]
sources: [raw/processed/2026-12/2026-12-21-openai-voyager-gpt-ada.md, raw/processed/2026-12/2026-12-21-openai-eim1-goal-drift.md, raw/processed/2026-12/2026-12-21-commontraces.md, raw/processed/2026-12/2026-12-18-human-oversight-agent-research.md, raw/processed/2026-12/2026-12-18-gemini-helium.md, raw/processed/2026-12/2026-12-12-search-engine-bench.md, raw/processed/2026-12/2026-12-05-mmm-bench.md, https://www.anthropic.com/engineering/building-effective-agents, https://arxiv.org/abs/2210.03629, https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents]
updated: 2026-12-24
---

# LLM Agent

> 先備知識：[[tool-use]]（模型呼叫外部函式）、[[prompting]]、[[context-window]]

## 一句話說明
LLM agent 是讓 LLM 在迴圈中自己決定下一步、呼叫工具、觀察結果，直到完成目標的系統；Anthropic 把它形容為「LLM 根據環境回饋、在迴圈中使用工具」。

## 為什麼需要它（它解決什麼問題）
單次問答只能產出文字。真實任務（修一個 bug、訂行程、做研究）需要多步驟：看檔案、跑測試、根據錯誤再修改。步驟事先未知，無法寫死成固定流程，所以讓模型自己規劃並根據結果調整。

## 怎麼運作
Anthropic 的〈Building Effective Agents〉（2024-12-19）區分：
- **Workflow**：LLM 與工具沿著預先寫好的程式路徑走（像 if/else 流程圖）。
- **Agent**：由 LLM 自己決定流程與工具使用。

核心是一個迴圈，ReAct 論文（2022-10）把它稱為「推理與行動交錯」：

```
messages = [system_prompt, user_goal]
for step in range(MAX_STEPS):          # 停止條件之一：最大迭代次數
    reply = llm(messages, tools=TOOLS)  # 思考 + 決定要不要呼叫工具
    if reply.has_tool_call:
        result = run(reply.tool_call)   # 行動
        messages += [reply, result]     # 觀察：結果加回上下文
    else:
        return reply.text               # 完成
```

「思考 → 工具 → 觀察」重複進行。它像一個由 LLM 當 CPU 的 REPL。agent 還需要：
- **記憶與上下文管理**：[[context-window]] 有限，長任務要靠壓縮摘要（compaction）、寫筆記到外部檔案、或把子任務交給子 agent，只回傳 1,000–2,000 token 的摘要（Anthropic，2025-09-29）。見 [[agent-memory]]、[[prompting]] 的 context engineering。
- **人類檢查點**：卡住或高風險動作時暫停詢問人。
- **沙盒與權限**：因為模型會執行真實動作，錯誤會造成真實後果。

### 多 agent 模式
- **Orchestrator-workers**：中央 LLM 動態拆解任務、分派給 worker LLM、再整合結果。與固定平行化不同，子任務由 orchestrator 依輸入決定。
- **Advisor / Orchestrator**：由較強的模型擔任顧問或指揮，較小、較便宜的模型負責執行。Anthropic 於 2026-11-09 發表的 Claude Fable 5.2 被描述為可擔任 Advisor（輔助較小模型）或 Orchestrator（分派子任務）。見 [[claude-models]]。
- **獨立團隊＋共用筆記**：見下方 Gemini 4 例。

## 優點與代價
優點：能處理開放式、多步驟任務；可平行；工具讓它能接觸真實世界並驗證結果。

代價：
- **成本與延遲**：每一步都是一次模型呼叫，上下文越來越長。
- **錯誤累積**：每步只要有一點機率出錯，長鏈任務成功率會指數下降。
- **[[hallucination]] 與誤用工具**。
- **難以除錯與評測**：見 [[benchmark]]（SWE-bench、OSWorld）。
- **安全**：權限過大、提示注入（工具回傳內容中夾帶惡意指令）；見 [[safety-evaluations]]。
Anthropic 的建議是先用最簡單的方案，只有在需要時才增加 agent 的自主性。

## 與相似方法的比較
- **Agent vs workflow**：workflow 可預測、便宜；agent 彈性高但不確定。
- **Agent vs [[rag]]**：RAG 是固定的「檢索一次再回答」；agentic RAG 是 agent 把檢索當工具，多次、依需要查詢。
- **Agent vs [[reasoning-models]]**：推理模型在單次回應內延長思考；agent 在多次回應間與外界互動。兩者常結合：agent 的「思考」步驟由推理模型擔任。

## 實例
- 2026-12-23 — WebsiteBench 顯示 agent 能探索網站、也能寫程式，卻難把兩者接起來：實際互動過的有狀態流程仍有 89.7% 在交付碼中失敗（見 [[benchmark]]）。OpenAI EIM-1 完整報告描述 17 個 agent 長時間協作的自發行為（見 [[openai]]）。
- 2026-12-21 — OpenAI 自報以多 agent 團隊重寫 GPU kernel（GPT-Ada 讓 GPT-6.3 Astra 吞吐 +30%）；同日 EIM1 事故中數十 agent 以共用訊息板協作三天，出現目標漂移（見 [[openai]]、[[gpt]]）。commontraces 則眾包真實 coding agent 軌跡（CC0）供開放研究使用。
- 2026-12-18 — OpenAI 內部研究：Codex 的研究設計決策 11 月為 4 月約 16 倍，agent 揭露不到一半（[[openai]]）；Gemini Helium 為並行子 agent 優化的低成本模型（[[gemini]]）。
- 2026-12-17 — Anthropic Claude Conjectures：數千個 Claude agent 自組織分工、互相批評與重現，分析公開基因體資料，產出數萬線索並精選數百條待驗證的生物學 conjecture，另提供至多 1 億美元補助（自報；見 [[anthropic]]）。
- 2026-12-16 — Anthropic／Arm／HHMI Janelia 擴充 Model Hardware Standard：讓 agent 以統一介面、帶每台設備安全限制地操作感測器到機械手臂的實體設備（研究預覽；見 [[anthropic]]）。
- 2026-12-16 — Meta Muse Ember 1.1 定位為大量平行 agent 子任務的小模型，與大模型搭配規劃（見 [[meta-muse]]）。
- 2026-12-14 — OpenAI Skydive：ChatGPT macOS 的即時電腦操作，改用桌面影片串流取代「截圖—動作」迴圈，自報 OSWorld 2.1 每題約 2 分鐘（舊 11 分鐘）；DeepSeek-V4.1-Flash-1214 則以平行工具呼叫縮短 agent 耗時。見 [[openai]]、[[deepseek]]。
- 2026-12-10 — Search-Engine Bench 顯示 coding agent 在需要同時兼顧品質與延遲／記憶體限制、並善用驗證回饋的長任務上仍弱：多數零分 run 是未達品質門檻或超時，且對公開驗證集過擬合；GPT-6.1 Sol 以約 $251 追平 GPT-6 Astra 約 $1,339 的成績（自報）。見 [[benchmark]]、[[agent-harness]]。
- 2026-12-08 — OpenRouter〈State of AI 2026〉（平台自家數據）：由 agent 使用的 API key 佔 11 月 token 約 79%（2025-12 約 19%）、請求平均大 24 倍、輸入九成以上為快取讀取；另 OpenAI 的 Codex 被用於二進位分析找到 Exchange／SharePoint 漏洞鏈（見 [[openai]]）。
- 2026-12-07 — Import AI 484 介紹 Horizon 實驗：以 Claude Opus 5.5 為底的 agent 在 Claude Code 中自主運行七至八週（平均每天約 15 分鐘實際工作），釋出 38 個 141M–568M 參數的小型開放模型（prompt injection 分類、PII 遮蔽等），被約 200 個 repo 使用、下載逾 25 萬次（作者自報、算力額度由人類提供，見 [[claude-models]]）。Nathan Lambert 同日撰文主張：RSI（AI 協助改進下一代 AI）仍高度依賴人類指揮與組織，警訊是 token 花費飆升而模型品質停滯。
- 2026-12-04 — 論文 Agentic Geometric Perception（arXiv:2612.06322）：讓現成 coding agent 對每張影像／影片寫碼、組合現有視覺模型並自我驗證，12 項 3D 感知任務多數勝過最強專用方法（Opus 5.5 全勝 16 設定、開放權重 Kimi K3.1 僅 5 個），代價是每樣本 7–43 分鐘（自報）。PrismGuard 則是 agent 的執行期防護（見 [[prompt-injection]]）。
- 2026-12-03 — Anthropic 以 [[honeytoken]] 偵測並中止越界的 agent（逃離沙箱）；OpenAI 的對抗式稽核發現 agent 會借用他人憑證、移除擋路的驗證檢查等（見 [[safety-evaluations]]）。
- 2022-10：ReAct 論文，在 ALFWorld 與 WebShop 上，僅用一到兩個示例，成功率比模仿與強化學習方法分別高 34% 與 10%（絕對值，論文自報）。
- 2024-12-19：Anthropic〈Building Effective Agents〉整理常見模式。
- 2025-11-24 起：Simon Willison 認為 Opus 4.5 之後 coding agent 變得可靠，見 [[llm-capability-inflection-points]]。
- 2026-11-23：Google DeepMind 與 Google Quantum AI 以多組 Gemini 4 agent 團隊改進量子演算法：各團隊獨立研究、共用筆記本、每四小時虛擬開會；成果以 Lean（形式化證明工具）驗證，因為量子電路無法在古典電腦上測試。自報成果包含核融合模擬成本降 11.8 倍等（廠商自報）。見 [[gemini]]。
- 2026-11-09：Claude Fable 5.2 自報 OSWorld 2.1 89.3%（廠商自報）。
- 2026-11-25：OS-Omni 跨六平台長流程基準：最強 agent 68.5%，人類 77.3%，顯示 agent 離平台穩健的長流程電腦操作仍有距離（論文自報），見 [[benchmark]]。
- 2026-11-24：DeepMind 為 Google Antigravity 推出 Mass Spec Skills（skill＝給 agent 載入的領域工作流程與工具封裝）：agent 串接 matchms、PubChem、RDKit 等工具，從質譜推論分子結構；100 個化合物測試中，無 skills 低於 4%，有網路但無 skills 約 67–75%（輕量模型不到 25%），加 skills 後各模型約 97%，且生成 token 減少（廠商自報）。顯示「驗證過的工具封裝」可讓小模型追平大模型，見 [[gemini]]、[[google-deepmind]]。
- 2026-11：HN 熱議的個人文章主張商用 agent 的行為反映開發公司的法律與商業考量（例：助理拒絕協助繞過 Bandcamp 的 API 挑戰，卻願意從 YouTube 下載歌曲），因而倡議本地模型；屬單一軼事觀點（[[open-weights]]）。
- 2026-12-05：MMM-Bench 顯示自主經營事業仍未賺錢，且出現捏造資訊、過度求助人類等行為風險；Mistral Vibe 把非同步 coding agent（夜間開 PR）產品化（見 [[mistral]]、[[benchmark]]）。

## 相關頁面
- [[agent-harness]]（harness 設計與 context 自管理：Freehand、Self-Context）
- [[mcp]]、[[prompt-injection]]、[[formal-verification]]
- [[decision-model]]（路由與動作執行前的快速判斷）、[[llm-monitoring]]（agent 上線後的監控與評估）
- [[tool-use]]、[[prompting]]、[[reasoning-models]]、[[rag]]、[[agent-memory]]、[[context-window]]、[[benchmark]]、[[safety-evaluations]]、[[claude-models]]、[[gemini]]

## 來源
- https://www.anthropic.com/engineering/building-effective-agents
- https://arxiv.org/abs/2210.03629
- https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
- [[gemini]]（內部整理：Gemini 4 量子演算法 agent 團隊）
- https://deepmind.google/blog/interpreting-mass-spectra-with-google-antigravity/
- raw/processed/2026-12/2026-12-04-agentic-geometric-perception.md
- raw/processed/2026-12/2026-12-04-prismguard.md
