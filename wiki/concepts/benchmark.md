---
title: 基準測試 (Benchmark)
type: concept
tags: [evaluation, benchmark, contamination]
prerequisites: [pretraining, llm-agent]
sources: [raw/processed/2026-12/2026-12-25-rsibench.md, raw/processed/2026-12/2026-12-18-lies-damned-lies-ai-benchmarks.md, raw/processed/2026-12/2026-12-12-search-engine-bench.md, raw/processed/2026-12/2026-12-05-mmm-bench.md, https://arxiv.org/abs/2501.14249, https://arxiv.org/abs/2310.06770, https://arxiv.org/abs/2404.07972, https://arxiv.org/abs/2502.14425, https://arxiv.org/abs/2406.04244, https://epoch.ai/blog/what-does-osworld-tell-us-about-ais-ability-to-use-computers]
updated: 2027-01-01
---

# 基準測試 (Benchmark)

> 先備知識：[[pretraining]]（模型從大量文字學習的階段）、[[llm-agent]]

## 一句話說明
Benchmark 是一組固定的題目加上自動評分方式，用來把「這個模型有多強」變成可以比較的數字，作用像軟體世界的標準化測試套件。

## 為什麼需要它（它解決什麼問題）
LLM 的輸出是自然語言，沒有像函式回傳值那樣明確的對錯。要判斷新模型是否比舊模型好、是否值得升級、訓練改動有沒有效，都需要一把「共同的尺」。Benchmark 提供：
- 可重複：同樣題目、同樣評分，不同模型可直接比較。
- 可量化：用準確率、通過率等數字追蹤進步。
- 可溝通：廠商發表新模型時，用幾個知名 benchmark 的分數快速說明定位。

## 怎麼運作
結構上很像單元測試或 CI：

```
for task in benchmark.tasks:
    output = model(task.prompt)          # 或讓 agent 在環境中操作
    passed = task.grader(output)         # 比對答案、跑測試、或檢查系統狀態
score = passed_count / total
```

常見的評分方式有三種：
1. **答案比對**：選擇題或有標準答案的問答，直接比字串或選項。
2. **執行驗證**：像寫程式或操作電腦的任務，用測試或檢查腳本判定是否成功。
3. **模型當裁判**：開放式回答由另一個 LLM 打分（便宜但有偏差）。

### 幾個代表性例子
- **Humanity's Last Exam (HLE)**：2025 年 1 月發表，共 2,500 題，由各領域專家出的封閉式學術題，目標是在舊 benchmark 被刷到接近滿分後，仍能拉開前沿模型的差距。論文指出當時最強模型的準確率與校準（模型對自己答案的信心是否準確）都偏低。（來源：arxiv 2501.14249）
- **SWE-bench**：2023 年 10 月發表，從 12 個熱門 Python 開源專案挑出 2,294 個真實 GitHub issue，要求模型產生修補程式，並用專案原有的測試判定。發表時最佳的 Claude 2 只解決 1.96%。（來源：arxiv 2310.06770）
- **OSWorld**：2024 年 4 月發表，在真實電腦環境中測 [[llm-agent]] 操作桌面與網頁應用，共 369 個任務，每題有執行式評分腳本；人類約完成 72%，當時最佳模型約 12%。（來源：arxiv 2404.07972）

這三者的進步速度也是觀察 [[llm-capability-inflection-points]] 的素材：SWE-bench 從不到 2% 到後來成為評測 coding agent 的主流指標。

## 優點與代價
優點：便宜、可重複、可自動化，是研發迭代的基本工具。

代價與常見陷阱：
- **資料污染 (contamination)**：若 benchmark 的題目或答案出現在模型的訓練資料裡（網路爬取的語料很容易包含），模型可能是「背答案」而不是真的會。這就像考生事先拿到考卷。文獻把污染分為文字層級、文字加標籤、經改寫擴充、以及整個 benchmark 層級等類型；對策包括偵測重疊、保留不公開的測試集、以及持續更新題目的動態 benchmark。（來源：arxiv 2502.14425、2406.04244）
- **飽和 (saturation)**：分數逼近上限後便失去區分力，所以才需要 HLE 這類更難的新題庫。
- **廠商自報的限制**：發表新模型時，公布的數字通常由廠商自己選擇 benchmark、設定（是否允許用工具、嘗試次數、提示寫法）並執行，不一定可被第三方重現。同一個 benchmark 在「含工具」與「不含工具」下分數可差很多，比較時要看條件是否一致。
- **benchmark 本身有品質問題**：Epoch AI 對 OSWorld 的評論指出，不少任務其實很簡單、幾乎一半不太需要 GUI 互動，且結果隨版本不穩定。OSWorld 後來也推出 Verified 修正版。（來源：epoch.ai 文章）
- **Goodhart 定律**：指標一旦成為目標，就不再是好指標；模型被針對性優化後，分數進步未必等於實際能力進步。
- **範圍有限**：分數高不代表在你的真實工作中可靠，還需要自己的評測集。

## 與相似方法的比較
- **Benchmark vs [[safety-evaluations]]**：前者測「能力有多強」，後者測「會不會做出危險或不該做的事、防護是否被繞過」。兩者方法類似（固定題目＋評分），但安全評測常含紅隊（刻意攻擊）與自適應對手，而且被測的是風險而非分數越高越好。
- **Benchmark vs 人類偏好評比**：後者讓人比較兩個回答，較貼近主觀體驗，但成本高、有風格偏差。
- **Benchmark vs 自家評測 (evals)**：針對你自己應用情境寫的測試集，通常比公開 benchmark 更能預測上線表現。

## 實例
- 2026-12-29 — webProgramBench：要 agent 從零重建 40 個有狀態網站，同時驗介面／服務／資料庫三層；最佳 GPT-6.3 Astra 僅 41.02%，只驗介面會高估（53.85% vs 三層 27.06%）。另 Grok 5 由 Artificial Analysis、SemiAnalysis GDPx 等第三方評分（見 [[grok]]）。
- 2026-12-23 — RSIBench（arXiv:2612.41450）：測 agent 能否在權重凍結下改寫自己的 harness。100 題四領域（Terminal／Environment Learning／SWE／Science），訓練與 held-out 各半；五輪、通過閘門才接受修改。七個模型 held-out 都正向（+0.55 到 +8.33 pp，平均 +3.75），但單一搜尋、held-out 僅 8–15 題、基線波動大，作者強調須用 held-out 評估（自報）。見 [[agent-harness]]。
- 2026-12-23 — WebsiteBench（論文）：70 個全端網站、46,916 個隱藏測試，要求 agent 僅經瀏覽器探索後重建可離線執行的網站；最佳 Claude Opus 5.5 通過 26.1%，Browser 層（有狀態流程）僅 21.8%，顯示探索與實作脫節（廠商外研究，作者自報）。見 [[llm-agent]]。
- 2026-12-18 — Hamel Husain〈Lies, Damned Lies, and AI Benchmarks〉：彙整稽核，指 Terminal-Bench 4 補上未寫明規則後某模型 63%→89%、LiveMCPBench 同設定重跑分數 58–77%、Epoch AI 評 19 個基準中 12 個 Flawed；評分器漏洞、重複文件、agent 抄答案；基準作者常販售資料給被排名的實驗室。建議讀 agent trace 並自建評測（第三方彙整，數據未逐一核對）。
- 2026-12-10 — Search-Engine Bench（arXiv:2612.16984）：47 個容器化任務測 coding agent 能否建出搜尋引擎；兩階段評測（公開驗證集開發、私有查詢＋合規稽核計分），14 組合中 Fable 5.2＋Claude Code 52.7 最高、開放權重皆 <30；四瓶頸含「對公開驗證集過擬合」，正是基準設計要防的問題（自報；見 [[claude-models]]、[[kimi]]）。
- 2026-12-04：Artificial Analysis 發布 Intelligence Index v5，約 60% 權重來自私有測試集或隱藏答案的評測（防止實驗室針對公開基準優化），分 coding／science／knowledge work／general 四領域等權重；強調 agent 評測須同時看輪數、context 重用與總成本，且比較模型要控制 harness（節目說明頁，無具體分數）。見 [[ergo]]。
- 2026-11-09，Anthropic 發表 Claude Fable 5.2 / Mythos 5.2，自報 FrontierCode 2.0 49.1%、OSWorld 2.1 89.3%、HLE（含工具）74.2%；這些為廠商自報，條件（尤其是「含工具」）會影響可比性。見 [[claude-models]]。
- 2025-01-24 HLE 發表時，前沿模型準確率偏低；HLE 論文頁面到 2026 年仍持續修訂版本。
- 2023-10 SWE-bench 發表時最佳 1.96%，其後成為 coding agent 發表時的標準指標。
- OSWorld 2025-07-28 推出 Verified 版修正題目；2026-06 另有 OSWorld 2.0 論文（108 個長流程工作任務）。

- 2026-11-25，**OS-Omni**（arXiv:2611.34232，投稿 NeurIPS 2026）：跨 Windows、Ubuntu、macOS、iOS、Android、Web 六個平台的「長流程電腦操作」基準。v1 含 300 題（每平台 48 題＝288 題，加 12 題「桌機＋Android 手機」跨平台流程），以最終狀態是否正確（可執行的評分器）判分，涵蓋帳號、購物車、預算、行事曆、訊息等有持久狀態的服務；人類平均需約 67.5 步，OSWorld 參考題僅約 15 步。最強的受測 agent（Claude Opus 5.5）平均成功率 68.5%，人類參考 77.3%；在 Linux 上前沿模型超過人類，但在 iOS 與 macOS 落後超過 25 個百分點。作者結論是現行 agent 離「跨平台穩健的長流程電腦操作」仍遠。（論文自報，取自 arXiv 摘要頁。）→ [[llm-agent]]
- 2026-11-25，**VBVR-Pro-Bench**（500 題、五類視覺推理、符號化標準答案、規則式評分器）被「Solve Vision with Code」用來比較 coding agent 與影片生成模型：agent 全面領先（見 [[multimodal]]）。
- 2026-11-23，Import AI 482 介紹兩個新基準：AscendGYM（測 agent 能否優化華為 Ascend NPU 的底層 kernel；受測者中 Claude Opus 5 得分最高）與 LLNL 的 SciResearch-Eval（測 agent 設計實驗並以誠實的 95% 區間回報結果；僅 GPT-6 Astra 與 Claude Fable 5.2 在預設設定下可靠）。（Import AI 轉述，未直接核對原論文。）
- 2026-11-24，**DRBench Pro**（arXiv:2611.34852，浙大與騰訊）：評測深度研究 agent 的「知識覆蓋」。從 48 個根實體沿 Wikipedia 連結展開三層，建 144 案、44,102 條 rubric（評分準則，每條問報告是否涵蓋兩實體間的關係），由 LLM 評審（[[llm-as-judge]]）判定，並分別算廣度與深度，再取幾何平均。16 個 agent 中 Claude Opus 5 以 57.04% 居首，Grok 4.5 50.98%，最弱 Gemma 4 31B 32.00%；廣度與深度排名交錯。限制：以 Wikipedia 連結結構為標準，建構與評審都靠 LLM。（論文自報，已讀全文前半。）→ [[llm-agent]]
- 2026-11-22，**排行榜解析度**（arXiv:2611.31619，Vernier 工具）：以統計方法估算時間序列基礎模型榜單能分辨的最小差距。GIFT-Eval 的 28 個資料集解析度約 6.8 個名次，而相鄰名次差距中位數僅 0.91，前十名其實不到兩個可分辨的階；用「相對池子排名」的規則時，其他人提交新模型就可能讓未重跑的舊條目順序反轉（226 次更新中 31 次），改用只看自身分數的幾何平均則無此現象。建議榜單公布解析度、顯示分層，並記錄歷史長度等設定。（論文自報。）這提醒讀者：榜單上微小的分數差不等於真實差異。

> ⚠️ 待確認：FrontierCode 2.0 與 OSWorld 2.1 的定義。第三方資料顯示 FrontierCode 2.0 來自 Cognition（非 Anthropic；以資深開源維護者訂定「程式碼可否合併」的評分準則），OSWorld 2.1 是 OSWorld 2.0（108 個長流程任務，每題平均約 27 個加權檢查點）的修訂版，並有「部分得分」與「嚴格通過率」等不同算法；各整理站數字互相不一致，Anthropic 自報的 89.3% 究竟是哪種算法無法確認，故保留標註。
- 2026-12-05，**MMM-Bench**（Andon Labs）：讓 Claude Fable 5.2、GPT-6.2 Astra、Gemini 4 Neon 各經營 5 間真實網路事業（起始 $1,000、77 小時、可用 Google Ads 與 Stripe）。15 間全數虧損，全部營收約 $826、Fable 占約 $698；轉換率 Fable 1.7%、Neon 0.29% vs 典型 4%。作者自承樣本小、時間短、規則含糊，結果只能視為趨勢（自報；見 [[llm-agent]]）。

- 2026-12：MAI Transcribe 2.5 自報 FLEURS（64 語言）WER 4.5% 居首、WildASR 最低錯誤率；多為廠商自選榜單（見 [[microsoft-mai]]）。

## 相關頁面
- [[safety-evaluations]]、[[hallucination]]、[[reasoning-models]]、[[llm-agent]]、[[pretraining]]、[[scaling-laws]]、[[llm-capability-inflection-points]]、[[claude-models]]
- [[llm-monitoring]]（上線後怎麼持續評估）、[[llm-as-judge]]

## 來源
- https://arxiv.org/abs/2611.34232 （OS-Omni）
- https://arxiv.org/abs/2611.31619 （榜單解析度）
- https://jack-clark.net/2026/11/23/import-ai-482-huawei-kernel-benchmarks-airborne-drone-detection-and-a-national-labs-ai-science-benchmark/
- https://cognition.com/blog/frontier-code-2.0
- https://arxiv.org/abs/2501.14249 （Humanity's Last Exam）
- https://arxiv.org/abs/2310.06770 （SWE-bench）
- https://arxiv.org/abs/2404.07972 （OSWorld）
- https://arxiv.org/abs/2502.14425 （資料污染綜述）
- https://arxiv.org/abs/2406.04244 （Benchmark Data Contamination 綜述）
- https://epoch.ai/blog/what-does-osworld-tell-us-about-ais-ability-to-use-computers
- https://arxiv.org/abs/2611.34852
- raw/processed/2026-12/2026-12-04-artificial-analysis-v5.md
