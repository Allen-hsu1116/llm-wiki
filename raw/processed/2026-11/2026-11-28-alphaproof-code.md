---
url: https://deepmind.google/blog/introducing-alphaproof-code/
source: Google DeepMind Blog
published: 2026-11-10
fetched: 2026-11-28
---

## 摘要
DeepMind 的 AlphaProof Code 是多 LLM agent 框架，用 Lean 形式化驗證 Signal 加密協定的實際程式碼；自稱是 AI 首次在此深度驗證廣泛部署的加密協定。

## 詳細筆記
- 分工：人類專家決定「要證明什麼」——模型把 Signal 的安全目標翻譯成形式化規格，每條由人審閱；以 Gemini Carbon 驅動的 agent 撰寫證明；agent 也自我審計並標出需人看第二眼的部分；其餘由 Lean 自動檢查。
- 證明針對編譯後實際執行的程式碼，涵蓋裝置暫時被入侵前後的訊息保護等性質；作者主張真實漏洞常藏在設計與實作的落差。
- 數字（廠商自報）：agent 產生超過 600 萬行 Lean；人類只需審閱約 1% 程式碼；耗時 4 週，同類工作過去需專家團隊數年。驗證測試：把兩個已修補的真實漏洞放回隔離副本，系統都產出機器可檢查的證明顯示該版本不安全。
- 限制：範圍限 Signal 核心密碼學程式；仍需人撰寫與審閱規格；證明只保證符合規格，保證品質取決於規格是否抓對安全目標。已開源驗證成果。

## 出現的術語
- 形式化驗證／Lean：以機器檢查證明程式正確
- 規格（specification）：對程式必須滿足性質的形式化陳述

## 可能相關的 wiki 頁面
- [[formal-verification]]、[[gemini]]、[[google-deepmind]]、[[llm-agent]]
