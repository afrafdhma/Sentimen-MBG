# Analisis Sentimen dan Topik Komentar Warganet terhadap Program MBG

Proyek NLP Bahasa Indonesia end-to-end untuk menganalisis komentar publik mengenai program **Makan Bergizi Gratis (MBG)** lintas platform (**Facebook, Instagram, TikTok, dan YouTube**) guna menjawab pertanyaan riset:

> *"Dari komentar warganet, apa yang sebenarnya paling dibutuhkan anak dan rakyat Indonesia: MBG, perbaikan MBG, atau kebutuhan lain di luar MBG?"*

Seluruh data dalam repositori ini adalah **komentar publik asli tanpa data dummy/sintetis**, dan seluruh identitas pengguna telah dianonimkan (hash `SHA-256` dengan salt serta pembersihan PII) sebelum disimpan.

---

## Ringkasan Data

| Metrik | Nilai |
|---|---|
| Total komentar publik awal | 1.116 |
| Total komentar bersih teranalisis | 1.019 (91,3%) |
| Sebaran platform (data bersih) | YouTube: 928, TikTok: 37, Instagram: 35, Facebook: 19 |
| Jumlah URL postingan sumber | 30 URL publik |
| Rentang tanggal data | 2025-12-20 s.d. 2026-12-19 |
| Deteksi heuristik bot/buzzer | 111 komentar (9,95%) |
| Status validasi manual (Gold Set) | BELUM TERVALIDASI MANUAL |
| Tingkat keyakinan kesimpulan utama | Rendah (bias platform ke YouTube dan belum ada Gold Set manual) |

Daftar lengkap URL sumber tersedia pada [daftar_sumber_postingan.csv](hasil_bersih_mbg/daftar_sumber_postingan.csv).

---

## Hasil Sentimen dan Kategori Kebutuhan

### Distribusi Sentimen Global

| Sentimen | Jumlah | Tanpa Bobot (%) | Bobot Likes (%) | Total Likes |
|---|---:|---:|---:|---:|
| Netral | 567 | 55,64% | 52,97% | 7.204 |
| Negatif | 235 | 23,06% | 25,23% | 4.129 |
| Positif | 217 | 21,30% | 21,80% | 4.007 |

### Perbandingan Kelompok Makro

| Kelompok Makro | Tanpa Bobot Likes (%) | Dengan Bobot Likes (%) |
|---|---:|---:|
| Dukungan MBG | 7,36% | 8,00% |
| Kritik/perbaikan MBG | 22,57% | 24,77% |
| Kebutuhan lain di luar MBG | 69,87% | 66,93% |

### Top 5 Kategori Kebutuhan / Isu

| No. | Kategori | Jumlah | Tanpa Bobot (%) | Bobot Likes (%) | Rata-rata Sentimen | % Negatif |
|---:|---|---:|---:|---:|---:|---:|
| 1 | Lainnya | 546 | 53,58% | 49,43% | +0,020 | 12,1% |
| 2 | Kritik/perbaikan MBG | 230 | 22,57% | 24,77% | -0,391 | 55,2% |
| 3 | Dukungan MBG | 75 | 7,36% | 8,00% | +0,667 | 10,7% |
| 4 | Pendidikan | 67 | 6,58% | 7,74% | +0,090 | 22,4% |
| 5 | Ekonomi | 62 | 6,08% | 6,40% | -0,065 | 22,6% |

### Ringkasan Performa Model Machine Learning

Seluruh model dievaluasi dengan pemisahan data sebelum TF-IDF (anti data leakage).

| Tugas | Model Terbaik | Test F1-macro | Catatan Validasi |
|---|---|---:|---|
| Klasifikasi Kategori | Linear SVM (`baseline`) | 0,7217 | BELUM TERVALIDASI MANUAL (label otomatis) |
| Klasifikasi Sentimen | Random Forest (`class_weight`) | 0,7013 | BELUM TERVALIDASI MANUAL (label otomatis) |

---

## Visualisasi Utama

### Word Cloud Sebelum dan Sesudah Cleaning Total

![Word Cloud Sebelum vs Sesudah Cleaning](hasil_bersih_mbg/grafik/cleaning_wordcloud_sebelum_sesudah.png)

