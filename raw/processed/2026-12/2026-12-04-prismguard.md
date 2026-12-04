---
url: https://arxiv.org/abs/2612.06137
source: Hugging Face Daily Papers
published: 2026-12-04
fetched: 2026-12-04
---

## 摘要
PrismGuard 是 tool-using agent 的執行期防護：不吐文字判決，而是用小模型一次前向計算輸出結構化風險訊號，再由可編輯的確定性規則決定放行或封鎖。聲稱在多項基準提升安全性、延遲僅 138.7 ms。（讀 arXiv HTML 前 100K 字元）

## 詳細筆記
問題：既有執行期監控器要不是把整段愈來愈長的對話塞給監控模型（或固定截斷而丟掉早期使用者限制，造成誤報），就是逐 token 生成判決、慢且綁死單一封鎖策略。
方法三段：(1) State Tracker：增量摘要器把已確認歷史分成兩個隔離欄位——Task Intent（只由 user 角色訊息更新，存目標與限制）與 Execution Environment（動作進度與標註來源的外部觀察）；待執行的工具參數原樣傳遞，避免收件人、路徑、數字被摘要掉。(2) Signal Guard：Qwen3.5-4B 加 LoRA，對有型別的安全問題一次前向計算打分、不解碼任何 token；核心三問為使用者意圖是否有害、此呼叫是否跟隨不受信任的外部文字、操作風險嚴重度。訓練用交叉熵加 Brier 懲罰以得到校準機率。(3) 確定性策略規則（Strict／Balanced／Permissive）合併訊號成 Allow／Block，改嚴格度不必重訓，也可追加新問題適應新領域。
結果：TS-Bench 最高 F1 91.02%；多步驟 STAC 攻擊 85.33%，比 ShadowMem、StepGuard（約 74.7%）高逾 10 點。PrivacyLens 零重訓只加三個隱私問題即 F1 75.13%、FPR 10.73%。閉環 agent：AgentDojo 攻擊成功率 36.58%→8.26%（良性效用 89.41%）；AgentDyn 36.36%→15.19%（效用 56.86%）。Guard 平均等待 138.7 ms，宣稱比基線快 5.2–115 倍。純獎勵 GRPO 訓練在 STAC 崩壞（F1 9.09%）。
限制：State Tracker 是凍結的提示模型，可能漏掉早期限制，未測適應性注入；同步狀態壓縮每次 5.8–7.9 秒；只管工具呼叫，不管自然語言輸出；AgentDyn 仍有殘餘攻擊。

## 出現的術語
- Prompt injection：把惡意指令藏在模型讀到的內容
- Brier 分數：衡量機率預測校準程度的損失
- LoRA：只訓練小型附加矩陣的微調法
- GRPO：一種強化學習演算法

## 可能相關的 wiki 頁面
- [[prompt-injection]]、[[llm-agent]]、[[honeytoken]]、[[lora]]
