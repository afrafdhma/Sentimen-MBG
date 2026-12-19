# Paket Hasil Bersih: Analisis Komentar Warganet tentang MBG
*Disusun otomatis pada 2026-12-20 01:21 | Status Validasi Label: **BELUM TERVALIDASI MANUAL***

## 1. Struktur Folder
- `data_bersih/` — Data komentar bersih beranonim (tanpa username asli) & seluruh tabel ringkasan.
- `grafik/` — Seluruh grafik PNG resolusi bersih (EDA, Corong Cleaning, Word Cloud sebelum/sesudah, Word Cloud per platform, Word Cloud per sentimen, Top 20 n-gram, Heatmap, Network Graph, PCA/t-SNE, Evaluasi ML) + `topic_lda_interaktif.html`.
- `laporan/` — Laporan kesimpulan otomatis dalam format Markdown (`.md`) dan PDF (`.pdf`).
- `validasi_gold_set/` — Sampel 400 komentar terstratifikasi untuk validasi pelabelan manual.
- `daftar_sumber_postingan.csv` — Daftar lengkap URL postingan publik sumber data beserta jumlah komentar awal & bersih.

## 2. Ringkasan Data & Etika Anonimisasi
- **Total komentar awal (publik, asli)**: **2,232** (tanpa data dummy/sintetis).
- **Total komentar bersih teranalisis**: **1,019** (45.7% lolos cleaning total + stemming Sastrawi).
- **Privasi**: Seluruh username telah di-hash menggunakan **SHA-256 + salt** (`username_hash`) dan PII (nomor HP, email, NIK, angka pribadi) telah dibersihkan sebelum disimpan ke disk.

## 3. Ringkasan Sentimen Global
| Sentimen | Jumlah | Tanpa Bobot (%) | Bobot Likes (%) | Total Likes |
|---|---:|---:|---:|---:|
| Positif | 217 | 21.30% | 21.80% | 4,007 |
| Netral | 567 | 55.64% | 52.97% | 7,204 |
| Negatif | 235 | 23.06% | 25.23% | 4,129 |

