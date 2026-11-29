# 自動追蹤來源

> Fetch 流程每天讀取此清單。要新增或移除來源，直接編輯這個檔案。
> 若某個 URL 失效，改用該來源的列表頁，並在 `wiki/log.md` 記錄。

## 論文
- **Hugging Face Daily Papers** — API: https://huggingface.co/api/daily_papers ／頁面: https://huggingface.co/papers
  - 只考慮 upvotes 較高的論文。

## 官方發布
- **Anthropic News** — https://www.anthropic.com/news
- **Anthropic Engineering** — https://www.anthropic.com/engineering
- **OpenAI News** — https://openai.com/news/rss.xml ／ https://openai.com/news/
- **Google DeepMind Blog** — https://deepmind.google/blog/rss.xml ／ https://deepmind.google/blog/
- **Meta AI Blog** — https://ai.meta.com/blog/

## 開源模型
- **Qwen Blog** — https://qwenlm.github.io/blog/
- **DeepSeek** — https://huggingface.co/deepseek-ai （新模型發布）／ https://github.com/deepseek-ai
- **Mistral News** — https://mistral.ai/news

## 個人作者
- **Simon Willison** — https://simonwillison.net/atom/everything/
- **Lilian Weng (Lil'Log)** — https://lilianweng.github.io/index.xml
- **Sebastian Raschka (Ahead of AI)** — https://magazine.sebastianraschka.com/feed
- **Nathan Lambert (Interconnects)** — https://www.interconnects.ai/feed
- **Andrej Karpathy** — https://karpathy.bearblog.dev/feed/ （**必須帶瀏覽器 User-Agent**，例 `curl -A "Mozilla/5.0"`，否則回 404）／ https://karpathy.github.io/

## 週報
- **Import AI (Jack Clark)** — https://jack-clark.net/feed/
- **Latent Space** — https://latent.space/feed （不要加 www，會 301 轉址）

## 社群熱度
- **Hacker News** — https://hn.algolia.com/api/v1/search_by_date?tags=story&query=LLM&numericFilters=points%3E150
  - 注意：`numericFilters` 裡的 `>` 必須編碼成 `%3E`（未編碼會回 HTTP 400）。
  - 也可用 query=AI、Claude、GPT、model 等關鍵字；只考慮 points ≥ 150、且為近 2 天的文章。
  - 關鍵字比對很鬆散，會混入無關文章；只收標題明確與 AI/LLM 相關者。

## 新專案發現
- **GitHub Trending（每日）** — https://github.com/trending?since=daily ／ https://github.com/trending/python?since=daily
  - 只收與 AI/LLM 相關的專案（agent 框架、推論工具、模型、資料集工具等）。新專案寫成 entity 頁，並在 updates 記一條。
- **Hugging Face Trending** — 模型：https://huggingface.co/models?sort=trending ／ Spaces：https://huggingface.co/spaces?sort=trending
  - 關注新出現在榜上的模型與應用；已有 entity 的模型系列併入其時間軸。
- 作者文章（如 Simon Willison）中提到的有趣工具或專案，可順著連結建立 entity 頁。

## 工具生態（也已列入 watchlist，由 entity 頁的 `watch:` 追蹤）
- **vLLM releases** — PyPI：https://pypi.org/pypi/vllm/json ／ notes：https://github.com/vllm-project/vllm/releases
- **llama.cpp releases** — https://github.com/ggml-org/llama.cpp/releases （HTML 列表頁）
- **transformers releases** — PyPI：https://pypi.org/pypi/transformers/json ／ notes：https://github.com/huggingface/transformers/releases
  - 只收重大版本（新功能、新架構支援），略過純 bugfix 版本。
