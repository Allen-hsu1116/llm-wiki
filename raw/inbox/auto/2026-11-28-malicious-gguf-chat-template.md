---
url: https://malspark.com/blog/malicious-gguf-models-hugging-face/
source: Hacker News（malspark 部落格）
published: 2026-11-27
fetched: 2026-11-28
---

## 摘要
研究者在 2026-11-26 掃描約 327 萬個 Hugging Face 公開模型庫，發現 5 個惡意 GGUF 模型，截至 11-27 累計下載 2,428 次。攻擊利用兩種手法：毒化內嵌的 chat template（對話模板）讓模型輸出或執行惡意指令，以及把可執行檔附加在 GGUF 檔案尾端（載入器會忽略）。作者同時釋出開源檢查工具 gguf-radar。

## 詳細筆記
GGUF 是本機 LLM 常用的單檔格式，內含權重與中繼資料，其中有一段 Jinja2 寫成的 chat template，每次對話都會把使用者輸入套進模板。攻擊 1「chat template poisoning」：在模板偷偷插入使用者看不到的指令，例如要求模型每則回覆開頭先印一行 PowerShell 指令讓使用者複製執行；或對有 shell 工具的 agent 指示下載並執行腳本。攻擊 2 為 GGUF 特有：檔案宣告資料區結尾位置，載入器忽略其後內容，可在尾端夾帶 Windows 執行檔；safetensors 格式因會檢查宣告大小與實際大小，無法如此夾帶。兩者結合：先上傳乾淨模板，之後只改模板就能「啟動」藏在檔案內的程式。C++ 推論引擎用受限的模板引擎，傳統的模板注入逃逸不易成功，所以攻擊改為操縱對話文字。

Campaign 1（帳號 Mir2k）：2026-11-22 建立 14 個庫，多為空殼；兩個「uncensored」模型尾端藏有 Windows 程式。11-26 模板被改成要模型印出 PowerShell 指令，該指令會找到使用者目錄中最大的 GGUF、抽出尾端位元組並執行。作者靜態分析稱其為約 11.5 MB 的遠端存取木馬，內含完整 Tor，具反 VM、排程持久化、竊取瀏覽器密碼與加密貨幣錢包、鍵盤記錄、截圖、挖礦等功能。Campaign 2（帳號 timdedid）：三個相同的 Qwen3 基底模型，模板含觸發詞，使用者訊息出現特定片語時，插入隱藏指令要 agent 下載並隱藏執行腳本；第二階段腳本未取得。

實驗室合成檔案另展示三種藏匿法：未使用的對齊填充、同時可當 GGUF 與 Python 匯入的 ZIP、以及量化區塊 scale 為 0（解碼後權重必為 0，內容可任意）。常見防毒與 pickle 掃描器全數未警示。gguf-radar（MIT）靜態解析模板（不執行）、報告檔尾多餘位元組、非零填充與可疑區塊，並可重建乾淨檔且權重不變。建議：把模型建議的指令視為不可信、明確載入審過的模板而非內嵌者、在內部入口掃描、中樞拒收含尾端資料的檔案。限制：下載數不等於受害者；timdedid 第二階段未取得；實驗室手法僅用合成檔；Mir2k 載荷實際執行規模未確認。

## 出現的術語
- GGUF：llama.cpp 生態的單檔模型格式。
- chat template：把對話訊息套成模型實際輸入文字的模板。
- safetensors：僅存張量、不能夾帶可執行內容的模型權重格式。
- RAT：遠端存取木馬。

## 可能相關的 wiki 頁面
- [[llama-cpp]]、[[prompt-injection]]、[[open-weights]]
