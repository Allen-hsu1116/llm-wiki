# LLM Wiki — 維護規則書

這個 repo 是由 Claude 維護的個人知識 wiki。原始資料放在 `raw/`，Claude 把它們「編譯」成 `wiki/` 裡互相連結的頁面。

## 目錄結構

- `raw/inbox/` — 新進、尚未處理的原始資料（文章、筆記、網址清單、PDF 摘錄）。
- `raw/processed/YYYY-MM/` — 處理完的原始資料，**只移動、不修改**，作為來源憑證。
- `wiki/index.md` — 總目錄，依分類列出所有頁面與一行摘要。
- `wiki/log.md` — 變更日誌，每次操作都要追加一筆（最新在最上面）。
- `wiki/concepts/` — 概念頁（例：RAG、Mixture of Experts）。
- `wiki/entities/` — 實體頁：人物、公司、工具、模型、論文。
- `wiki/topics/` — 主題綜述，串連多個概念與實體。

## 寫作規範

- 語言：**繁體中文**，專有名詞保留英文原文（首次出現可附中文）。
- 檔名：英文小寫 kebab-case，例 `mixture-of-experts.md`。
- 連結：使用 Obsidian 式 `[[檔名]]`（不含 .md），每頁至少連到 1 個其他頁面。
- 每頁開頭使用 frontmatter：

```markdown
---
title: 頁面標題
type: concept | entity | topic
tags: [tag1, tag2]
sources: [raw/processed/2026-11/xxx.md]
updated: YYYY-MM-DD
---
```

- 內容結構：一句話定義 → 重點說明 → 相關頁面 → 來源。
- 每個事實性陳述都要能追溯到 `sources`；不確定或來源互相矛盾時，明確標註 `> ⚠️ 待確認：...`。
- 不寫入任何私人或敏感資訊（此 repo 為 public）。

## 操作流程

### Ingest（每日）
1. 讀取 `raw/inbox/` 所有檔案；若為空則跳過 ingest。
2. 對每份資料：辨識其中的概念、實體、主題 → 更新既有頁面或建立新頁面 → 補上雙向連結。
3. 優先更新既有頁面，避免建立重複頁面（先搜尋同義詞）。
4. 將原始檔移到 `raw/processed/YYYY-MM/`。
5. 更新 `wiki/index.md`，並在 `wiki/log.md` 追加紀錄。

### Lint（每週）
1. 找出並修正：斷掉的 `[[連結]]`、孤立頁面（沒有任何頁面連入）、重複或高度重疊的頁面、frontmatter 缺漏。
2. 找出互相矛盾的陳述，能依來源判斷就修正，否則標註 `⚠️ 待確認`。
3. 檢查 `index.md` 是否與實際頁面一致。
4. 在 `wiki/log.md` 記錄修了什麼、留下哪些待處理問題。

### Query（隨時）
- 根據 wiki 內容回答問題並引用頁面；若回答有長期價值，沉澱為新頁面或補充既有頁面。

## Commit 規範

- 訊息格式：`ingest: <摘要>`、`lint: <摘要>`、`query: <摘要>`。
- 直接 commit 到 `main`。
