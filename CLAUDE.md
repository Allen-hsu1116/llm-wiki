# LLM Wiki — 維護規則書

這個 repo 是由 Claude 維護的個人知識 wiki。原始資料放在 `raw/`，Claude 把它們「編譯」成 `wiki/` 裡互相連結的頁面。

**範圍：只收 AI / LLM 相關知識**（模型、訓練、推論、agent、評測、工具、開源專案、產業動態等）。與 AI/LLM 無關的資料不寫入 wiki，移到 `raw/processed/` 並在 log 註明略過。

## 讀者

讀者是**有程式背景、但 AI 新手**的工程師：懂程式、API、資料結構、基本系統概念，但沒有系統學過 ML/LLM。

- 不要假設讀者知道任何 ML/LLM 術語（hidden state、KV cache、MoE、RLHF、quantization…）。
- 可以用程式類比解釋（例：KV cache ≈ 對已算過的結果做 memoization）。
- 寫完一頁後自問：「一個只會寫程式的人讀得懂嗎？」讀不懂就補解釋或補連結。

## 目錄結構

- `sources.md` — 自動追蹤的來源清單。
- `raw/inbox/` — 使用者手動丟入、尚未處理的原始資料。
- `raw/inbox/auto/` — Fetch 自動抓取的筆記。
- `raw/processed/YYYY-MM/` — 處理完的原始資料，**只移動、不修改**，作為來源憑證。
- `raw/seen.md` — Fetch 去重紀錄。
- `wiki/index.md` — 總目錄，依分類列出所有頁面與一行摘要。
- `wiki/log.md` — 變更日誌，每次操作都追加一筆（最新在最上面）。
- `wiki/concepts/` — 概念頁。
- `wiki/entities/` — 實體頁。
- `wiki/topics/` — 主題綜述頁。
- `wiki/updates/YYYY-MM.md` — 每月動態：當月新聞與發布的條列紀錄。

## 頁面類型（嚴格區分）

| 類型 | 放什麼 | 例子 | 不放什麼 |
|---|---|---|---|
| **concept** | 一個技術、方法或概念：回答「X 是什麼、怎麼運作」 | KV cache、Looped Transformer、RLHF | 特定產品或新聞 |
| **entity** | 長期存在、會持續演進的東西：模型系列、公司、工具、開源專案、人 | vLLM、Gemini、OpenAI、llama.cpp | 單一新聞事件 |
| **topic** | 跨多個 concept/entity 的綜述或比較 | 推論引擎比較、Agent 記憶技術總覽 | 單一概念的解釋 |

**新聞事件不單獨開頁。** 一則新聞（新模型發布、研究成果、公司公告）要：
1. 寫進相關 entity 頁的「時間軸」。
2. 若展示了某個概念的應用，寫進該 concept 頁的「實例」。
3. 在 `wiki/updates/YYYY-MM.md` 加一條（日期、一句話、連到相關頁面）。

模型以**系列**為 entity（例：`gemini`、`claude`、`gpt`），不為每個版本開頁；版本差異寫在時間軸。

## 寫作規範

- 語言：**繁體中文**，專有名詞保留英文原文（首次出現附中文或白話說明）。
- 檔名：英文小寫 kebab-case，例 `kv-cache.md`。
  - **禁止使用 `claude.md`（任何大小寫）當檔名**：在不分大小寫的檔案系統上它會被 Claude Code 當成規則檔載入。Claude 模型系列頁一律為 `claude-models.md`，連結寫 `[[claude-models]]`。
  - 每月動態頁的連結寫 `[[updates/YYYY-MM]]`（含路徑，避免與其他檔名混淆）。
- 連結：Obsidian 式 `[[檔名]]`（不含 .md）。
- **術語規則**：每頁中任何 ML/LLM 術語第一次出現時，必須 (a) 連到對應的 concept 頁，或 (b) 當場用括號白話解釋。若該術語重要且尚無頁面，就建立 concept 頁。
- 每個事實性陳述都要能追溯到 `sources`；不確定或來源互相矛盾時標註 `> ⚠️ 待確認：...`。
- 可以用 WebSearch / WebFetch 查詢背景知識來補足解釋，查到的來源一樣列入「來源」段（列 URL 即可）。
- 不寫入任何私人或敏感資訊（此 repo 為 public）。

### Frontmatter

