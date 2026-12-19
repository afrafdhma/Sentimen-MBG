# Laporan Kesimpulan Berbasis Data: Analisis Komentar Warganet tentang MBG
*Dihasilkan otomatis pada 2026-12-20 01:18 | Status Validasi Label: **BELUM TERVALIDASI MANUAL***

---
## 1. Ringkasan Data
- **Jumlah komentar awal (Tahap 0, anonim)**: 1,116
- **Jumlah komentar bersih teranalisis (setelah Tahap 2)**: 1,019 (91.3% dari awal)
- **Platform tercakup**: Facebook (19), Instagram (35), Tiktok (37), Youtube (928)
- **Rentang tanggal**: 2025-12-20 s.d. 2026-12-19
- **Metode pelabelan sentimen**: `lexicon_baseline` (kesesuaian lexicon vs final: 100.00%)
- **Metode pelabelan kategori**: `keyword_rule_terbobot`
- **Status Gold Set manual**: **BELUM TERVALIDASI MANUAL**

## 2. Jawaban Inti: MBG, Perbaikan MBG, atau Kebutuhan Lain?
**Tingkat keyakinan kesimpulan utama: `Rendah`**

| Kelompok Makro | Tanpa Bobot Likes (%) | Dengan Bobot Likes (%) |
|---|---:|---:|
| Dukungan MBG | 7.36% | 8.00% |
| Kritik/perbaikan MBG | 22.57% | 24.77% |
| Kebutuhan lain di luar MBG | 69.87% | 66.93% |

- **Tanpa pembobotan likes**: kelompok terbesar adalah **Kebutuhan lain di luar MBG** (69.87%).
- **Dengan pembobotan likes** (`1 + log1p(likes)`): kelompok terbesar adalah **Kebutuhan lain di luar MBG** (66.93%).

### Top 5 Kebutuhan / Isu Dominan
| Peringkat | Kategori | Jumlah | Tanpa Bobot (%) | Bobot Likes (%) | Sentimen Rata-rata (Tanpa Bobot) | Sentimen Rata-rata (Bobot Likes) | % Negatif |
|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | Lainnya | 546 | 53.58% | 49.43% | +0.020 | -0.011 | 12.1% |
| 2 | Kritik/perbaikan MBG | 230 | 22.57% | 24.77% | -0.391 | -0.379 | 55.2% |
| 3 | Dukungan MBG | 75 | 7.36% | 8.00% | +0.667 | +0.640 | 10.7% |
| 4 | Pendidikan | 67 | 6.58% | 7.74% | +0.090 | +0.117 | 22.4% |
| 5 | Ekonomi | 62 | 6.08% | 6.40% | -0.065 | -0.075 | 22.6% |

## 3. Perbedaan Antar Platform (Hipotesis, Bukan Klaim Demografi Pasti)
- **Facebook** (n=19, rata-rata 22.9 kata/komentar): isu dominan **Lainnya** (31.6%), sentimen negatif 15.8%, positif 47.4%.
- **Instagram** (n=35, rata-rata 10.7 kata/komentar): isu dominan **Kritik/perbaikan MBG** (34.3%), sentimen negatif 28.6%, positif 17.1%.
- **Tiktok** (n=37, rata-rata 6.9 kata/komentar): isu dominan **Lainnya** (37.8%), sentimen negatif 24.3%, positif 40.5%.
- **Youtube** (n=928, rata-rata 24.7 kata/komentar): isu dominan **Lainnya** (55.5%), sentimen negatif 23.0%, positif 20.2%.
- *Catatan hipotesis*: perbedaan nada dan fokus antar platform **diduga** dipengaruhi oleh format konten (video pendek vs unggahan teks/gambar), algoritma rekomendasi tiap platform, serta kemungkinan perbedaan kelompok usia/latar belakang pengguna yang aktif berkomentar. Ini adalah **hipotesis**, bukan fakta demografi terukur.

## 4. Keyword Dominan & 3 Contoh Komentar Representatif per Kategori
### Lainnya
- **Kata kunci TF-IDF**: tidak, anak, makan, buzzer, syukur, gratis, jangan, si
- **Contoh komentar representatif (anonim)**:
  1. "RIBET.ganti uang aja bos"
  2. "​ @alvinjacob15001 orang di pelosok Sekarang ini, jangan kau kira ga ngerti makanan...
