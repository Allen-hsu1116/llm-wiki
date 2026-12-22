---
url: https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/
source: Google DeepMind Blog
published: 2026-12-22
fetched: 2026-12-22
---

## 摘要
Google DeepMind 介紹「安全監督 agent」：在 AI agent 執行動作之前即時檢查，以確定性規則為主、必要時才呼叫 LLM 判斷，對每個動作給出 Allow／Ask／Deny。自報可降低 prompt injection 攻擊成功率，且約 99% 動作不被打斷。

## 詳細筆記
**問題**：自主 agent 會執行指令、讀外部內容、動檔案；攻擊者可把惡意指令藏在網頁、文件或程式庫中（[[prompt-injection]]），誘使 agent 濫用權限外洩資料或跑未授權程式。

**設計**：混合式。固定規則擅長已知風險但難應付開放式動作；純 AI 監控器彈性高但會出錯、長任務遺失上下文、也可能被藏在內容裡的指令誤導。因此多數決策用程式碼完成，只對特定子任務呼叫 AI（LLM-as-judge）。流程為確定性檢查 → LLM 判斷 → 其他檢查，並持續追蹤 session 狀態（檔案與資料的來源，用來抓多步驟攻擊）。另串接 Open Source Insights 等工具，在惡意套件執行前就擋下；也防範誤刪專案檔案等不可逆操作。例行工作無聲放行，高風險（把資料送到陌生網站、刪除未存檔工作）會暫停請求核准或直接停止。

**自報數字**：對外部開源攻擊框架驅動的對抗 agent，攻擊成功率比純 AI 監控低約 4 倍；Gray Swan AI 評測（以 Gemini 3.8 Flash 為底的 agent）搭配既有防護使 prompt injection 成功數降近 3 倍；協調式 AI 紅隊測試中成功攻擊減半；內部 live 工作流約 99% 動作不中斷，保護 Google 內部數千萬次開發者動作。

**部署**：先在 Google Antigravity 的 Auto mode（執行指令、存取連結）與 Gemini app 的程式碼執行；逐步擴及其他產品。

**限制**：作者稱為「早期評估」，「沒有單一防護能擋所有攻擊」；比較數字僅限特定測試；細節留待白皮書。

## 出現的術語
- Allow／Ask／Deny：放行／要求人工確認／拒絕
- LLM-as-judge：用 LLM 評判輸出或動作
- defense in depth：多層防禦

## 可能相關的 wiki 頁面
- [[prompt-injection]]、[[llm-agent]]、[[llm-as-judge]]、[[gemini]]、[[google-deepmind]]、[[honeytoken]]
