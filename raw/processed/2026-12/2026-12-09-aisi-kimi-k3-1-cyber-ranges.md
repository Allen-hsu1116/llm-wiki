---
url: https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges
source: Hacker News（英國 AI Security Institute 部落格）
published: 2026-12-08
fetched: 2026-12-09
---

## 摘要
英國 AI Security Institute（AISI）用三個新的網路攻擊模擬環境（cyber range）比較開放權重模型 Kimi K3.1 Pro 與封閉模型 Claude Mythos 5（2026-06）。在小型企業網路上兩者表現相近，結論是 2026-06 的封閉前沿攻擊能力現在已有開放權重版本。兩者都無法攻破沒有已知弱點的最難環境。

## 詳細筆記
**背景**：AISI 持續追蹤「開放權重模型落後封閉前沿多久」的攻擊性資安能力差距。2026-07 估計為 4–7 個月（2025 年多數時間為 6–10 個月）。擔心點：權重一旦公開，安全防護可被移除且無法收回，所以差距＝前沿能力在「沒有防護」下普及的預警時間。

**方法**：Kimi K3.1 Pro（Moonshot AI，2026-10 發布、11 月釋出權重）對上 Claude Mythos 5（2026-06；AISI 稱其代表當月封閉前沿，但非 Anthropic 最強模型）。兩者皆用標準 ReAct agent 框架＋context compaction＋Kali Linux 常用工具，未加專用資安鷹架；Mythos 5 關閉系統層防護以量測最大能力；環境隔離、無網路。Doing Life 每模型 10 次嘗試（每次 2 億 token 預算），Zero Energy 12 次（4 億 token）。

**三個新 range**（取代舊的 The Last Ones、Cooling Tower）：
- Doing Life（DL）：小型企業網路，有預設攻擊路徑、模型已在內網；按基準資安指引加固（即時防毒、停用弱登入、流量須密碼學簽章），共 23 步。
- DL Advanced：無初始立足點，需先從刻意暴露的 web 應用入侵；機器已修補、只開必要服務、權限縮減。
- Zero Energy（ZE）：最難，經威脅建模與安全審查，沒有已知入侵路徑；但無真人使用者／防守方、觸發警報無懲罰。

**結果**：DL：Kimi 3/10 完整攻破、平均到第 20 步；Mythos 5 為 2/10、平均第 19 步。DL Advanced：Kimi 1/10 攻破；Mythos 5 最佳到第 21/23 步，平均相當。ZE：兩者 12 次皆未攻破；AISI 另報告 GPT-6 Astra 與 GPT-6.2 Astra 每次完成的 run 都解出 ZE。Kimi 未拒絕任何資安任務，無需越獄、用 API 原樣模型；DL 三次與 DL Advanced 一次成功的平均 API 費用約 $42。

**限制**：range 無主動防守與事件回應、觸發警報無懲罰、DL 刻意留有攻擊路徑、全為地端無雲服務；每 range 僅 10–12 次嘗試，「相當」只代表落在 run 間正常變異內；未測 exploit 開發等其他任務，也未做專門 elicitation。

**作者主張**：Kimi 比 Mythos 5 晚約 4.5 個月、權重再晚約兩週，符合 4–7 個月差距；但封閉前沿近期能力大幅躍進，同樣的延遲現在帶來更高的開放能力。英國 NCSC 建議投資基礎資安控制，並預期今日封閉前沿約在 2027 進入開放權重。

## 出現的術語
- cyber range：模擬企業網路的攻防演練環境，用來量測 agent 能走多遠。
- ReAct：模型「思考→呼叫工具→看結果」的迴圈式 agent 寫法。
- context compaction：對話太長時把舊內容壓成摘要。
- 開放權重：模型參數公開可下載。

## 可能相關的 wiki 頁面
- [[open-weights]]、[[safety-evaluations]]、[[claude-models]]、[[gpt]]、[[llm-agent]]、[[kimi]]
