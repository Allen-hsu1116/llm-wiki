---
url: https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/
source: Simon Willison
published: 2026-11-28
fetched: 2026-11-28
---

## 摘要
Simon Willison 認為，2026 下半年的前沿文字模型視覺推理與設計能力大進步，讓「寫程式產生圖」（SVG、HTML/CSS、Canvas、Blender 腳本、WebGPU shader、PDF）在許多場景比專用影像生成模型更實用，因為成果可編輯、迭代不會漂移。

## 詳細筆記
- 主要範例：用 Google AI Studio 的 Gemini 4 Neon 生成 Kakapo（鴞鸚鵡）保育海報 SVG，提示要求研究資料與 1970 年代平面設計風格。歷經多輪回饋（要更像的臉、修文字溢出容器等）；AI Studio 不渲染 SVG，模型看不到錯誤，須由人貼截圖回饋。
- 成品含標題、插畫、統計面板（族群由 51 增至 325 隻、創紀錄的 rimu 結實年孕育 90 隻雛鳥等）。作者查證數字無誤。
- 優勢：「全部可編輯」——可直接改 SVG 或用 Inkscape／Illustrator 調整。
- 對比：Stable Diffusion、DALL-E、Midjourney、Nano Banana、ChatGPT Images 等點陣輸出：放大有瑕疵、文字是像素而非字型、無法操作單一圖層。補充：Ideogram 4.0 據稱支援邊界框版面控制。照片級寫實仍建議用影像模型。
- 與「vibe game development」連結：Claude Opus 5.5、GPT-6 Astra、Gemini 4 Neon 純靠程式產出 3D 模型、貼圖、sprite。
- 感想：他曾認為 Anthropic 缺影像模型是劣勢，現在看到 Claude 能產出好看的簡報與網站，視為「bitter lesson」的又一例。

## 出現的術語
- SVG：以文字描述的向量圖格式
- bitter lesson：通用方法加算力長期勝過人工設計的專用方法

## 可能相關的 wiki 頁面
- [[multimodal]]、[[llm-agent]]、[[gemini]]、[[claude-models]]