```markdown
---
title: 頁面標題
type: concept | entity | topic
tags: [tag1, tag2]
prerequisites: [transformer, token]   # 讀懂本頁前建議先讀的 concept（可空）
sources: [raw/processed/2026-11/xxx.md, https://...]
updated: YYYY-MM-DD
# 以下僅 entity 適用：
watch: https://github.com/org/repo/releases.atom   # 版本來源，無則省略
version: v0.34.0                                    # 目前記錄到的最新版本
---
```

### Concept 頁結構

```markdown
# 名稱

> 先備知識：[[...]]、[[...]]（若有）

## 一句話說明
## 為什麼需要它（它解決什麼問題）
## 怎麼運作（可用程式類比；必要時附簡單虛擬碼或圖示說明）
## 優點與代價
## 與相似方法的比較（若有）
## 實例（哪些模型/產品/研究用了它，附日期）
## 相關頁面
## 來源
```

### Entity 頁結構

```markdown
# 名稱

## 是什麼（一段白話說明：誰做的、用途、在生態中的位置）
## 核心特色（連到相關 concept）
## 時間軸（最新在上：YYYY-MM-DD — 版本/事件 — 重點）
## 相關頁面
## 來源
```

### Topic 頁結構

```markdown
# 主題

## 概觀（這個主題在談什麼、為什麼重要）
## 主要內容（依子題組織，大量連到 concept/entity）
## 比較表（若適用）
## 目前的爭議或未解問題
## 相關頁面
## 來源
```

## 操作流程

### Fetch（每日，在 Ingest 之前）

**A. 一般來源**
1. 讀取 `sources.md`，抓取每個來源近 2 天的新項目。
   - **每次都必須嘗試 sources.md 中的每一個來源**，不可因 `wiki/log.md` 過去的失敗紀錄或其他網域失敗而跳過（網路設定可能已更新），也不可因「時間取捨」跳過。
   - 用 curl 抓取時一律帶瀏覽器 User-Agent（`-A "Mozilla/5.0"`）並跟隨轉址（`-L`），部分網站沒帶 UA 會回 404/403。
   - `wiki/log.md` 的每日紀錄必須有一張**來源狀態表**，逐一列出 sources.md 的每個來源：`ok（N 則新項目）`／`無新項目`／`失敗（HTTP 碼或原因）`。不允許出現「未檢查」。單一來源失敗不中斷，記下原因即可。
2. 排除 `raw/seen.md` 已有的 URL。
3. 挑出**最多 5 篇**最重要的。優先：重大模型／產品發布 > 有新概念或方法的論文與深度文章 > 有趣的新開源專案 > 其他。
4. 每篇讀取**原文全文**後（arXiv 論文不要只讀 `abs/` 摘要頁，改讀 `https://arxiv.org/html/<id>` 全文；沒有 HTML 版才退回摘要，並在筆記註明「僅讀摘要」），寫一份**詳細筆記**到 `raw/inbox/auto/YYYY-MM-DD-<slug>.md`：

```markdown
---
url: https://...
source: 來源名稱
published: YYYY-MM-DD
fetched: YYYY-MM-DD
---

## 摘要
（3–5 句）

## 詳細筆記
（300–800 字，用自己的話改寫：背景、方法、關鍵數字、限制、作者主張。保留具體細節。）

## 出現的術語
- 術語：白話解釋

## 可能相關的 wiki 頁面
- [[...]]
```

5. **用自己的話改寫，不大段複製原文**（repo 為 public）；短引用（一兩句）可以，需加引號。
6. 所有評估過的 URL（含沒選上的）追加到 `raw/seen.md`，標註 taken 或 skipped。

**B. Watchlist（不佔 5 篇名額）**
1. 找出所有 frontmatter 有 `watch:` 的 entity 頁。
2. 抓取每個 `watch` 來源，比對最新版本與頁面 `version:`。
   - **雲端 session 的 GitHub 權限只限本 repo**：`api.github.com` 與 GitHub MCP 工具對其他 repo 一律被拒，不要用。`releases.atom` 太大會被截斷，也不要用。
   - **Python 套件優先查 PyPI**：`curl -s https://pypi.org/pypi/<套件>/json`，看 `info.version`；各版本上傳日期在 `releases[<版本>][0].upload_time`。確認有新版後，再用 WebFetch 讀 `https://github.com/<owner>/<repo>/releases/tag/<tag>` 取得 release notes。
   - **非 Python 專案**：用 WebFetch 讀 `https://github.com/<owner>/<repo>/releases`（HTML 列表頁）。
   - 以 build 編號發版、沒有 major/minor 的專案（如 llama.cpp 的 `bNNNN`）：每日不更新；改由每週 Lint 瀏覽近一週 release notes，只把重大新功能寫進時間軸，並把 `version:` 更新為最新 build。
