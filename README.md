# Indonesian Stock News Sentiment Analysis Pipeline

> **Status: Masih dalam proses pengembangan**

Pipeline otomatis untuk mengumpulkan, membersihkan, dan menganalisis sentimen berita saham Indonesia. Sistem mengambil artikel dari Google News, melakukan preprocessing teks, mengklasifikasikan sentimen, serta menghasilkan analisis pasar mingguan menggunakan Gemini API.

---

## Fitur

### Pengumpulan Berita Saham

Mengambil berita saham Indonesia dari Google News RSS, membuka URL asli artikel, lalu mengekstrak:

- Judul
- Isi artikel
- Tanggal publikasi
- URL sumber

Data artikel mentah disimpan ke Supabase.

---

### Preprocessing Teks

Artikel diproses melalui beberapa tahapan:

- Text cleaning
- Case folding
- Normalisasi kata tidak baku
- Tokenization
- Stopword removal
- Indonesian text preprocessing

---

### Analisis Sentimen

Sentimen artikel dianalisis menggunakan pendekatan lexicon-based dan diklasifikasikan menjadi:

- Positive
- Neutral
- Negative

Sistem juga menghasilkan polarity score untuk setiap artikel.

---

### Analisis Pasar Mingguan

Gemini API digunakan untuk menganalisis kumpulan berita mingguan dan menghasilkan:

- Ringkasan kondisi pasar
- Indikasi arah IHSG
- Anomali atau sinyal saham
- Tren sektor
- Faktor pendorong dan risiko
- Tingkat keyakinan analisis

---

### Dashboard

Dashboard Streamlit digunakan untuk menampilkan:

- Jumlah artikel yang dianalisis
- Ringkasan pasar mingguan
- Indikasi arah IHSG
- Tingkat keyakinan
- Distribusi sentimen
- Daftar anomali saham

> Dashboard masih dalam proses pengembangan.

---

## Workflow

```text
Google News RSS
        ↓
Scraping dan ekstraksi artikel
        ↓
Penyimpanan data mentah ke Supabase
        ↓
Cleaning dan preprocessing teks
        ↓
Lexicon-based sentiment analysis
        ↓
Visualisasi sentimen
        ↓
Analisis mingguan dengan Gemini API
        ↓
Streamlit dashboard
```

Pipeline harian dan analisis mingguan dijalankan secara otomatis menggunakan GitHub Actions.

## Struktur Project

```text
news_sentimen/
├── .github/
│   └── workflows/
│       └── schedule.yml
├── db/
│   └── database.py
├── src/
│   ├── analysis.py
│   ├── cleaning.py
│   ├── dashboard.py
│   ├── report.py
│   ├── scraper.py
│   └── sentiment.py
├── .gitignore
├── requirements.txt
└── README.md
```

---

## Catatan Pengembangan
- Penyempurnaan dashboard
- Peningkatan akurasi analisis sentimen
- Penambahan sumber berita
- Peningkatan error handling
- Evaluasi model NLP yang lebih lanjut

---