### Word Cloud per Sentimen (Positif, Netral, Negatif)

![Word Cloud per Sentimen](hasil_bersih_mbg/grafik/sentimen_wordcloud_pos_net_neg.png)

### Word Cloud per Platform

![Word Cloud per Platform](hasil_bersih_mbg/grafik/cleaning_wordcloud_per_platform.png)

### Corong Data Cleaning dan Top N-Gram

![Corong Data Cleaning](hasil_bersih_mbg/grafik/cleaning_corong_data.png)

![Top 20 Unigram Bigram Trigram](hasil_bersih_mbg/grafik/cleaning_top20_unigram_bigram_trigram.png)

### Sentimen dan Kategori Lintas Platform

![Distribusi Sentimen per Platform](hasil_bersih_mbg/grafik/label_sentimen_per_platform.png)

![Heatmap Kategori x Platform](hasil_bersih_mbg/grafik/label_heatmap_kategori_platform.png)

### Network Graph Co-occurrence dan Segmentasi Komentar

![Network Graph Co-occurrence](hasil_bersih_mbg/grafik/topic_cooccurrence_network.png)

![Visualisasi Klaster PCA dan t-SNE](hasil_bersih_mbg/grafik/segmen_visualisasi_pca_umap.png)

### Evaluasi Model Machine Learning

![Evaluasi Model Kategori](hasil_bersih_mbg/grafik/ml_evaluasi_kategori.png)

![Evaluasi Model Sentimen](hasil_bersih_mbg/grafik/ml_evaluasi_sentimen.png)

---

## Struktur Repositori

```text
.
├── README.md
├── analisis_komentar_mbg_indonesia.ipynb   # Notebook end-to-end (Tahap 0–8) yang sudah dieksekusi
└── hasil_bersih_mbg/
    ├── README_SUMBER_DAN_DATA.md           # Ringkasan sumber dan metodologi
    ├── daftar_sumber_postingan.csv         # 30 URL sumber beserta jumlah komentar
    ├── data_bersih/                        # Seluruh tabel CSV bersih dan ringkasan
    ├── grafik/                             # 20 grafik PNG hasil analisis
    ├── laporan/                            # Laporan akhir format MD dan PDF monokrom
    └── validasi_gold_set/                  # Template 400 sampel validasi manual
```

---

## Dokumen Laporan

- Laporan PDF (format monokrom profesional, 3 halaman): [laporan_kesimpulan_mbg.pdf](hasil_bersih_mbg/laporan/laporan_kesimpulan_mbg.pdf)
- Laporan Markdown: [laporan_kesimpulan_mbg.md](hasil_bersih_mbg/laporan/laporan_kesimpulan_mbg.md)
- Notebook analisis lengkap: [analisis_komentar_mbg_indonesia.ipynb](analisis_komentar_mbg_indonesia.ipynb)

---

## Cara Validasi Lanjutan

1. Buka template `hasil_bersih_mbg/validasi_gold_set/gold_set_untuk_label_manual.csv`.
2. Isi kolom `label_sentimen` (`positif`/`netral`/`negatif`) dan `label_kategori` secara manual.
3. Simpan hasil pengisian sebagai `gold_set_terisi.csv` untuk evaluasi akurasi label otomatis dan perhitungan Cohen's Kappa.

---

## Etika Data dan Keterbatasan

- **Privasi**: Username asli di-hash menggunakan `SHA-256` dengan salt (`username_hash`), dan PII (email, nomor HP, NIK, deret angka pribadi) dibersihkan sebelum penyimpanan.
- **Sumber publik**: Tidak ada akses ke akun privat, grup tertutup, maupun melewati mekanisme CAPTCHA.
- **Keterbatasan utama**: Sampel masih didominasi YouTube (928 dari 1.019 komentar bersih), pelabelan otomatis saat ini memakai `lexicon_baseline` dan `keyword_rule_terbobot` (rentan terhadap sarkasme/sindiran), serta Gold Set belum divalidasi manual. Hasil ini merupakan analisis eksploratif opini digital, bukan survei statistik seluruh penduduk Indonesia.
