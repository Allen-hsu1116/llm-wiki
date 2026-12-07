---
url: https://vitalik.eth.limo/general/2026/12/07/what_ai_math_is_like_a_look_into_the_sub-n-log-n_multiplication_algorithm.html
source: Hacker News
published: 2026-12-07
fetched: 2026-12-07
---

## 摘要
一篇部落格（HN 233 分，署名頁面為 vitalik.eth.limo）解說 AI 近期發現的「次 n·log n 整數乘法」演算法，並盤點其他 AI 驅動的演算法成果。文章強調多數成果是「galactic」（漸近很漂亮、常數大到無實用價值），並探問 AI 產出何種演算法、為何偏向 galactic、天花板在哪。（僅讀前 100K 字元；原文未明列作者。）

## 詳細筆記
文章列出的 AI 相關成果：（1）次 n·log n 整數乘法，連結到 OpenAI 數學 repo 的預印本；（2）O(n^(9/4)) 矩陣乘法，OpenAI 預印本，日期 2026-10-02；（3）推翻指數時間假說（ETH），連到 OpenAI 頁面；（4）對 lattice（格）的量子準多項式攻擊，連結報導標題歸於 Anthropic；（5）傳聞中對橢圓曲線的 O(n^(1/3)) 攻擊——文章明說只是傳聞。文章未說明這些 AI 系統如何被提示、嘗試幾次、人類如何驗證，也未討論同儕審查。

乘法演算法背景：經典做法 O(n·log(n)^(1+ε))，把整數拆成 base-b 的數字，做模數 FFT（或 NTT）、逐點相乘、反變換、處理進位。新作法以「不同質數相乘的寬度」取代 2 的冪次 FFT，每個質數只能用一次；用 Rader 或 Bluestein 演算法處理質數長度的變換，再以張量積組合；不依序跑各維度的變換，而是同時跑，使 k 維的 butterfly 換成 k 維 Walsh 變換；再給出一個批次計算 Walsh 變換比 naive n log n 略快的構造，其中「shear」階段把步數由約 2k 降到 2k−2。文章指出加速幅度其實很小。作者另指出該演算法已非最佳。

限制：結果皆為漸近、不實用；Walsh 構造僅有「略低於 O(n log n)」的定性描述；密碼攻擊只是傳聞；沒有獨立驗證。

## 出現的術語
- FFT／NTT：把多項式／整數乘法轉成逐點相乘的快速變換
- galactic algorithm：漸近最優但常數巨大、實務不可用的演算法
- Rader／Bluestein：把質數長度的 FFT 轉成卷積的技巧
- ETH（指數時間假說）：計算複雜度的核心猜想

## 可能相關的 wiki 頁面
- [[openai]]、[[anthropic]]、[[gpt]]、[[formal-verification]]
