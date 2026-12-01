---
url: https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/
source: Hacker News / Google DeepMind Blog
published: 2026-12-01
fetched: 2026-12-01
---

## 摘要
Google DeepMind 發表開源模型 CellGemma，用來預測人類細胞對藥物、細胞激素、CRISPR 基因擾動的反應，協助癌症研究先在電腦上篩選再進實驗室。基於 Gemma 4 E4B 架構，可在單張工作站 GPU 上跑大規模篩選。授權 Apache 2.0。

## 詳細筆記
- 問題：一種藥會影響多條彼此連動的路徑，且依細胞類型而異；研究者能實測的組合只佔極小比例，常靠直覺試錯。
- 架構與訓練：Gemma 4 E4B，約為前一年 27B 同類模型的六分之一大小。訓練資料超過 5.64 億個細胞狀態，涵蓋小分子藥物、cytokine、CRISPR 擾動與病患腫瘤資料集；也能模擬多基因組合的交互作用。
- 三個設計：(1) 近 2 萬個基因各有專屬 token（不拆成字片段），每個細胞被表示成「cell sentence」（依活躍程度排序的基因序列）；(2) 對新藥使用分子結構、對基因／cytokine 使用蛋白質網路作為背景；(3) 只輸出相對平均反應上升或下降的基因，不浪費容量在不變的背景基因。
- 自報數字：比單純統計平均多捕捉近 50% 真實生物訊號；在其研究的 32 項基因表現變化評測全數勝過母群平均（出自自家預印本，未經獨立驗證）。
- 實驗驗證：以 GPNMB（CAR T 細胞可鎖定的腫瘤表面標靶）為例，跑超過 100 萬次虛擬模擬（約 2 萬基因的全基因組篩選 + 1.5 萬種藥物），找出能提高 GPNMB 表現的方法；在甲狀腺癌細胞株中，數種預測藥物提高 GPNMB，預處理後 CAR T 細胞可清除腫瘤細胞，單用 CAR T 則否（48 小時活體成像）。
- 限制：僅單一癌種、單一標靶的概念驗證；細胞株不等於人體腫瘤；未報告測試了幾種藥、失敗幾種；效能主張靠自家基準。
- 可用性：Hugging Face、Colab、AI Studio；開放合作申請。

## 出現的術語
- CRISPR 擾動：用基因編輯關掉或改變特定基因，觀察細胞反應
- CAR T：把免疫細胞改造成能辨認特定腫瘤標靶的療法
- cell sentence：把細胞的基因表現排序成文字序列，讓語言模型處理

## 可能相關的 wiki 頁面
- [[google-deepmind]]、[[gemini]]、[[open-weights]]、[[multimodal]]