3. 有新的 **major 或 minor 版本**（例 0.34 → 0.35），或重要的新模型／功能發布時：讀取 release notes，更新該 entity 的時間軸與 `version:`、`updated:`，並在 `wiki/updates/YYYY-MM.md` 記一條。純 patch／bugfix／rc 版本略過。
4. 建立新的 entity 頁時，若該對象有可追蹤的 release 來源（GitHub releases.atom、官方 changelog），就填上 `watch:` 與 `version:`。

### Ingest（每日，在 Fetch 之後）
1. 讀取 `raw/inbox/`（含 `auto/`）所有檔案；若為空則跳過 ingest。
2. 手動丟入的資料若只有網址，先抓取該網頁內容再處理。
3. 對每份資料：辨識其中的概念、實體、主題 → 依「頁面類型」規則更新既有頁面或建立新頁面 → 補上雙向連結。新聞事件依規則寫進時間軸、實例與 updates。
4. 優先更新既有頁面，避免建立重複頁面（先搜尋同義詞與檔名）。
5. 套用術語規則：檢查新寫的內容中每個術語都有連結或白話解釋；缺少的重要概念就建立 concept 頁（可用 WebSearch 補充背景）。
6. 將原始檔移到 `raw/processed/YYYY-MM/`。
7. 更新 `wiki/index.md`，並在 `wiki/log.md` 追加紀錄（含 fetch 的來源失敗狀況、watchlist 更新）。

### Lint（每週）
1. 修正斷掉的 `[[連結]]`、孤立頁面（沒有任何頁面連入）、重複或高度重疊的頁面、frontmatter 缺漏。
2. **分類檢查**：把誤開成獨立頁面的新聞事件併入相關 entity 時間軸／concept 實例／updates，並刪除該頁、修正連結。
3. **深度檢查**：找出內容過淺的頁面（缺少必要段落、未解釋術語），用 WebSearch 補充到符合頁面結構。每次最多補強 5 頁，在 log 記錄還有哪些待補。
4. **過期檢查**：有 `watch:` 但 `updated:` 超過 30 天的 entity，重新檢查其版本來源。
5. 找出互相矛盾的陳述，能依來源判斷就修正，否則標註 `⚠️ 待確認`。
6. 檢查 `index.md` 與實際頁面一致（含 updates/ 頁面）。
7. 刪除 `raw/seen.md` 中超過 90 天的紀錄。不修改 `raw/processed/` 的原始檔。
8. 在 `wiki/log.md` 記錄修了什麼、還有哪些待處理。

### Query（隨時）
- 回答前先 `git pull`，確保拿到雲端排程最新的內容。
- 先讀 `wiki/index.md` 找相關頁面，再讀頁面內容；必要時用 grep 搜尋關鍵字。
- 回答時引用頁面（附 `wiki/...` 路徑），並**明確區分**「wiki 裡寫的」與「wiki 沒有、我另外補充的」。
- 用讀者程度（有程式背景、AI 新手）回答，術語要解釋。
- 若回答有長期價值，詢問使用者後沉澱為新頁面或補充既有頁面，commit 並 push。

## 完成通知

每次排程（Fetch+Ingest、Lint）push 完成後，**一定要**用 PushNotification 工具推播一則手機通知（即使沒有新資料、即使沒有問題），讓使用者不必上網站查看。格式（繁體中文，200 字內）：

```
LLM Wiki 每日更新（YYYY-MM-DD）
收錄 N 篇：<標題1>、<標題2>…
新增頁面：<頁面>…｜更新 N 頁
版本更新：<entity vX.Y>（無則寫「無」）
⚠️ 失敗來源：<來源>（無則省略此行）
```
Lint 則改為「LLM Wiki 每週檢查」，列出修正了什麼與待處理事項數。

## Commit 規範

- 訊息格式：`ingest: <摘要>`、`lint: <摘要>`、`query: <摘要>`、`rules: <摘要>`。
- 直接 commit 並 `git push origin HEAD:main`；若被拒，先 `git pull --rebase origin main` 再推。
