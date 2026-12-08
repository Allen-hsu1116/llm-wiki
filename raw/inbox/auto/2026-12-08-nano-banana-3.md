---
url: https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/
source: Google DeepMind Blog
published: 2026-12-08
fetched: 2026-12-08
---

## 摘要
Google 於 2026-12-08 發表圖像模型 Nano Banana 3，主打「精確控制」的生成與編輯：物件隔離、圖層拆分、hex 色碼與字體控制、透明背景，以及可編輯的 SVG 向量輸出。全球分階段開放於 Gemini app、Search、Gemini API（付費層）、AI Studio、Flow 與 Adobe／Figma Weave／Comfy 等整合。官方文章未提供基準分數。

## 詳細筆記
- 編輯能力：可用點選、塗鴉或文字提示選取單一物件，只改該物件、其餘畫面保持不變；可把一張平面圖拆成背景／物件／文字等圖層，並補齊被遮住的區域。
- 控制能力：以 hex 色碼重新上色、以字體名稱改文字樣式；可輸出透明背景（貼紙、icon、logo）。
- 向量輸出：經 API 或 Google Flow 可輸出含可編輯文字與「場景感知效果」（陰影、水面倒影）的 SVG。
- 品質面：多輪編輯時構圖保持一致、角色／商品跨場景一致、文字渲染與就地翻譯；原生 1K／2K，可升頻至 4K／8K；可用多張參考圖維持品牌風格；借用 Gemini 的世界知識與網路搜尋讓特定主題更準確。
- 溯源：每張圖含不可見的 SynthID 浮水印與 C2PA Content Credentials，可在 Gemini app、Search、Chrome 內的 Gemini 或 SynthID Detector 驗證。
- 供應：Gemini app／Search／Gemini Notebook 對所有人；AI Pro／Ultra 另有 Pics、Docs、Slides、Drive；開發者走 Antigravity、Gemini API（付費）、AI Studio；整合包含 Adobe、Figma Weave、Comfy、Unreal Engine。
- 限制：所有品質宣稱為 Google 自報，無獨立評測。HN 同日 729 分。

## 出現的術語
- SynthID：Google 在生成內容中嵌入、人眼不可見的浮水印。
- C2PA Content Credentials：記錄內容來源與編輯歷史的開放標準中繼資料。
- SVG：以數學描述的向量圖格式，可無損縮放、文字可編輯。

## 可能相關的 wiki 頁面
- [[gemini]]、[[google-deepmind]]、[[multimodal]]
