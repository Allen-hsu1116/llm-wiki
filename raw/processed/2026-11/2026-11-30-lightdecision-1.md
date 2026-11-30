---
url: https://arxiv.org/html/2611.37375
source: Hugging Face Daily Papers
published: 2026-11-27
fetched: 2026-11-30
---

## 摘要
LightDecision-1 是 4B 與 27B 的開放詞彙多模態決策模型家族（Qwen3.5 骨幹）：單次前向輸出所有選項的機率，選項間以 set-attention 互相比較，並以校準導向的強化學習訓練。（已讀全文前 100,000 字，末段未讀。）

## 詳細筆記
動機：視覺 agent 需要快速決策，現有單次（System-1）決策模型有三個問題——借用預訓練詞表 token 輸出機率，扭曲視覺語意並帶 token 偏見；對選項強加順序或各自獨立評分，無法比較候選；選項多時長 prompt 稀釋注意力。

架構：視覺狀態與查詢編碼成共用前綴，每個選項各自一條分支；各選項最後隱藏狀態投影到 512 維決策空間，再通過兩層 pre-norm set-attention（無位置編碼、跨選項共用參數），以雙線性讀出對查詢打分，softmax 成機率。因此對選項順序置換等變，且選項數可變。每個決策（單一答案或多個合理答案）都轉成目標分布。

訓練：SFT（交叉熵，約 116K 例）→ RLCD（校準導向 RL，約 126K 例，多為軟標籤），使用嚴格適當評分規則（平方誤差＋對數項），加 KL 懲罰貼近 SFT 參考模型；視覺編碼器全程凍結。資料以 OpenJevData-140K 為主，加公開 VQA／偏好資料及機器人、遊戲軌跡。

結果（自報）：27B 在 GameWorld 進度 41.33%／成功 17.65%、EmbodiedBench-Habitat 成功 48.67%，並在 GameWorld、EmbodiedBench、InfographicVQA 排第一；選項輪轉下 0 次選擇翻轉（基線最多 12/48）；訓練最多 77 選項，ALFRED 可處理 305 選項；共用前綴使 128 選項時加速 1.60×（4B）／2.70×（27B），長文字狀態可達 4.70×／11.03×。限制：長視野與視覺複雜環境仍弱。

## 出現的術語
- set-attention：對「集合」做注意力，不依賴元素順序
- 嚴格適當評分規則：預測機率與真實頻率吻合時分數最佳的損失函數
- 校準：模型說 70% 時實際約 70% 為真

## 可能相關的 wiki 頁面
- [[decision-model]]、[[jev]]、[[vllm-semantic-router]]、[[attention]]、[[reinforcement-learning]]、[[multimodal]]
