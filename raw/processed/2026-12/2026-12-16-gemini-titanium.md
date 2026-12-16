---
url: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/
source: Google DeepMind Blog
published: 2026-12-16
fetched: 2026-12-16
---

## 摘要
Google 推出 Gemini Titanium，一個專攻資安防禦的前沿模型，僅透過更嚴格管控的 Fairwind Beacon 層級提供給經審核的關鍵基礎設施營運者、盟友政府與授權紅隊。Google 自報在漏洞發現、利用、滲透測試、修補、逆向工程等基準領先；多數成果來自 Google 自家或夥伴測試，未獨立驗證。

## 詳細筆記
- **存取**：Fairwind Program 是 DeepMind 的資安防禦計畫；Beacon 層審核與安全控制比核心層更嚴。早期夥伴包括 CrowdStrike、Palo Alto Networks、Fortinet、SentinelOne、Zscaler、Snowflake、Chainguard 等。定價每百萬 token 輸入 $6／輸出 $30；CodeMender（Google 自動找漏洞與修補的系統）整合數週內推出給 Beacon 夥伴。
- **七項能力**：漏洞發現、漏洞利用、滲透測試、修補、惡意程式逆向、資安營運、AI 紅隊；其中逆向、企業資安營運、AI 紅隊為先前未訓練進 Gemini 的新能力。
- **自報成果**：Chrome 團隊用 CodeMender 在 Chromium C++ 程式碼上，驗證過的漏洞數為同級模型 5 倍（含 140 個先前未知），修補品質 97% 以上情況勝出；Wiz Red Agent 在授權環境約 15 分鐘串連多個弱點取得未驗證雲端存取（先前累計 370 小時的 agent 運行都沒找到嚴重問題）；Mandiant 隔離測試中位元組級重建約 99.05% 的獨立程式（前代 <1%）；五組研究者 48 小時內回報 100+ 個關鍵系統 zero-day，走負責任揭露。
- **基準**：SEC-bench Pro 92.2% pass@1；ExploitBench PLUS 63.5%（舊版 V8 為 100%，新版更難）；SRE-Bench 逆向 99.2%；PostExploitBench 榜首、比 Gemini 4 Neon 少 40% 工具呼叫；內部 AI 紅隊對 prompt injection 成功率 65.3%、jailbreak 58.4%。
- **安全**：沿用 Gemini 4 安全堆疊，保留 CBRN 防護與反蒸餾；網路濫用控制可在授權測試下調整。Gray Swan 間接 prompt injection 基準 1.0 攻擊成功率 0.0%，2.0 版 0.3%（15 次嘗試；Neon 為 2.3%）。
- **限制**：存取受限、逐步開放；多為內部或夥伴自測；為授權用戶放寬的防護與一般版不同。

## 出現的術語
- zero-day：廠商尚不知道、尚無修補的漏洞。
- pass@1：一次嘗試就成功的比例。
- 紅隊（red team）：模擬攻擊者找弱點。
- 反蒸餾：防止他人用輸出訓練出仿製模型。

## 可能相關的 wiki 頁面
- [[gemini]]、[[google-deepmind]]、[[prompt-injection]]、[[safety-evaluations]]、[[adversarial-distillation]]、[[claude-models]]
