---
url: https://simonwillison.net/2026/Dec/13/astra-is-a-beast/
source: Simon Willison
published: 2026-12-13
fetched: 2026-12-13
---

## 摘要
Simon Willison 實測 GPT-6.3 Astra 上市約 48 小時後最亮眼的能力：用「寫程式」做 2D 動畫影片與 3D 建模。OpenAI 已在今年稍早停掉 Sora，Astra 做影片的方式是呼叫圖像生成工具產生參考圖，再自己寫程式組裝成影片。

## 詳細筆記
- 實驗一：用 ChatGPT「Work」模式、Astra Ultra 等級，提示「做出你能做的最 AI-slop 的影片」。Astra 先呼叫 image_gen 工具產出 6 張三格圖，再寫了約 1,635 行 C++、660 行 Python、158 行 JavaScript 的自訂動畫引擎，做出 30 秒影片：C++ 負責流體（眼淚）模擬、旋轉硬幣／飄動鈔票、把鵜鶘圖的腿部拆出變形成騎車；旁白用 CMU Flite 語音合成、配樂用 Python 驅動 FluidSynth、字幕用 Node 腳本渲染。Simon 指出它是他用過第一個偏愛 C++ 的模型。
- ChatGPT 的記憶功能在他未要求下把「鵜鶘騎腳踏車」個人基準測試帶進對話，Simon 表示不喜歡此行為。
- 實驗二：讓 Codex 在其 Battle Drones RTS 遊戲（原由 Claude Opus 5.5 做出）開分支「大膽改進」：新增街機模式與坦克履帶痕跡等；他也觀察到 Astra 的遊戲專案有明顯固定的視覺風格。
- 實驗三：叫 Codex 用 Blender 做擬真 Kākāpō（鸮鸚鵡）3D 影片：首幀羽毛很好，但播放時臉部動作與身體不連貫；檔案 130MB，只建了鏡頭內會看到的部位。
- 他用大多為 Ultra 模式，$200/月方案下 6.3 的用量額度為 6.2 的 3 倍，仍在預算內。社群也大量分享 Astra 做的 Three.js／Blender 3D 作品。
- 限制：均為個人軼事式實測，非系統性評測。

## 出現的術語
- Codex：OpenAI 的 coding agent 產品。
- Blender：開源 3D 建模與動畫軟體，可用 Python 腳本控制。

## 可能相關的 wiki 頁面
- [[gpt]]、[[llm-agent]]、[[multimodal]]
