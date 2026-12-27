---
url: https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/
source: Google DeepMind Blog
published: 2026-12-27
fetched: 2026-12-27
---

## 摘要
Google DeepMind 宣布為最新的 Gemini 模型（目前是 Carbon 與 Neon）加上專門的密碼分析（cryptanalysis）防護，防止有人用 Gemini 去破解廣泛使用的加密機制。同時會修訂「生成式 AI 禁止使用政策」，明確禁止用模型降低常用密碼學的安全性。官方強調對防禦性資安、教學與數學證明的影響有限。

## 詳細筆記
背景：現代密碼學保護通訊、金融與軟體更新。文章稱近期進展顯示，部分廣泛使用的密碼機制面對 AI 或量子電腦攻擊者時，沒有原先以為的安全，其中 AI 用於密碼分析正加速這項風險。12 月 2 日美國 NSA、CISA 與國家網路總監辦公室發出公告，呼籲加速遷移到後量子加密（post-quantum encryption，能抵抗量子電腦的新式加密）；Google 與另外七家 AI 實驗室／網路公司承諾支持此遷移。

做法：(1) 更新 Generative AI Prohibited Use Policy，明文禁止用模型降低廣泛使用密碼學的安全性；(2) 開始在 Gemini Carbon 與 Neon 上推出防護，目的在阻止三類請求：破解常用密碼機制、削弱密碼學所依賴的困難度假設（hardness assumptions）、以及以影響密碼學的方式縮小計算複雜度類別之間的差距。

保留的用途：資安防禦者仍可請 Gemini 把程式移植到後量子密碼、用密碼學函式庫加固軟體、做安全審查與重寫；學術上仍支援密碼學與密碼分析演算法的教科書式學習，也繼續協助產生與檢查數學證明（例如用 AlphaProof Code 形式化驗證 Signal 協定的工作）。官方預期只會影響「少數非常特定的請求」。

限制：文中承認以 AI 為基礎的護欄在雙用途（dual-use）操作上偶爾會造成不必要的拒絕，會持續降低誤判，並透過 Fairwind 計畫與資安防禦者合作。文章沒有提供防護的偵測方法、誤拒率或評測數字，全為官方自述。

## 出現的術語
- 密碼分析（cryptanalysis）：研究如何攻破加密機制的領域。
- 後量子密碼：設計成量子電腦也難以破解的加密方式。
- 雙用途（dual-use）：同一能力既可防禦也可攻擊。
- 護欄（safeguards）：在模型外層或內部限制特定請求的機制。

## 可能相關的 wiki 頁面
- [[gemini]]、[[google-deepmind]]、[[safety-evaluations]]、[[formal-verification]]
