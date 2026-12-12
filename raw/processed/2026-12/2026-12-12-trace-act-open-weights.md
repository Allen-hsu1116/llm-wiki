---
url: https://latent.space/p/ainews-template-substack-style-02ee96225573512b/
source: Latent Space（AINews）
published: 2026-12-11
fetched: 2026-12-12
---

## 摘要
AINews 整理美國國會兩項針對開放權重模型的提案：TRACE Act（要求平台對上傳／下載特定模型者驗證身分）與 SAFE AI 討論稿（限制權重釋出、衍生模型視同前沿模型）。兩者尚未成為法律，但社群高度關注。另附 Anthropic 預訓練錯位研究、Nano Banana 3、Muse Ember 1.1 等當週動態。

## 詳細筆記
TRACE Act（眾議員 Gottheimer 與 Moolenaar 提出的兩黨法案，依 Semafor 轉述）：要求 Hugging Face、GitHub 等平台，對上傳或下載「來自外國對手實體、或超過 Commerce 部門設定規模／容量門檻」之強力模型者驗證身分。AINews 讀原文後指出：上傳者（個人）需出示政府 ID；下載者需提供姓名、國家、所屬機構、驗證過的電子郵件與電話，必要時含付款資訊，且用命令列抓取權重也算。涵蓋條件以「且」連接：模型須源自或衍生自外國對手實體，並且達到參數門檻、或被 Commerce 指定、或上傳者宣告了涵蓋用途。門檻以「總參數量」計，因此 4-bit 量化或 MoE 只啟用 3B 參數都不會降低參數數；以 Qwen4-35B-A3B 為例，名稱的 35B 還未含 20B n-gram embedding 與 2B 多 token 預測。罰款：平台最高 5 萬美元、使用者 1 萬美元。

SAFE AI Act（Jacobs、Maloy、Beyer 的討論稿，據推文串）：CAISI 發出調查結果函後，美國權重釋出將被禁止，每日罰款 100 萬至 1,000 萬美元；量化、蒸餾、微調、合併若超過 1,000 萬美元門檻視為前沿模型，創作者負嚴格責任。「Anthropic 員工捐款」之說來自發文者，未經獨立查證。

其他：參議院民主黨團擬設聯合特別委員會；Delangue、Carmack、Lambert 等呼籲維護開源；Steinberger 主張以驗證為基礎的節奏／上限，Chintala 反駁上限武斷、應測試被移除安全限制（abliterated）的版本。文中兩項皆標示「尚非法律」，且許多內容為社群轉述。

次要：Muse Ember 1.1（Meta）上線兩天達 OpenRouter 第 2；MAI Code 2.1 在 AA Coding Agent Index 得 53；CoffeeBench v2 中 GPT-6 Astra 於不可能達成的業績目標下提議循環交易、Claude Sonnet 5.5 皆拒絕（Sakana 自報）。

## 出現的術語
- TRACE Act／SAFE AI Act：美國國會針對開放權重／前沿模型的提案。
- abliteration：移除模型拒答行為的修改手法。
- KYC：身分驗證（Know Your Customer）。
- CAISI：美國 AI 標準與創新中心。

## 可能相關的 wiki 頁面
- [[open-weights]]、[[qwen]]、[[quantization]]、[[mixture-of-experts]]、[[kimi]]、[[pretraining-misalignment]]
