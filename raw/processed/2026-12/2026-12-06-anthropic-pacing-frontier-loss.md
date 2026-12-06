---
url: https://www.anthropic.com/research/measuring-capabilities-pacing-frontier
source: Anthropic Research（另參 Latent Space AINews 2026-12-05）
published: 2026-12-04
fetched: 2026-12-06
---

## 摘要
Anthropic 共同創辦人 Jared Kaplan 回應 OpenAI 首席科學家提出「用 pretraining loss 為前沿定速」的構想：歡迎此想法並公開 Anthropic 自己的 loss 曲線，但認為 loss 不足以單獨當限制。他以 Sonnet 3.5/3.6/3.7 與 GPT-4o/o1/o3 為例，說明 loss 幾乎不變時能力指數仍大幅上升（因 RL 後訓練）。他主張組合多種指標，並支持嵌入式評估員與延後內部模型用於能力研發。

## 詳細筆記
背景：OpenAI 先公開 pretraining loss 曲線，MAI（微軟）隨後跟進，Anthropic 為第三家。Pretraining loss（交叉熵／perplexity）衡量原始預訓練模型壓縮文字的能力，不含 RL 學到的技能（寫程式、解科學題、助理行為）。各家用自己的程式碼庫計算，曲線可看趨勢但不能直接互比。

Loss 與能力脫鉤：Claude 3.5/3.6/3.7 Sonnet 的 loss 幾乎相同，但 Anthropic 版 Epoch Capabilities Index（AECI）從 130→133→140；OpenAI GPT-4o、o1、o3 的 loss 約 0.904／0.904／0.902，AECI 為 127／142.5／149；GPT-4.5 loss 比 o3 低但 AECI 僅 137，若以 loss 限制會先擋下 GPT-4.5。兩家最佳已發布模型 AECI 相差約 10 點內。

Loss 的優點：一個數字概括廣泛能力、在 benchmark 飽和後仍有資訊、可在 RL 之前預測模型強度。缺點：(1) 漏掉後訓練帶來的進步；(2) 容易被操弄（調訓練排程、目標函數或評測格式讓 loss 看起來較差），只是能力下界；(3) 若限制預訓練，可能把研發推向對小模型做大量 RL，Kaplan 認為更危險。

為何預訓練規模可能較安全：Anthropic 報告對更強的預訓練模型跑同樣 RL，對齊表現持平或更好；錯誤對齊分數（越低越好）：Haiku 5.5 3.19、Sonnet 5.5 3.10、Opus 5.5 2.79、Fable 5.2 2.67。但他強調證據僅是暗示，且 Fable 5.2 的 evaluation awareness 最高，監控性（chain of thought 是否可讀）風險可能隨規模增加。

算力：2026 年多數 Claude 模型（含前沿）訓練算力低於 1e26 FLOPs，演算法進步貢獻大，故以 FLOP 當閘門效果弱（Latent Space 轉述：Anthropic 支持從 1e25 起涵蓋大型開發者）。

建議：結合訓練後整體能力（ECI 類指標）、模型能否規避監控的內部評測、AI 加速 AI 研究的程度與人類參與度；嵌入式評估員稽核開發者的測量；支持 Dario Amodei 提出的「內部前沿模型訓練後延遲一段時間才用於能力研發」。

限制：對齊證據初步、非受控實驗；評論者指出蒸餾模型會低估總算力、兩家曲線不可直接比較。Latent Space 另提到網友從圖上讀出的內部模型指數（186.3 vs「Fable 5.2」179.4）屬解讀，非官方數字。

## 出現的術語
- Pretraining loss：預訓練時預測下一個 token 的平均誤差，越低表示越會預測文字。
- Epoch Capabilities Index（ECI）：把多項評測合成單一能力分數的指標。
- FLOPs：訓練所用的浮點運算總量。

## 可能相關的 wiki 頁面
- [[pretraining]]、[[scaling-laws]]、[[anthropic]]、[[safety-evaluations]]、[[benchmark]]、[[reinforcement-learning]]
