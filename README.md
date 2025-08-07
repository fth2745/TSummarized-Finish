🧠 [UMT5-Tabanlı Türkçe Metin Özetleme Çözümü](https://huggingface.co/RegenAI/umt5-small-turkish-summary)


## 🧾 Abstract

Bu çalışma, Google tarafından sunulan `umt5-small` modelini temel alan bir Türkçe metin özetleme sistemini tanıtmaktadır. Transformer mimarisi üzerine inşa edilen bu sistem, uzun metinleri anlamlı ve kısa özetlere dönüştürmek amacıyla uçtan uca bir eğitim, değerlendirme ve test süreci sunar. Model, Türkçe diline özel olarak optimize edilmiş tokenizasyon, gelişmiş dikkat mekanizmaları ve özelleştirilmiş eğitim stratejileri ile yüksek kaliteli özetler üretmeyi hedeflemektedir.

---

### 📦 Özellikler

- **Model**: `google/umt5-small` (MT5)  
- **Dil**: Türkçe (`tr_TR`)  
- **Paralel Öğrenme**: Karışık kesirli hassasiyet (AMP) opsiyonel  
- **Optimizasyon**: AdamW + Lookahead  
- **Öğrenme Hızı Planlayıcı**: `get_linear_schedule_with_warmup`  
- **Erken Durdurma**: Sabit sabır değeri (`EARLY_STOPPING_PATIENCE`)  
- **Grad Accumulation**: Desteklenir  
- **Değerlendirme**: ROUGE-1, ROUGE-2, ROUGE-L, METEOR

## 🔧 Architecture

              Türkçe Haber Metni
                        ↓
        ┌──────────────────────────────┐
        │   Tokenizer (MT5Tokenizer)   │
        └──────────────────────────────┘
                        ↓
         Input Token IDs & Attention Mask
                        ↓
    ┌───────────────────────────────────────────┐
    │        Encoder-Decoder (UMT5-Small)       │
    └───────────────────────────────────────────┘
                        ↓
        Teacher Forcing ile Hedef Özet
                        ↓
              Cross-Entropy Loss
                        ↓
           Backpropagation & Optimizer
                        ↓
          Lookahead (AdamW) + Scheduler
                        ↓
            En İyi Ağırlıkların Saklanması
                        ↓
         ┌─────────────────────────────┐
         │       Model Inference       │
         └─────────────────────────────┘
                        ↓
            Türkçe Otomatik Özetleme

---

**📂 Datasets Used**

Dataset | Description
--------|------------
Yenigün Türkçe Haber Özeti | Tek cümlelik özetli haber verisi (CSV formatında)

Veri seti aşağıdaki formatta hazırlanmıştır:

- `text`: Özetlenecek metin  
- `summary`: Hedef özet

Veri oranları:

- %70 Eğitim  
- %20 Doğrulama  
- %10 Test

---

**🧪 Training Summary**

- Mixed Precision (AMP): Opsiyonel  
- Optimizer: Lookahead + AdamW  
- LR Scheduler: Linear Warmup  
- Epochs: 25  
- Batch Size: 16  
- Early Stopping (patience = 3)  
- Gradient Accumulation: 4 adımda
**📈 Evaluation Features**

- ROUGE‑1, ROUGE‑2, ROUGE‑L (Türkçe için kabul edilebilir aralıklarla değerlendirilmiş)
- METEOR (mekanik dil yerine anlamsal uygunluk üzerine vurgu)
- Hata dağılımı / örnek bazlı analiz (örneğin hata histogramı, yanlış sınıflandırma örnekleri gibi)
- Yüksek güvenimli yanlış özetlerin loglanması

---

**🔢 Performance on Standard Metrics**

Aşağıdaki tabloda modelin Hugging Face model kartında yer alan özet performans metrikleri ve Türkçede kabul gören aralıklarla kıyaslaması yer almaktadır :contentReference[oaicite:0]{index=0}:

| Metric     | Model Score | Acceptable Range (Turkish) | Interpretation                      |
|------------|-------------|-----------------------------|-------------------------------------|
| ROUGE‑1    | 0.42        | 0.30 – 0.45                 | İyi (> 0.40)                        |
| ROUGE‑2    | 0.26        | 0.15 – 0.30                 | Ortalama düzeyde ve kabul edilebilir |
| ROUGE‑L    | 0.36        | 0.28 – 0.40                 | Akıcı ve yapısal benzerlikte iyi    |
| METEOR     | 0.33        | 0.25 – 0.38                 | İyi düzeyde anlamsal ve leksikal eşleşme |

---
