---
url: https://weightspacelabs.ai/theta/
source: Hacker News（Weight Space Labs）
published: 2026-12-08
fetched: 2026-12-09
---

## 摘要
Weight Space Labs（與聖加侖大學）釋出 Theta：一個直接以「神經網路權重」為訓練資料的 3B 參數基礎模型（transformer autoencoder）。它把任意網路壓進潛在空間，再解碼回可運作的權重，並在該空間做優化。屬自報成果，評測規模偏小。

## 詳細筆記
**架構**：以 SANE 方法為基礎放大並簡化。每個權重矩陣按列切成每 256 個權重一個 token，並記錄 [row, column] 位置；每個 token 壓成 128 維潛在向量（2× 壓縮）；預設為條件式 VAE（編碼器輸出高斯分布、訓練時取樣，加權 KL 項讓潛在空間平滑）。LAPE（以文字編碼器嵌入張量名稱與形狀）告訴模型 token 來自哪種層；512 維模型描述經 adaptive LayerNorm 條件化解碼器（10% 訓練樣本丟掉描述，故可無提示生成）。處理視窗 2,048 token（約 52.4 萬權重）。刻意不內建神經元排列對稱性，讓模型自行學。

**資料**：2026-11 快照 320 萬個 Hugging Face 模型 → 約 93.4 萬個 safetensors 且有參數量者 → 以人氣／原創性／影響力／文件完整度四類 11 個訊號評分取前 5 萬個；排除重複、量化檔、>200GB。含文字 24,653、視覺 19,308、音訊等 4,043、多模態 245 個，約 1,700 億權重 token，上限約 3B 參數（7B–70B LLM 大多不在內）。

**訓練**：Theta-200M／1B／3B，各 80,000 步 × 1,024 視窗，約掃過資料一遍；Muon＋AdamW，單節點 8×H100，3B 用 fp8。

**數字**：94% 的模型其最近鄰潛在向量屬同領域；未見過的 ImageNet ResNet-50 重建後 top-1 60.4%（原 76.3%），10 步潛在空間精修升到 67.4%；小型 CIFAR-10 CNN 在潛在空間訓練達 66% 準確率中位數 2,822 步 vs. Adam 7,934 步（2.8×）；作者估計讓 LLM 直接寫出同一網路權重要約 38,500 token、準確率停在 31.8%，成本 10^17–10^18 FLOPs vs. 潛在法 <10^15。KL 項讓解碼網路更抗噪（62.8% vs. 57.5%）。

**限制**：重建有損；測試多為小 CNN／ViT／7.75M GPT-2；需「shell constraint」與重算 BatchNorm 統計否則崩壞；潛在步比 Adam 步貴（200M 約 4–6×、3B 約 40×）；>3B 模型大多缺席；沒有共通的 weight-space 基準；與 GPT-6 Astra 的比較依賴非公開假設。

**主張**：作者推測從潛在空間取樣可用網路「可能使訓練變得不必要」，屬推測而非已證實。模型在 Hugging Face、程式在 GitHub 釋出。

## 出現的術語
- autoencoder／VAE：把資料壓成小向量再還原的模型；VAE 讓壓縮空間平滑可取樣。
- 潛在空間（latent space）：壓縮後的向量空間。
- Muon：一種優化器（訓練時更新權重的演算法）。
- 權重空間（weight space）：把模型參數本身當資料。

## 可能相關的 wiki 頁面
- [[weight-space-models]]、[[parameters]]、[[transformer]]、[[embedding]]
