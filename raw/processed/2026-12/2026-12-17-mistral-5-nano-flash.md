---
url: https://mistral.ai/news/mistral-5/
source: Mistral News
published: 2026-12-17
fetched: 2026-12-17
---

## 摘要
Mistral 發表 Mistral 5 家族的預覽版，含兩個開放權重 MoE 模型：Nano（約 95B 總參數、7B 啟用）與 Flash（約 422B 總參數、24B 啟用）。預訓練與 NVIDIA Nemotron 團隊合作，後訓練由 Mistral 負責。官方主打「以小搏大」與低價；數據幾乎都是廠商自報。

## 詳細筆記
- **模型**：Nano 95B／7B 啟用，可在單張 NVIDIA Hopper GPU 上跑；Flash 422B／24B 啟用。皆為 mixture-of-experts，支援文字、多模態輸入、agent、推理與程式。文章未給 context window 長度與細部架構。
- **訓練**：與 NVIDIA 的 Nemotron 預訓練團隊（Nemotron Coalition、DSX AI Factory 平台）合作預訓練；Mistral 做 post-training。
- **成績（自報）**：Artificial Analysis Intelligence Index——Flash 40.4、Nano 35.6，宣稱開放權重前五名中有兩個是 Mistral 5。內部 coding 評測（200 個取自自家 monorepo 已合併 PR 的可驗證任務）：Devstral 2 為 6%、Mistral Large 4（10 月）60%、Flash 77%；Nano 勝過 Large 4 且快 15 倍以上。Surge AI 盲測勝率：Flash 對 Kimi K3.1 為 68%、對 DeepSeek-Flash-4.1-1214 為 64%。多輪 agent 內部基準（301 題）Flash 比 Large 4 高 45 個百分點。前端設計（100 題）Flash 勝過 Kimi K3.1 Pro 與 Claude Haiku 5.5。CritPt 困難子集 Flash 為開放模型最佳，並宣稱高於 Claude Fable 5.1。Cyber Index Nano 與開放模型最高分並列。
- **安全**：宣稱在 CyberSecEval 4、StrongREJECT、JailbreakBench 上拒絕惡意資安請求的比例高於任何開放前沿模型；攻擊性資安（紅隊、滲透）僅開放給通過 KYC 的夥伴。
- **取得與價格（每百萬 token，預覽）**：Flash 輸入 $0.21、快取輸入 $0.025、輸出 $0.60；Nano 輸入 $0.105、快取 $0.0125、輸出 $0.30。權重在 Hugging Face，另有 OpenRouter 與 Mistral 平台；Mistral Vibe 付費用戶可用。
- **授權**：Mistral Ecosystem Open-Weight 5，修改版 MIT：一般免費使用，但對年收入龐大者與模型代管商有限制；允許測試與跑 benchmark。
- **限制**：仍是預覽；多數基準為內部或未公開測試集，無獨立驗證；Nano 在多項落後 Flash。

## 出現的術語
- MoE：把模型切成許多「專家」子網路，每個 token 只啟用一部分，所以總參數大但每次計算量小。
- Active parameters（啟用參數）：每個 token 實際參與計算的參數量。
- KYC：Know Your Customer，身分審核。

## 可能相關的 wiki 頁面
- [[mistral]]、[[mixture-of-experts]]、[[open-weights]]、[[deepseek]]、[[kimi]]
