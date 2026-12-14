---
url: https://openai.com/index/meet-skydive
source: OpenAI News
published: 2026-12-14
fetched: 2026-12-14
---

## 摘要
OpenAI 發表 Skydive：ChatGPT macOS 桌面 app 內的新電腦操作介面，可用語音或文字下指令，讓 GPT-6 系列模型即時看螢幕、點擊、打字。官方自報比既有 ChatGPT computer use 快 17×（Default）／26×（Fastest），OSWorld 2.1 任務耗時約 2 分鐘 vs 11 分鐘，準確度相近。

## 詳細筆記
- 架構差異：舊式 computer use 是「截圖→送模型→動作→再截圖」的迴圈；Skydive 改為把整個桌面的即時影片串流給模型，模型能持續看到畫面（含動作進行中），因此也有時間感；語音直接以音訊 token 串流進模型。OpenAI 重寫了推論堆疊與連接模型與電腦的軟體。
- 互動：模型可在螢幕上疊加圖形、文字與標註（例如圈出要點的按鈕教你用圖層遮罩）；可邊聽邊開始執行第一步；使用者移動滑鼠即優先接管，Esc 兩次或快捷鍵可立即停止；寄訊息、永久刪檔等動作會暫停數秒請使用者確認。
- 數據（自報，對照模型為 GPT-6.1 Terra Fast tier）：回應時間 17×／26× 快；OSWorld 2.1 每題約 2 分鐘（舊 11 分鐘），人類中位數 1.6 小時。
- 安全：即時檢查模型將說／做的內容，不安全就阻擋；不保存螢幕影像、影片或麥克風音訊，僅在安全檢查觸發時可能保留對話轉錄、螢幕文字摘要與動作紀錄。詳見 GPT-6.1 Terra system card 附錄。
- 可用性：macOS ChatGPT app，Pro 使用者（EEA、英國、瑞士除外）與全球 Business Premium；Windows 與上述地區「稍後」。用量計入 ChatGPT／Codex 額度：Pro 100 約 5 小時／週、Pro 200 10 小時、Pro 500 Default 25 小時（Fastest 2.7 小時）、Business Premium 5 小時。
- 限制：仍受網頁／App 回應速度與部分 App 的操作頻率限制。

## 出現的術語
- Computer use：模型看螢幕並操作滑鼠鍵盤。
- OSWorld：桌面軟體任務的 agent 基準。

## 可能相關的 wiki 頁面
- [[gpt]]、[[openai]]、[[llm-agent]]、[[tool-use]]、[[multimodal]]、[[benchmark]]
