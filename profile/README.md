# BIST-PERA: Hybrid AI & Sentiment-Driven Portfolio Optimization

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Python](https://img.shields.io/badge/python-3.9%2B-blue)
![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?logo=docker&logoColor=white)
![Status](https://img.shields.io/badge/status-active-success.svg)
![Borsa Istanbul](https://img.shields.io/badge/market-BIST--100-red)

**BIST-PERA**, Borsa İstanbul (BIST) pay piyasası için geliştirilmiş, **Doğal Dil İşleme (NLP)** ve **Makine Öğrenmesi** tabanlı hibrit bir robo-danışman sistemidir. 

Bu proje, geleneksel portföy yönetim modellerinin (Markowitz vb.) eksik kaldığı "yatırımcı duyarlılığı" ve "haber etkisi" faktörlerini; **GDELT** veri tabanı, **FinBERT** ve **Black-Litterman** modeli kullanarak matematiksel optimizasyon sürecine entegre eder.

---

## 🚀 Projenin Amacı ve Özgün Değeri

Geleneksel modeller piyasaları rasyonel kabul ederken, BIST-PERA piyasaların **duygusal** olduğunu kabul eder. 

* **Alternatif Veri:** Sadece fiyatlara değil, küresel ve yerel haber akışlarına (GDELT) bakar.
* **Hibrit Zeka:** Kantitatif verileri **XGBoost** ile, nitel verileri (haberleri) **FinBERT** ile işler.
* **Dinamik Optimizasyon:** Duygu skorlarını Black-Litterman modeline bir "Yatırımcı Görüşü" (Investor View) olarak besler.

## 🏗️ Sistem Mimarisi

BIST-PERA, mikroservis mimarisi üzerine kurgulanmıştır ve aşağıdaki veri akışını izler:

1.  **Veri Toplama:** Yahoo Finance (Fiyat) + GDELT Project (Haberler).
2.  **NLP Motoru:** FinBERT ile haberlerin duygu analizi (Sentiment Scoring).
3.  **Tahmin Motoru:** XGBoost ile teknik getiri tahmini.
4.  **Optimizasyon:** Black-Litterman modeli ile "Posterior" portföy ağırlıklarının hesaplanması.

![System Architecture](docs/images/architecture_diagram.png)
*(Görsel temsilidir, proje dökümantasyonundan güncellenecektir)*

## 🛠️ Teknolojiler

Proje aşağıdaki teknoloji yığını üzerinde çalışmaktadır:

* **Dil:** Python 3.9+
* **AI/ML:** PyTorch, HuggingFace (Transformers), XGBoost, Scikit-learn
* **Veri & Veritabanı:** PostgreSQL, TimescaleDB, Google BigQuery (GDELT için)
* **Altyapı:** Docker, Docker Compose
* **Finansal Kütüphaneler:** PyPortfolioOpt, Yfinance

## ⚡ Kurulum ve Kullanım

Projeyi yerel ortamınızda çalıştırmak için aşağıdaki adımları izleyin:

### Ön Gereksinimler
* Docker & Docker Compose
* Python 3.9+ (Geliştirme için)
* Git

### Adım 1: Depoyu Kopyalayın
```bash
git clone [https://github.com/BIST-PERA/bist-pera-core.git](https://github.com/BIST-PERA/bist-pera-core.git)
cd bist-pera-core