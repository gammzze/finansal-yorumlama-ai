# 📊 Finansal AI Analiz Asistanı

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![Claude API](https://img.shields.io/badge/Claude%20API-D97757?logo=anthropic&logoColor=white)

Şirketlerin yıllık gelir, gider ve kârlılık verilerini gerçek borsa kaynaklarından çekip, hesaplanan finansal oranlar üzerinden yapay zekâ ile doğal dilde yorumlayan bir analiz asistanı.

🔗 **Canlı demo:** [finansal-yorumlama-ai.streamlit.app](https://finansal-yorumlama-ai-kstzitmydrofsg2g3ivuxc.streamlit.app)

<img width="951" height="401" alt="Finansal AI Analiz Asistanı ekran görüntüsü" src="https://github.com/user-attachments/assets/5cdce29b-8e34-4961-9e09-563325191ed1" />

## 🎯 Proje ne yapıyor?

1. **Veri çekme:** `yfinance` kütüphanesi ile seçilen şirketlerin (Apple, Microsoft, Tesla, Amazon vb.) gerçek gelir tablolarını çeker.
2. **Analiz:** Ham finansal verilerden net kâr marjı, brüt kâr marjı, operasyonel kâr marjı ve yıllık gelir büyüme oranını hesaplar.
3. **Yapay zekâ ile yorumlama:** Hesaplanan oranları Claude modeline yapılandırılmış biçimde sunar ve kullanıcının sorularına yalnızca bu verilere dayanan cevaplar üretir.
4. **Etkileşimli sohbet:** Kullanıcı birden fazla şirketi karşılaştırabilir ve önceki soruları hatırlayan bir sohbet botuyla serbestçe soru sorabilir.

## 🏗️ Mimari

```text
yfinance ──► pandas ile oran hesaplama ──► yapılandırılmış veri metni
                                                   │
Kullanıcı sorusu ──► Streamlit sohbet ──► Claude API (system prompt + veri + konuşma geçmişi)
                                                   │
                                     Veriye dayalı cevap ──► Streamlit arayüzü
```

## 💡 Öne çıkan teknik detaylar

- **Uydurmayı (halüsinasyonu) önleme:** Modele ham veri yerine önceden hesaplanmış ve doğrulanmış oranlar veriliyor. Bu, RAG'e benzer bir yaklaşım.
- **System prompt ile davranışı sınırlama:** Bot, elindeki verinin dışına çıkmayacak şekilde talimatlandırıldı. Sorulan şirket veri setinde yoksa bunu açıkça söylüyor.
- **Konuşma hafızası:** Streamlit `session_state` ile konuşma geçmişi korunuyor. Bot önceki soruları hatırlayarak bağlama uygun cevap veriyor.

## 🛠️ Kullanılan teknolojiler

| Katman | Teknoloji |
|---|---|
| Veri kaynağı | yfinance |
| Veri işleme | Python, pandas |
| Yapay zekâ | Anthropic Claude API |
| Arayüz ve yayın | Streamlit, Streamlit Community Cloud |
| Grafik | matplotlib |

## 🚀 Yerelde çalıştırma

```bash
# Depoyu klonla
git clone https://github.com/gammzze/finansal-yorumlama-ai.git
cd finansal-yorumlama-ai

# Sanal ortam oluştur ve etkinleştir
conda create -n finansal python=3.11
conda activate finansal

# Gerekli kütüphaneleri kur
pip install -r requirements.txt

# .env dosyası oluştur ve kendi API anahtarını ekle
echo ANTHROPIC_API_KEY=senin_anahtarin > .env

# Uygulamayı başlat
streamlit run app.py
```

## 📁 Proje yapısı

```text
finansal-yorumlama-ai/
├── app.py          # Streamlit uygulaması: veri, oranlar, tablo ve sohbet
├── veri_cek.py     # yfinance ile veri çekme ve oran hesaplama
├── yorumla.py      # Tek şirket için yapay zekâ yorumu (komut satırı)
├── chatbot.py      # Komut satırı sohbet botu
├── grafik_ciz.py   # Kâr marjı karşılaştırma grafiği
└── requirements.txt
```

## 📌 Gelecek planları

- [ ] Likidite ve borçluluk oranlarının eklenmesi
- [ ] Sektör ortalamasıyla karşılaştırma
- [ ] PDF rapor çıktısı
- [ ] Kullanıcının kendi CSV/Excel verisini yükleyebilmesi

## 👤 Geliştirici

**Gamze Ayar** · Kocaeli Üniversitesi, Bilişim Sistemleri Mühendisliği · [GitHub](https://github.com/gammzze)
