# BIST 100 Hisse Yönü ve Portföy Trend Tahmini

BIST 100 içinden farklı sektörlerden seçilen **10 hisse** ve **XU100** endeksinin **2021–2025 haftalık** verileriyle gelecek hafta yön tahmini (`Target_1W`), olasılık tabanlı **Portföy Trend Skoru** ve **2025 yılı haftalık backtest** analizi.

---

## 1. Proje Kapsamı ve Veri Seti
- **Hisseler (Eşit %10 Portföy Ağırlığı):** `THYAO.IS`, `TUPRS.IS`, `ASELS.IS`, `BIMAS.IS`, `AKBNK.IS`, `GARAN.IS`, `KCHOL.IS`, `SAHOL.IS`, `EREGL.IS`, `TCELL.IS`
- **Referans Endeks (Benchmark):** `XU100.IS`
- **Veri Frekansı:** Haftalık (`interval='1wk'`, `auto_adjust=True`)
- **Temiz İşlenmiş Veri (`data/processed/bist10_features.csv`):** `2.410` satır × `16` sütun (`0 NaN`)
  - **Eğitim (Mayıs 2021 – Aralık 2024):** `1.900` satır (`%57,58` yükseliş haftası)
  - **Test (2025 — 51 Hafta):** `510` satır (`%50,39` yükseliş haftası)
- **Kullanılan 11 Teknik Gösterge:** `Return_1W`, `Return_4W`, `Return_12W`, `RSI_14`, `MACD`, `MACD_Signal`, `EMA_Diff`, `BB_Width`, `Volatility_12W`, `Volume_Change`, `XU100_Rel_Strength`

---

## 2. Model Performans Sonuçları (2025 Test Dönemi)

Her iki modelde eğitim dönemindeki sınıf dengesizliğine karşı `class_weight="balanced"` kullanılmış; Random Forest aşırı öğrenmeyi azaltmak için `n_estimators=200, max_depth=3, min_samples_leaf=20` ile yapılandırılmıştır.

| Model | Train Acc | Test Acc | Precision | Recall (`1`) | Recall (`0`) | F1-Score | Weighted F1 | ROC-AUC |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **Logistic Regression** | `%55,32` | `%47,45` | `%48,41` | `%65,37` | `%29,25` | `0,556` | `0,457` | `0,466` |
| **Random Forest** | `%63,53` | `%48,24` | `%48,73` | `%52,14` | `%44,27` | `0,504` | `0,482` | `0,470` |

- **Random Forest En Önemli 3 Özellik:** `Volume_Change` (`%17,60`), `Return_1W` (`%16,52`), `Volatility_12W` (`%11,91`).

### Güven Eşiği (Threshold) Analizi
| Model | Eşik (`Prob >=`) | Tahmin Sayısı | Gözlem Oranı | Doğruluk | Ort. Haftalık Getiri |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | `0,50` | `347` | `%68,04` | `%48,41` | `-%0,03` |
| Logistic Regression | `0,55` | `170` | `%33,33` | `%49,41` | `-%0,42` |
| Logistic Regression | `0,60` | `48` | `%9,41` | `%50,00` | `+%0,40` |
| Random Forest | `0,50` | `275` | `%53,92` | `%48,73` | `-%0,12` |
| Random Forest | `0,55` | `5` | `%0,98` | `%60,00` | `+%0,09` |
| Random Forest | `0,60` | `2` | `%0,39` | `%50,00` | `+%0,78` |

---

## 3. 2025 Haftalık Backtest Sonuçları (Başlangıç = 100 TL)

| Strateji | Toplam Getiri (%) | Maksimum Düşüş (%) | Açıklama |
|---|---:|---:|---|
| **10 Hisse Sepeti (Al & Tut)** | `+%19,64` | `-%18,16` | 51 hafta boyunca eşit ağırlıklı tam yatırım |
| **XU100 (Al & Tut)** | `+%13,63` | `-%16,80` | BIST 100 endeksi referansı |
| **LR (Hisse Seçimli)** | `+%9,90` | `-%19,56` | Her hafta `LR_Pred == 1` olan hisseleri eşit ağırlıkla tut |
| **RF (Hisse Seçimli)** | `+%5,78` | `-%19,26` | Her hafta `RF_Pred == 1` olan hisseleri eşit ağırlıkla tut |
| **RF (Portföy Skoru >= 0,50)** | `-%3,01` | `-%23,29` | Ortalama olasılık `>= 0,50` ise tam sepet, değilse nakit (`32/51` hafta) |
| **LR (Portföy Skoru >= 0,50)** | `-%3,53` | `-%19,27` | Ortalama olasılık `>= 0,50` ise tam sepet, değilse nakit (`36/51` hafta) |

---

## 4. Klasör ve Dosya Yapısı

```text
bist-ml-prediction/
├── data/
│   ├── raw/
│   │   ├── bist10_raw.csv                  # 10 hissenin ham haftalık OHLCV verisi
│   │   └── xu100_raw.csv                   # XU100 endeksi ham haftalık verisi
│   └── processed/
│       └── bist10_features.csv             # Temizlenmiş 2.410 x 16 final özellik tablosu
├── notebooks/
│   ├── 01_veri_hazirlama_semih.ipynb       # Faz 1: Veri çekme, temizleme, özellikler, EDA
│   ├── 02_modelleme_seha.ipynb             # Faz 2: LR & RF eğitimi, Feature Importance
│   └── 03_karsilastirma_portfoy_samet.ipynb# Faz 3: Metrikler, eşik analizi, portföy & backtest
├── outputs/
│   ├── predictions/
│   │   └── test_predictions.csv            # 2025 test tahminleri ve olasılıkları (510 x 9)
│   ├── metrics/
│   │   ├── feature_importance.csv
│   │   ├── model_comparison.csv
│   │   ├── stock_level_comparison.csv
│   │   ├── threshold_analysis.csv
│   │   ├── backtest_all_strategies.csv
│   │   ├── samet_model_karsilastirma.csv
│   │   ├── samet_performans.csv
│   │   └── samet_haftalik_backtest.csv
│   └── figures/
│       ├── normalized_prices.png
│       ├── correlation_heatmap.png
│       ├── feature_importance.png
│       ├── confusion_and_roc.png
│       ├── samet_portfoy_2025.png
│       └── backtest_comparison.png
├── presentation/                           # Sunum dosyaları
├── .gitignore
├── requirements.txt
└── README.md
```

---

## 5. Kurulum ve Sıfırdan Çalıştırma

```bash
pip install -r requirements.txt
```

Notebook dosyaları sırayla çalıştırılmalıdır:
1. `notebooks/01_veri_hazirlama_semih.ipynb`
2. `notebooks/02_modelleme_seha.ipynb`
3. `notebooks/03_karsilastirma_portfoy_samet.ipynb`

---

## 6. Kısıtlar ve Bulgular
- **Rejim Değişimi:** 2021–2024 yüksek enflasyonlu yükseliş döneminden 2025 yatay piyasasına geçiş nedeniyle modeller 2025 test setinde standart `%50` eşiğinde Al & Tut stratejisini geçememiştir.
- **Nominal Getiri:** Tüm getiriler nominal TL üzerinden hesaplanmıştır; komisyon, fiyat kayması (*slippage*) ve nakitte kalınan haftalardaki mevduat/repo getirisi dahil edilmemiştir.

---

## Ekip
- **Semih Coşkun:** Veri Toplama, Temizleme ve Özellik Mühendisliği
- **Seha:** Modelleme ve Olasılık Üretimi
- **Samet Ertuğrul Kurum:** Model Karşılaştırma, Portföy Trend Skoru ve Backtest
