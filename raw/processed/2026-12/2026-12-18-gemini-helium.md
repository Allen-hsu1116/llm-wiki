---
url: https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/
source: Hacker News / Google Blog
published: 2026-12-18
fetched: 2026-12-18
---

## 摘要
Google 發布 Gemini Helium，定位為高頻率、大量並行子 agent 與工具呼叫的低成本模型，是 Gemini 4 家族中比 Hydrogen 更快更便宜的一檔。1M token 視窗，定價 $1.50／$7.50（每百萬輸入／輸出）。多數數據為 Google 自報，且主要只與 Hydrogen 比較。

## 詳細筆記
- 規格：1M context；支援多檔思考層級（預設、medium、xhigh），API 重新加入 minimal 層級，給低延遲路由與過去用 Flash 的大量工作。文章未揭露參數量或架構。
- 智慧：預設層級與 Hydrogen 最高分相當，但輸出 token 少 40% 以上；Artificial Analysis Intelligence Index v5.1 在 xhigh 為 55（Hydrogen 50）。
- Coding：內部即時 coding 測試 medium 層級成本降 20–30%，xhigh 回合完成速度最多 2 倍；Code Arena WebDev 1,755 對 1,699；SWE-sweep 9.1% 對 5.3%（mini-SWE harness）、18.9% 對 13.5%（Antigravity CLI、並行子 agent）；AutomationBench v1.5 52.0%。
- Agent／推理：Agents' Last Exam 74.3%（67.3%）、HLE-Diamond xhigh 64.7%（58.8%）；長上下文 GraphWalks 256k–1M 為 86.8%（58.5%）。Agent Arena 以中位時間少 43%、每任務成本 $1.25 對 $2.42。
- 行為（內部）：未被要求的動作減半以上、捏造宣稱近減半、重複讀檔少 54%、使用者取消或回退編輯少 40%。
- 安全：Gray Swan 生物紅隊攻擊成功率約降 3 倍；良性科學題拒答 3.9%（6.3%）；間接 prompt injection 攻擊成功率 1.3%（Hydrogen 3.7%）；內部 coding 走捷徑 1.2%（3.2%）。Google 稱其資安與生物能力與較大的 Argon 相近。
- 上線：Gemini API、AI Studio、Antigravity、Gemini app（免費用戶僅透過自動選模）、Search AI Mode（Pro／Ultra）、Workspace 部分功能；為新 Gemini agent 的預設模型。
- 限制：多為內部或自選基準、幾乎只對自家 Hydrogen 比較；xhigh 與預設層級的成本速度結果不同。

## 出現的術語
- thinking level：控制模型願意花多少推理 token 的設定
- subagent：由主 agent 派出的平行子任務 agent
- prompt injection：把惡意指令藏在模型讀到的內容中

## 可能相關的 wiki 頁面
- [[gemini]]、[[llm-agent]]、[[prompt-injection]]、[[reasoning-models]]、[[benchmark]]
