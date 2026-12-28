---
url: https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer
source: Hacker News（Fred Gao「Inside China」轉載英譯）
published: 2026-12-28
fetched: 2026-12-28
---

## 摘要
DeepSeek 負責 kernel（GPU 底層運算程式）開發的研究員劉胜与寫了年終長文，Fred Gao 以 AI 輔助譯成英文。文中談 AI 已開始接手他自己的本行、「大睡理論」、遞迴自我改進（RSI）會把人逐步移出 AI 研發流程，以及他為何仍選擇留在 DeepSeek 並偏好開放模型路線。這是個人觀點文，不是技術報告。

## 詳細筆記
- **作者背景**：北大 Weiming 超算隊前隊長，2025-04 加入 DeepSeek，負責 DeepSeek V4.1 的主要 attention kernel。2026 上半年他把自己寫的 Huawei 平台 attention kernel 的張量運算單元使用率推到 98% 以上；下半年 AI 先接手 kernel 開發的周邊工作，後來連核心的設計與實作也開始被取代。
- **現在的工作**：審閱 agent 的執行軌跡、產生訓練資料、整理 skills、給回饋，教模型寫 kernel，明知這會讓自己的專長過時。
- **「大睡理論」**：網路流行說法——模型進步太快（文中提到 GPT 6.3 Astra 到 GPT Ada 只隔十天），不如好好睡覺等更強的模型。他反駁：現在的工作幾個月後模型就能輕鬆做完，但若現在不做，那些「未來的模型」就不會出現，所以不能睡。
- **對 RSI 的看法**：他預期 2027 年 RSI 的飛輪持續轉動，人類逐漸被移出 AI 演進鏈；「有人在迴圈裡的地方就是進化速度的瓶頸」。作者還預期 AI 會一個產業接一個產業地改造，並說未來許多工作的本質會變成「產生訓練資料」。
- **對產業格局的描述**：Anthropic 把對中國的「知識禁運」擴大到全人類；Google 沉寂後重回前段班；OpenAI 看似中立但持續提升能力；中國模型努力把差距維持在幾個月到半年；算力差距越來越大。他認為少數公司的封閉壟斷可能造成類似《Cyberpunk 2077》的反烏托邦（9 月他的前一篇文章對 Anthropic 措辭很重，此屬作者主觀立場）。
- **為何留下**：希望模型進步最終轉化為一般人生活品質的提升，他覺得 DeepSeek 的理念最接近；相信開源模型對人類進步的前景較大。
- **譯者評論**：Fred Gao 認為美中 AI 競賽是長期賽局，互相圍堵只會加強對方自立的決心，並引用冷戰的「安全困境」。
- **限制**：全為個人主觀陳述，沒有可驗證的技術數字（除 98% 利用率自報）；譯文為 AI 輔助。

## 出現的術語
- kernel：在 GPU 上執行的底層運算程式，決定矩陣運算跑多快。
- attention kernel：實作 attention 這個核心運算的 kernel。
- RSI（recursive self-improvement）：AI 參與改進下一代 AI，形成加速迴圈。
- 大睡理論：等更強的模型出現、不必現在努力的玩笑說法。

## 可能相關的 wiki 頁面
- [[deepseek]]、[[open-weights]]、[[llm-capability-inflection-points]]
