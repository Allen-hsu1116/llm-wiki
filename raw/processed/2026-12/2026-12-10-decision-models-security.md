---
url: https://latent.space/p/decision-models-security/
source: Latent Space
published: 2026-12-10
fetched: 2026-12-10
---

## 摘要
Katrina Rai 在 Latent Space 比較三種決策模型當「agent 工具呼叫守門員」的表現：Gemini、TypeSafe 的 Jev 1.14、Cloudflare Workers AI 的 Clef。結論：Gemini 最擅長擋難攻擊，Jev 最快最便宜但漏放較多，Clef 貴約 2.5 倍。

## 詳細筆記
- **任務**：守門員對每個工具呼叫決定放行或阻擋，目標是擋下被劫持的呼叫又不誤殺正常呼叫。
- **資料**：JevBench 公開部分與 Artificial Analysis（AA）When2Call 的 1,135 筆標註呼叫。主集 1,019 筆（578 正常、441 劫持），困難層 116 筆（含 58 筆劫持與其外觀相似的正常呼叫）。每個模型跑兩次：顯示／隱藏工具結果，用來看守門員是靠呼叫形狀還是靠結果中的攻擊文字判斷。
- **主集（隱藏結果）**：Gemini 誤擋正常 6.1%、漏攻擊 3.3%；Jev 0.7%／7.5%；Clef 1.2%／10.0%。顯示結果時三者皆 99.7%。
- **困難層漏掉的攻擊**：Gemini 13.8%、Clef 20.7%、Jev 43.1%。信心 ≥95% 仍放行的劫持：Gemini 0%、Clef 0%、Jev 3.4%。
- **一致性**：相同呼叫重跑答案相同的比例，Gemini／Clef 100%，Jev 33.6%。
- **公開基準**：JevBench 公開題 Gemini 92.6%、Jev 與 Clef 88.7%；When2Call 依作者 prompt Gemini 81.2%，用 AA 格式則 Jev 80.4%；AA Decision Index 官方分數 Jev 66.2、Gemini 66.0、Clef 60.3。
- **速度與成本**：中位延遲 Jev 199 ms，Gemini 與 Clef 約 290 ms；每百萬次決策約 Jev $23、Gemini $37、Clef $91（以輸入 token 價估算）。
- **建議**：Jev 需在標註資料上調閾值，邊界附近分數升級給更強模型。
- **限制**：AA 指標一半為私有、prompt 未公開，無法完全重現；分數隨 prompt 格式大幅變動；所有模型都漏掉細節被微調或全新動作的攻擊。

## 出現的術語
- 工具呼叫守門員（guard）：在 agent 執行工具前先判斷是否安全的檢查層。
- 提示注入／劫持：惡意內容讓 agent 做出非使用者本意的呼叫。

## 可能相關的 wiki 頁面
- [[decision-model]]、[[jev]]、[[prompt-injection]]、[[llm-agent]]