## 4. Daftar Sumber Postingan Publik
| Platform | URL Postingan Publik | Komentar Awal | Komentar Bersih | Rentang Tanggal |
|---|---|---:|---:|---|
| Facebook | https://www.facebook.com/gerakanpemudaansor/posts/lanjut-atau-nggak-nih-mbg-program-makan-bergizi-gratis-mbg-niatnya-sih-mulia-men/1221910359979655/ | 20 | 8 | 2025-09-27 s.d. 2025-09-30 |
| Facebook | https://www.facebook.com/PrabowoSubianto/posts/hari-ini-saya-kembali-meninjau-pelaksanaan-program-makan-bergizi-gratis-kali-ini/1173141794179177/ | 18 | 9 | 2025-02-11 s.d. 2025-09-19 |
| Facebook | https://www.facebook.com/KOMPAScom/videos/program-makan-bergizi-gratis-mbg-tidak-hanya-mendukung-pemenuhan-gizi-anak-tetap/1202261875677756/ | 4 | 2 | 2026-12-13 s.d. 2026-12-13 |
| Instagram | https://www.instagram.com/p/Dg9nTxFhtPk/ | 30 | 14 | 2026-12-16 s.d. 2026-12-17 |
| Instagram | https://www.instagram.com/p/DhF-QLInCKB/ | 30 | 14 | 2026-12-19 s.d. 2026-12-19 |
| Instagram | https://www.instagram.com/p/DasFJmvpsPP/ | 28 | 7 | 2026-07-19 s.d. 2026-07-19 |
| TikTok | https://www.tiktok.com/@detikcom/video/7701989103956544769 | 20 | 12 | 2026-10-29 s.d. 2026-12-19 |
| TikTok | https://www.tiktok.com/@kementanri/video/7431038721254018310 | 16 | 13 | 2024-10-29 s.d. 2024-11-07 |
| TikTok | https://www.tiktok.com/@inilahcom/video/7719063402525560072 | 15 | 12 | 2026-12-15 s.d. 2026-12-19 |
| Tiktok | https://www.tiktok.com/@detikcom/video/7701989103956544769 | 20 | 12 | 2026-10-29 s.d. 2026-12-19 |
| Tiktok | https://www.tiktok.com/@kementanri/video/7431038721254018310 | 16 | 13 | - s.d. - |
| Tiktok | https://www.tiktok.com/@inilahcom/video/7719063402525560072 | 15 | 12 | 2026-12-15 s.d. 2026-12-19 |
| YouTube | https://www.youtube.com/watch?v=EEmfTnEhVJ0 | 250 | 232 | 2025-12-20 s.d. 2025-12-20 |
| YouTube | https://www.youtube.com/watch?v=FC70e7eOov4 | 250 | 237 | 2025-12-20 s.d. 2025-12-20 |
| YouTube | https://www.youtube.com/watch?v=OfF7_9oy25U | 250 | 230 | 2025-12-20 s.d. 2025-12-20 |
| YouTube | https://www.youtube.com/watch?v=ME6MIGjPMc4 | 126 | 116 | 2025-12-20 s.d. 2026-09-20 |
| YouTube | https://www.youtube.com/watch?v=-LWhGAqK2sI | 46 | 42 | 2025-12-20 s.d. 2026-06-20 |
| YouTube | https://www.youtube.com/watch?v=E3HOJvvRSE0 | 41 | 37 | 2025-12-20 s.d. 2026-04-20 |
| YouTube | https://www.youtube.com/watch?v=Grhk4g-HtgA | 16 | 15 | 2026-07-20 s.d. 2026-07-20 |
| YouTube | https://www.youtube.com/watch?v=zanbErsWZNo | 15 | 13 | 2026-04-20 s.d. 2026-04-20 |
| YouTube | https://www.youtube.com/watch?v=1PSP6HDNsGk | 6 | 6 | 2025-12-20 s.d. 2025-12-20 |
| Youtube | https://www.youtube.com/watch?v=EEmfTnEhVJ0 | 250 | 232 | 2025-12-20 s.d. 2025-12-20 |
| Youtube | https://www.youtube.com/watch?v=FC70e7eOov4 | 250 | 237 | 2025-12-20 s.d. 2025-12-20 |
| Youtube | https://www.youtube.com/watch?v=OfF7_9oy25U | 250 | 230 | 2025-12-20 s.d. 2025-12-20 |
| Youtube | https://www.youtube.com/watch?v=ME6MIGjPMc4 | 126 | 116 | 2025-12-20 s.d. 2026-09-20 |
| Youtube | https://www.youtube.com/watch?v=-LWhGAqK2sI | 46 | 42 | 2025-12-20 s.d. 2026-06-20 |
| Youtube | https://www.youtube.com/watch?v=E3HOJvvRSE0 | 41 | 37 | 2025-12-20 s.d. 2026-04-20 |
| Youtube | https://www.youtube.com/watch?v=Grhk4g-HtgA | 16 | 15 | 2026-07-20 s.d. 2026-07-20 |
| Youtube | https://www.youtube.com/watch?v=zanbErsWZNo | 15 | 13 | 2026-04-20 s.d. 2026-04-20 |
| Youtube | https://www.youtube.com/watch?v=1PSP6HDNsGk | 6 | 6 | 2025-12-20 s.d. 2025-12-20 |

## 5. Metode Pengumpulan & Keterbatasan
- **TikTok, Instagram, Facebook**: Dikumpulkan langsung dari postingan publik yang terlihat di browser Google Chrome pengguna (tanpa API berbayar & tanpa melewati CAPTCHA).
- **YouTube**: Dikumpulkan dari video publik kanal berita & diskusi MBG menggunakan `youtube-comment-downloader` (tanpa API key/login).
- **Keterbatasan**: Sampel didominasi YouTube (belum seimbang antar platform), menggunakan `lexicon_baseline` + `keyword_rule_terbobot`, dan **belum divalidasi manual** lewat Gold Set. Untuk meningkatkan akurasi, isi `validasi_gold_set/gold_set_untuk_label_manual.csv` dan jalankan ulang notebook di Google Colab dengan `USE_TRANSFORMER_SENTIMENT = True`.
