# bisindo_translate
Real-Time BISINDO (Bahasa Isyarat Indonesia) Translator using Hybrid Approach (XGBoost &amp; Bi-LSTM + Attention Mechanism) with Flask and MediaPipe.

Aplikasi *Web Dashboard* berbasis *Computer Vision* yang mampu menerjemahkan Bahasa Isyarat Indonesia (BISINDO) secara langsung (*real-time*) menggunakan kamera laptop. Proyek ini dibangun sebagai *Final Project* untuk mata kuliah **Computer Vision**.

## 🚀 Fitur Utama
- **Sistem Hybrid:** Menggunakan kombinasi Machine Learning (**XGBoost**) untuk membaca abjad/angka statis, dan Deep Learning (**Bi-LSTM + Attention**) untuk membaca kata dinamis (gerakan).
- **Feature Extraction Stabil:** Menggunakan **Google MediaPipe Holistic** untuk mengekstrak titik koordinat kerangka tangan dan tubuh, sehingga sistem tetap akurat meskipun pencahayaan berubah atau latar belakang ramai.
- **Smart Standby:** Fitur otomatis yang memblokir prediksi palsu (*hallucination*) saat tidak ada tangan di depan kamera.
- **Web Dashboard Ringan:** Antarmuka responsif menggunakan Flask, Tailwind CSS, dan metode *AJAX Polling* untuk pembaruan teks tanpa *refresh* halaman.

## 🛠️ Tech Stack
- **Bahasa Pemrograman:** Python 3
- **Framework & API:** Flask
- **AI/ML Libraries:** PyTorch, Scikit-Learn, XGBoost, Google MediaPipe
- **Frontend:** HTML5, Tailwind CSS, JavaScript (Fetch API)

## 📁 Struktur Proyek
```text
├── dataset/             # Data latih (Statis & Dinamis) - [Ignored]
├── models/              # Tempat menyimpan bobot model AI (.pth & .pkl)
│   └── dynamic/
│       ├── bilstm_attention.pth
│       └── config.json
├── src/                 # Source code arsitektur AI dan training
│   ├── static_model/
│   └── dynamic_model/
│       ├── bilstm_attention.py
│       └── train.py
├── results/             # Aplikasi web utama
│   ├── templates/       # File HTML UI
│   └── app.py           # Backend Flask API
└── README.md
