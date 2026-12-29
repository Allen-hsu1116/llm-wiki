---
title: 多模態 (Multimodal)
type: concept
tags: [multimodal, vision, audio, vlm]
prerequisites: [transformer, token, embedding]
sources: [raw/processed/2026-12/2026-12-18-gpt-live-1-2.md, https://arxiv.org/abs/2010.11929, https://arxiv.org/abs/2103.00020, https://arxiv.org/abs/2304.08485, https://arxiv.org/abs/2212.04356, https://arxiv.org/abs/2511.09690, https://huggingface.co/blog/vision_language_pretraining]
updated: 2026-12-18
---

# 多模態 (Multimodal)

> 先備知識：[[transformer]]、[[token]]、[[embedding]]

## 一句話說明
多模態模型能處理文字以外的輸入（圖片、音訊、影片），做法是把這些資料轉成和文字 [[token]] 同一種「向量」，再交給同一個 [[transformer]] 處理。

## 為什麼需要它（它解決什麼問題）
純文字模型看不到截圖、圖表、照片，也聽不到語音。但真實世界的資料大半不是文字：文件掃描、UI 畫面、會議錄音。多模態讓模型直接「看」與「聽」，不必先靠 OCR 或獨立語音轉文字管線，錯誤也不會在管線間層層累積。

程式類比：像給 API 加上不同的 content-type 解析器（parser）。圖片、音訊各有自己的 parser，把原始位元組轉成統一的內部格式，後面的業務邏輯（transformer）共用。

## 怎麼運作
典型的「視覺語言模型」（Vision-Language Model, VLM）有三個部件：

1. **Vision encoder（視覺編碼器）**：通常是 Vision Transformer (ViT, 2020)。把圖片切成小方塊（例如 14×14 像素的 patch），每塊壓成一個向量，像把圖片當成「一句由方塊組成的話」。許多編碼器用 CLIP（2021）這類方法預訓練：讓圖片與其說明文字的向量彼此靠近（對比學習），因而學到與語言對齊的視覺特徵。
2. **Projector（投影層 / 連接器）**：一個小網路，把圖像向量轉成語言模型的 [[embedding]] 空間，使它們看起來像「特殊的 token」。
3. **語言模型主體（LLM）**：把圖像 token 與文字 token 拼成同一個序列，用 [[attention]] 一起處理，輸出文字。

```
img_tokens = projector(vision_encoder(image))     # 例如 256 個「視覺 token」
seq = concat(img_tokens, embed(text_tokens))
answer = llm.generate(seq)
```

LLaVA（2023-04）是這種「ViT + 投影 + LLM」簡單配方的代表，用較少資料就做出能看圖對話的模型。

### 音訊
- **語音辨識（ASR）**：把音訊轉成文字。Whisper（2022-12）以 68 萬小時的弱監督資料訓練的編碼器-解碼器 Transformer，是開放權重的標竿。
- **音訊 tokenizer**：把連續波形離散化成 token（如 WavTokenizer 類方法），讓語言模型能直接讀寫語音。
- 原生語音模型可輸入與輸出語音，省去「先轉文字」造成的延遲與資訊（語氣）損失。

### 影片與其他
影片可視為多張畫面（外加音軌），做法是取樣畫面、壓縮成較少 token，因為 token 數會迅速撐爆 [[context-window]] 與 [[kv-cache]]。一張圖就可能佔數百個 token，成本比文字高。

### 訓練階段
常見流程：先各自 [[pretraining]] 視覺編碼器與 LLM，再用「圖—文」配對資料訓練 projector 對齊，最後以指令資料做 [[fine-tuning]]。也有從頭就一起訓練、「原生多模態」的路線。

## 優點與代價
- 優點：能處理截圖、文件、圖表與語音；單一模型簡化系統；能做跨模態推理（看圖解題、操作 GUI 的 [[llm-agent]]）。
- 代價：
  - 圖像/音訊 token 多，推論昂貴；
  - [[hallucination]]：可能描述圖中不存在的物件；
  - 解析度、細小文字、空間關係仍是弱項；
  - 多模態資料收集與評測（[[benchmark]]）更複雜。

## 與相似方法的比較
- **OCR / ASR 管線 + 純文字 LLM**：模組化、便宜，但失去版面、圖表與語氣資訊，錯誤會累積。
- **原生多模態**：品質上限高，但訓練昂貴。
- **生成式多模態**（輸出圖片/語音）與**理解式**（只輸出文字）是不同任務；前者還涉及擴散模型等本頁未涵蓋的技術。

## 實例
- 2026-12-28 — 螞蟻集團開源全雙工語音模型 LLaDA3.0-Live（7.9B MoE、1.3B 啟用），邊聽邊說並把任務委派給背景 agent（見 [[llada]]）。
- 2026-12-18 — OpenAI GPT-Live-1.2：全雙工語音加鏡頭／螢幕視訊，邊聽邊看邊說（見 [[gpt]]）；與 12-16 Gemini Live Duplex 1 同類（見 [[gemini]]）。
- 2026-12-16 — Meta Muse Ember 1.1：原生處理文字、圖片、音訊、影片的小型模型，1M context，輸入 $0.07／百萬 token（自報；見 [[meta-muse]]）。
- 2026-12-15 — Google Lyria 4 音樂模型：先規劃再生成、可用哼唱或分軌當輸入、局部重寫與換曲風，輸出帶 SynthID（[[gemini]]）。
- 2026-12-13 — GPT-6.3 Astra 的影片能力不靠影片生成模型：先用圖像工具產參考圖，再寫 C++／Python 程式組裝動畫、語音與配樂（Simon Willison 實測，見 [[gpt]]）。
- 2026-12-09 — Qwen-SVG：不用像素或潛在向量，改讓模型直接寫 SVG／CodeAudio 程式碼來生成圖像、影片與音訊（見 [[qwen]]）。
- 2026-12-08 — Google Nano Banana 3 圖像模型：圖層拆分、hex 色碼控制、可編輯 SVG 輸出（見 [[gemini]]）。
- 2020-10：ViT 證明純 Transformer 可處理圖像。
- 2021-02：CLIP 以對比學習對齊圖文。
- 2022-12：Whisper 開放權重語音辨識。
- 2023-04：LLaVA 提出簡潔的 VLM 配方。
- 2025-11：Meta 的 Omnilingual ASR 論文，針對 1,600+ 種語言的開源語音辨識。
- 2026-11-21：transformers v5.24.0 新增 HY4-VL（視覺語言模型）、Omnilingual ASR（1,600+ 語言）與 WavTokenizer，並讓生成式多模態模型共用輸出類別（見 [[transformers-library]]）。
> ⚠️ 待確認：HY4-VL 的開發者、規模與授權，raw 筆記未提供細節，本頁未查證，不做斷言。
- 2026-11-18：Google Genie 4（世界模型：依使用者輸入即時生成可互動場景，並首度同步生成音訊；限 AI Ultra，輸出帶 SynthID 浮水印，官方承認相機延遲、複雜物理、長期場景一致性仍是難題）→ [[google-deepmind]]。
- 2026-11-25：論文「Solve Vision with Code」在 VBVR-Pro-Bench（500 題）上，coding agent 以寫程式渲染答案（Codex+gpt-6-astra 0.923、Claude Code+Fable 5.1 0.894、Gemini CLI+Gemini 3.1 Pro 0.893）比最強影片生成模型高 0.22 以上；開放權重最佳 GLM-5 為 0.572（論文自報，僅讀摘要）→ [[llm-agent]]。
- 2026-11-28：Simon Willison 主張讓文字模型寫 SVG／HTML／Blender 腳本產圖，比點陣影像模型更易編輯、不漂移；範例用 Gemini 4 Neon 做 Kakapo 保育海報（個人觀點，照片級寫實仍宜用影像模型）。
- 2026-11-26：「When Does Temporal Grounding Help Video Reasoning?」（arXiv:2611.37452）發現「先指出影片證據片段再回答」的模型，答案常不真正依賴所指片段（刪除標註證據後仍保有約 90% 準確率）；提出 ReliaNeedle 基準與 ReGAP 依賴度指標，以認證過的證據資料 EviCe（2 萬筆）訓練可顯著提高依賴度，並建議 SFT 後以只含 grounding 的獎勵做 GRPO（見 [[benchmark]]、[[reinforcement-learning]]）。
- 2026-12-16：Gemini Live Duplex 1 是 Google 首個全雙工模型，同時處理使用者影像、使用者音訊與模型語音三條串流，可邊聽邊應聲、插話；Live 1 支援 70+ 語言（自報，見 [[gemini]]）。
- 2026-12-14：360°-JEPA 以自監督方式讓一般視覺 Transformer 適應 360° 全景圖（見 [[jepa]]）。

## 相關頁面
[[transformer]]、[[embedding]]、[[token]]、[[attention]]、[[context-window]]、[[inference]]、[[llm-agent]]、[[transformers-library]]、[[benchmark]]

## 來源
- raw/processed/2026-12/2026-12-13-qwen-svg.md
- raw/processed/2026-12/2026-12-13-astra-video-3d.md
- https://arxiv.org/abs/2010.11929
- https://arxiv.org/abs/2103.00020
- https://arxiv.org/abs/2304.08485
- https://arxiv.org/abs/2212.04356
- https://arxiv.org/abs/2511.09690
- https://huggingface.co/blog/vision_language_pretraining
- raw/processed/2026-11/2026-11-28-transformers-v5-24-0.md
- https://arxiv.org/abs/2611.37452