Dunia sudah maju lol..😅😅"
  3. "​ @bratacomputer8290 BERSYUKUR LAH KALO GK ANAK2 NYA GK SEPERTI SKRG SUKSES!"

### Kritik/perbaikan MBG
- **Kata kunci TF-IDF**: tidak, enak, makan, tidak enak, anak, mbg, racun, program
- **Contoh komentar representatif (anonim)**:
  1. "@vanH1NNe-.16  siapaa yang ribet toh mas. ini media sosial. sudah resiko nya ada yg tidak sependapat dengan anda. Kalo gak mau dikomen, main kelereng ajaa kek anak 90an 😂
 saya cuma meluruskan kenapa "
  2. "Si popeye kw dan bininya ini mungkin blm baca berita soal anak yg keracunan. Segitu buruknya kualitas makanan yg di sajikan dan lo samain sama nasi box crew film WTF wkwkwk... Lagian makan bergizi ini"
  3. "4:49 keracunan itu karena duitnya di tilep pak 😂😂"

### Dukungan MBG
- **Kata kunci TF-IDF**: tuju, makan, tidak, gizi, mantap, mbg, bagus, makan gizi
- **Contoh komentar representatif (anonim)**:
  1. "Saya sangat setuju adanya MBG ini tetapi sebaiknya hanya untuk sekolah2 di pedesaan atau dipinggiran kota saja supaya lebih bermanfaat, untuk sekolah perkotaan di hapus saja dan biayanya bisa dialihka"
  2. "Saya dukung dedi corbuzier.
Semua orang punya prinsip masing masing.jika dia berkata keras dan sedikit sombong yakinlah dalam diri kita ada kesombonganya masing2.yakinlah dia hanya ingin mengutarakan "
  3. "MBG program bagus. Namun, bangsa Indonesia, terutama pelaku distributor MBG, belum siap mentalnya. Sampai saat ini masih kental mental m4l!nk-nya... 🙏🙏🙏 maaf jika saya mengungkap fakta"

### Pendidikan
- **Kata kunci TF-IDF**: sekolah, guru, makan, anak, tidak, gratis, anak sekolah, uang
- **Contoh komentar representatif (anonim)**:
  1. "investasi masa depan bukan dari makanan, tapi dari disiplin pendidikan yang bagus guru yang tegas dan ajak mereka perkreasi dan berpifikir dari kecil,  jika kalian pikir orang pintar pasti dari keluar"
  2. "Gue menolak karena program MBG ini paling politisi dalam menjaga kekuasaan,di mana yang di butuhkan dalam sistem pendidikan sekarang ialah infrastruktur yang memadai, transformasi, transfortasi yang m"
  3. "Di daerah pelosok seperti kami,makan siang gratis nggak terlalu kami harapkan. Yang kami butuhkan adalah infrastruktur/ jalan. Karna di pelosok seperti kami jalannya masih tanah. Jadi buat anak anak j"

### Ekonomi
- **Kata kunci TF-IDF**: pajak, rakyat, kerja, makan, harga, tidak, bayar, ekonomi
- **Contoh komentar representatif (anonim)**:
  1. "@dororo2597 Soeharto membangun apa? Sumbernya apakah dari Harmoko menteri pr0paganda.. eh penerangan.. wkwk. 32 tahun dipegang Orba, Indonesia gak ada progress dibanding Malaysia yg dipegang Mahathir."
  2. "Lha wong MBG salah satu faktor yang membuat harga sembako dan barang² pasar jadi naek tu gimanaaaaaa😢"
  3. "Ekonomi lokal mana nih . .apalagi UMKM.....sya pelaku UMKM dan owner nya langsung.....belum pernah sama sekali dapat orderan ataupun kerja sama"

## 5. Karakteristik Segmen Komentar (Clustering KMeans)
- Metode vektorisasi: `TF-IDF (unigram+bigram)` | Jumlah klaster optimal: `k = 8` | Silhouette Score: `0.0133`.

