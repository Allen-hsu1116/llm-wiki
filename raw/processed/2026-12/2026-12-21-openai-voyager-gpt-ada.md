---
url: https://openai.com/index/voyager
source: OpenAI News
published: 2026-12-21
fetched: 2026-12-21
---

## 摘要
OpenAI 推出 Voyager 計畫：讓企業與研究機構提前使用「下一個重大能力躍進」的模型，並與夥伴共同開發專屬能力。第一個提供的模型是 GPT-Ada。文中以晶片設計、GPU kernel 最佳化、3D／遊戲、機器人等展示，數據皆為 OpenAI 自報。

## 詳細筆記
- **計畫定位**：延續「迭代部署」原則——先給少數夥伴，再把學到的東西回饋到對大眾開放的模型。夥伴引言來自 AMD、Shopify、Higgsfield、Epic Games、Diode Computers。OpenAI 稱 GPT-Ada 能改善已高度最佳化的軟體（幅度超過新一代硬體該有的提升），一位工程師兩天寫出內部使用的 JavaScript 引擎。
- **晶片設計**：給書面規格，要求從零設計 64 位元亂序（out-of-order）RISC-V CPU 核心（RV64GC），輸出 RTL（暫存器傳輸級）程式碼，在固定面積內勝過參考核心，並以 Spike 模擬器比對行為。最大推理強度下 90% 的設計三項標準全過；通過設計的估計吞吐平均為參考核心的 5.0 倍（GPT-6.3 Astra 為 2.1 倍、GPT-6.2 Astra 為 1.6 倍）。SemiAnalysis 的 GDPx 晶片設計基準：GPT-Ada 37.1（persistent mode），Claude Fable 5.2 為 15.6（Max reasoning）。
- **Kernel 最佳化**：多個 agent 平行實驗、重寫 GPU kernel 並調整跨 GPU 排程。在 Codex 內讓 GPT-6.3 Astra 的吞吐提升逾 30%（延遲相近）。把流程套到 Moonshot 的 Kimi K3.1-Pro（NVIDIA GB300 NVL72 與 AMD MI355X），SemiAnalysis 驗證的結果稱 1 億美元硬體預算最低可降到 2,800 萬美元（視目標生成速度）；AMD MI355X 上模型寫的程式碼每美元表現勝過外部最佳公開 GB300 實作。下一代模型將針對 MI455X 與 Vera Rubin 訓練。
- **動畫與遊戲**：從文字描述用 Blender 生成可編輯 3D 場景（拉力賽車、雨天森林路，物理模擬每秒 480 次檢查輪胎下路面，12 軌音訊全以程式碼生成）。與 CRITTERZ 團隊在短衝刺內把 CRITTERZ Island 做成 Unreal Engine 可玩遊戲（音樂以外皆由模型產生）。在 Higgsfield 的 code-to-video 基準創新高。
- **機器人**：單一模型在 50 項任務（開掛鎖、輸送帶分類積木）上，真實與模擬皆勝過先前模型；能用腕部相機換角度修正歪掉的花瓶；鋼琴練習中 20 分鐘內從漏 12/59 個音到全對。
- **限制**：全部為 OpenAI 與夥伴自報、精選示範；Voyager 需申請，非公開可用。

## 出現的術語
- RTL（register-transfer level）：用程式碼描述晶片電路的層級，類似硬體版的原始碼。
- Out-of-order 核心：CPU 不照程式順序、而是哪個指令準備好就先執行的高效能設計。
- Kernel：在 GPU 上執行的小型運算程式，效能高度影響推理成本。
- Persistent mode：單一請求可連續跑數小時以上的模式（見 GPT-6.3 Astra）。
- Roofline／吞吐（throughput）：每秒完成的工作量。

## 可能相關的 wiki 頁面
- [[gpt]]、[[openai]]、[[llm-agent]]、[[inference]]、[[kimi]]、[[claude-models]]、[[benchmark]]
