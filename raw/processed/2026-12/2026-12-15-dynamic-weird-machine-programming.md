---
url: https://openai.com/index/dynamic-weird-machine-programming
source: OpenAI News
published: 2026-12-15
fetched: 2026-12-15
---

## 摘要
OpenAI（作者 Dave Aitel）展示「動態 weird machine 程式設計」：讓 AI 模型在攻擊執行期間即時判斷下一步，而不是照固定腳本利用漏洞。在 NGINX HTTP/2 堆積溢位漏洞的測試中，固定腳本在高負載下每次都中斷，模型驅動版本每次都達成程式碼執行（樣本數未公布）。

## 詳細筆記
文中提出粗略衝擊公式：影響 ≈ 利用可靠度 × 受影響系統數 × 系統重要性。測試目標是 NGINX 的 HTTP/2 堆積溢位 CVE-2026-123007，最初由 Ikotas Labs 以 Codex 發現。該漏洞給出一個即時記憶體讀取原語；模型拿到這個讀取器與 NGINX 原始碼副本，由 GPT-6 Cyber 自行決定要檢視什麼、解讀結果、挑選下一步。

在高負載的 Rocky Linux 測試伺服器上，寫死的 exploit 在所有觀察到的執行中都停住（例如遇到意外位元組就失敗）；模型驅動版本在相同條件下每次都達成程式碼執行，期間找到替代可用物件繼續。模型事先不知作業系統，並在執行期判斷是否支援 AVX-512，漏洞在有無 AVX-512 的機器上都能同時得到資訊洩漏與程式碼執行。修補版本為 NGINX Open Source 1.31.9 與 1.30.7。

限制：未載明試驗次數；僅一個漏洞、一個環境；模型仍依賴專家引導、原始碼與記憶體讀取原語；SQL injection／密碼重設範例僅為示意。OpenAI 表示仍在研究如何限制此能力並將分享指引。對防守者建議：把 AI 輔助測試納入漏洞分級、有證據時上調 CVSS、考慮把高風險舊程式碼改寫為記憶體安全語言。

## 出現的術語
- weird machine：利用漏洞讓程式執行非預期「小型運算」的概念。
- CVSS：漏洞嚴重度評分標準。
- 堆積溢位（heap overflow）：寫入超出配置記憶體範圍的錯誤。

## 可能相關的 wiki 頁面
- [[openai]]、[[gpt]]、[[llm-agent]]、[[safety-evaluations]]