- **Segmen 6: Lainnya (campuran/netral; fokus: tidak, rakyat, indonesia)** — 533 komentar (52.3%), platform dominan **Youtube**, rata-rata skor sentimen `+0.017`.
- **Segmen 1: Lainnya (campuran/netral; fokus: anak, jujur, anak sd)** — 96 komentar (9.4%), platform dominan **Youtube**, rata-rata skor sentimen `-0.198`.
- **Segmen 0: Kritik/perbaikan MBG (campuran/netral; fokus: mbg, program, sekolah)** — 94 komentar (9.2%), platform dominan **Youtube**, rata-rata skor sentimen `+0.032`.
- **Segmen 2: Lainnya (campuran/netral; fokus: gratis, makan, siang)** — 82 komentar (8.1%), platform dominan **Youtube**, rata-rata skor sentimen `+0.024`.
- **Segmen 4: Lainnya (campuran/netral; fokus: makan, tidak, suka)** — 79 komentar (7.8%), platform dominan **Youtube**, rata-rata skor sentimen `-0.190`.
- **Segmen 3: Kritik/perbaikan MBG (cenderung negatif; fokus: enak, tidak enak, tidak)** — 59 komentar (5.8%), platform dominan **Youtube**, rata-rata skor sentimen `-0.356`.
- **Segmen 5: Kritik/perbaikan MBG (cenderung positif; fokus: gizi, makan gizi, makan)** — 38 komentar (3.7%), platform dominan **Youtube**, rata-rata skor sentimen `+0.684`.
- **Segmen 7: Lainnya (campuran/netral; fokus: buzzer, deddy, bilang buzzer)** — 38 komentar (3.7%), platform dominan **Youtube**, rata-rata skor sentimen `-0.079`.

## 6. Rekomendasi Kebijakan / Aksi Berbasis Data
- **Prioritas utama — Perdalam kajian kualitatif**: kategori dominan masih bersifat umum; tinjau ulang hasil topik LDA dan perbarui kamus/label kategori untuk menangkap isu spesifik.
- **Prioritas pendamping (Kritik/perbaikan MBG, 22.6%)**: susun kebijakan paralel/terintegrasi agar program makan gratis tidak mengorbankan anggaran kebutuhan lain yang juga disuarakan warganet.
- **Tindak lanjut isu ketiga (Dukungan MBG, 7.4%)**: lakukan monitoring rutin berbasis media sosial + survei lapangan representatif per daerah.
- **Validasi lapangan & gold set**: lengkapi pelabelan manual Gold Set (300–500 sampel) dan kombinasikan temuan media sosial dengan survei tatap muka/data resmi kementerian agar tidak bias populasi digital.

## 7. Keterbatasan Analisis & Transparansi Keyakinan
- **Status validasi manual**: **`BELUM TERVALIDASI MANUAL`**. Sebelum Gold Set diisi, seluruh angka sentimen & kategori harus diperlakukan sebagai indikasi awal.
- **Bias sampel media sosial**: komentar publik FB/IG/TikTok **tidak** merepresentasikan seluruh rakyat Indonesia secara statistik (terutama kelompok non-digital/tidak aktif berkomentar).
- **Sarkasme & konteks implisit**: model lexicon maupun transformer Bahasa Indonesia tetap rentan salah menangkap sarkasme, sindiran halus, atau bahasa daerah.
- **Potensi bot/buzzer/amplifikasi**: heuristik awal menandai **111 komentar (9.95%)** berindikasi duplikasi, frekuensi akun tinggi, atau pola template.
- **Ukuran data & ketidakseimbangan**: total komentar bersih = 1,019 (platform terkecil = 19; ambang peringatan = 300).
- **Performa model ML**:
  - Kategori: Linear SVM (baseline) | F1-macro test = 0.7217 (BELUM TERVALIDASI MANUAL (menggunakan label otomatis))
  - Sentimen: Random Forest (class_weight) | F1-macro test = 0.7013 (BELUM TERVALIDASI MANUAL (menggunakan label otomatis))
- **Perubahan topik dari waktu ke waktu**: opini warganet sensitif terhadap berita/kejadian viral pada rentang tanggal pengambilan data (2025-12-20 s.d. 2026-12-19).

### Ringkasan Tingkat Keyakinan Kesimpulan Utama: **`Rendah`**
- Penilaian didasarkan pada ketersediaan validasi Gold Set, kecukupan ukuran sampel per platform, dan nilai F1-macro klasifikasi.