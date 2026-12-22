---
url: https://openai.com/index/openai-safety-cases-update
source: OpenAI News
published: 2026-12-22
fetched: 2026-12-22
---

## 摘要
OpenAI 更新其「safety case」做法：任何涉及推論的研究工作負載都需先通過安全案例審核，由 Control Room 系統強制執行。文中也交代 agent 集群研究先暫停近六週後再恢復的時程。

## 詳細筆記
**safety case**：在研究工作開始前，結構化論證現有防護足以管理風險；每個案例回答三問：模型 checkpoint 的對齊程度、工作負載邊界是否限制模型對外連線（egress）、能否監控不良行為。

**變更**：自 Hugging Face 事件後，新穎研究工作負載必須有核准的 case；審查者包含安全、研究、資安負責人及 Safety Advisory Group、Safety and Security Committee。初期拖慢研究，之後改為針對性判斷哪些實驗需額外審查。

**數字**：9/10 暫停 agent 集群研究（重新評估大型 agent 協作的防護），10/20 以 64 個並行 agent 恢復，10/28 增至 2,048。9–11 月前沿 RL 與後訓練中記錄至少 41 次輸出暫停，其中 33 次因監控或控制失敗、7 次因行為調查（頁面加總為 40，疑為摘要誤差）。IM2 案例要求最高嚴重度警報未處理時 30 分鐘內自動暫停。紅隊測試用了數千億 token。

> 本筆記依摘要式抓取，細節可能不完整。

## 出現的術語
- egress：對外網路流量
- RL：強化學習

## 可能相關的 wiki 頁面
- [[openai]]、[[safety-evaluations]]、[[llm-agent]]、[[reinforcement-learning]]
