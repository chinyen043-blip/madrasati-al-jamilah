# LAPORAN PERANCANGAN, PENGEMBANGAN, DAN PENGUJIAN MEDIA PEMBELAJARAN BAHASA ARAB INTERAKTIF

**Judul Produk:** **مَدْرَسَتِي الجَمِيلَةُ** (*Madrasatī al-Jamīlah*: Petualangan Bahasa Arab Interaktif)  
**Jenis Media:** Media Interaktif *Mufradat* dan *Tarakib* Terpadu Empat Maharah (*Istima'*, *Qira'ah*, *Kalam*, *Kitabah*) Berbasis HTML5 Standalone  
**Tema Materi:** الحَيَاةُ فِي المَدْرَسَةِ (Kehidupan di Sekolah) — Tingkat Pemula (A1 / MTs Kelas VII)

| Keterangan | Detail |
| :--- | :--- |
| **Nama Mahasiswa** | **Asif Saeful Umam** |
| **NIM** | **1242030119** |
| **Tanggal Pengumpulan** | 25 Desember 2026 |
| **Versi Produk** | v1.1 (Hasil Uji Fungsional & Revisi Iteratif) |
| **File Produk Utama** | `index.html` (Mandiri / *Single-File Offline-Ready*, ±132 KB) |
| **Inspirasi Konsep Teknis** | Model pembuatan game edukasi HTML mandiri yang dapat dibuka langsung di Google Chrome Android/Desktop tanpa server (referensi video: *Cara membuat game edukasi dengan ChatGPT*, `youtube.com/shorts/8uRnpfK9Cag`) |

---

## BAB I — ANALISIS KEBUTUHAN PEMBELAJARAN (*Analysis*)

### 1.1 Latar Belakang & Masalah Pembelajaran
Pembelajaran bahasa Arab bagi peserta didik tingkat pemula (MTs/SMP Kelas VII atau mahasiswa tingkat dasar/matrikulasi) umumnya menghadapi empat kendala utama:
1. **Hafalan kosakata (*mufradat*) terpisah dari konteks:** Siswa cenderung menghafal arti kata tunggal tanpa memahami jenis kelamin kata (*mudzakkar*/*mu'annats*), bentuk jamak (*al-jam'*), maupun penggunaannya dalam kalimat.
2. **Kejenuhan terhadap latihan teks statis:** Latihan *tarakib* (*isim isyarah*, *mubtada'-khabar*, *fi'il mudhari'*) di buku cetak minim umpan balik instan sehingga siswa tidak mengetahui letak kesalahannya secara langsung.
3. **Minimnya akses latihan *istima'* dan *kalam*:** Guru sering kekurangan audio penutur asli atau alat latihan pelafalan mandiri di luar jam pelajaran.
4. **Keterbatasan perangkat & kuota internet:** Banyak siswa mengakses materi lewat ponsel Android sederhana. Oleh karena itu, media berbentuk **satu file HTML5 mandiri** (terinspirasi konsep pada video referensi yang dijalankan lewat ZArchiver/Chrome) jauh lebih praktis, ringan, cepat dibuka, serta tetap berjalan tanpa koneksi internet.

### 1.2 Karakteristik Peserta Didik
- **Sasaran:** Remaja awal / mahasiswa pemula (Level CEFR A1) dengan literasi membaca huruf Arab dasar (berharakat).
- **Gaya belajar:** Visual, auditori, dan kinestetik-interaktif (*tap/click & gamification*).
- **Kebutuhan afektif:** Membutuhkan rasa percaya diri melalui *scaffolding* bertahap (misalnya tombol kecepatan audio pelan `0.7x` dan tombol sembunyikan/tampilkan harakat), *feedback* yang ramah, dan penghargaan progres (XP, *streak*, sertifikat digital).

---

## BAB II — DESAIN INSTRUKSIONAL (*Design*)

### 2.1 Keselarasan Tujuan, Materi, Strategi, dan Asesmen

| No | Tujuan Pembelajaran (TP) | Materi Inti | Strategi / Fitur Media | Asesmen / Evaluasi |
| :---: | :--- | :--- | :--- | :--- |
| **1** | Mengidentifikasi makna, harakat, jenis (*mudzakkar*/*mu'annats*), dan bentuk jamak 16 *mufradat* tema sekolah. | 6 kata tempat, 6 perlengkapan, 4 warga sekolah (simetris 8 *mudzakkar* & 8 *mu'annats*). | *Flashcard* 3D dua sisi (Stasiun 1), filter kategori, tombol *audio TTS*, tombol `Tandai / Hafal` di depan & belakang kartu. | Mini-game *Cocokkan Pasangan* (Stasiun 2) + 4 soal evaluasi akhir *Mufradat*. |
| **2** | Menangkap pelafalan kosakata & kalimat pendek Arab melalui pendengaran (*istima'*). | Kosakata & kalimat sederhana tema sekolah dengan variasi kecepatan `0.7x` & `1.0x`. | Mode *Tebak Audio* dengan **penyembunyian teks Arab sebelum menjawab** agar benar-benar menguji menyimak. | 6 sesi latihan *Istima'* (Stasiun 2) + 3 soal audio evaluasi akhir. |
| **3** | Menerapkan *isim isyarah*, *mubtada'-khabar*, dan *fi'il mudhari'* dalam menyusun kalimat (*kitabah*). | `هٰذَا/هٰذِهِ/ذٰلِكَ/تِلْكَ`, keselarasan jenis nominal, dan awalan `أَ/تَ/يَ` + `تَقْرَئِينَ`. | Tabel kaidah ringkas visual + permainan *Susun Kepingan Kata RTL* (Stasiun 3) dengan tombol petunjuk & penjelasan kaidah otomatis. | 5 latihan susun kalimat *Kitabah* + 4 soal *Tarakib* & 2 soal *Kitabah* di evaluasi akhir. |
| **4** | Memahami isi teks bacaan pendek (*qira'ah*) dengan *scaffolding* harakat. | Teks 3 paragraf berjudul **يَوْمِي فِي المَدْرَسَةِ** (±82 kata). | Kamus kontekstual interaktif (ketuk kata mana saja untuk melihat arti + dengar pelafalan) dan *toggle* **Sembunyikan/Tampilkan Harakat**. | 2 soal pemahaman langsung + 2 soal *Qira'ah* pada evaluasi akhir. |
| **5** | Mempraktikkan dialog perkenalan & aktivitas sekolah (*kalam*). | Dialog 7 giliran antara Umar & Fatimah (**لِقَاءٌ فِي سَاحَةِ المَدْرَسَةِ**). | Simulasi gelembung chat audio per baris + putar semua dialog + uji ucap berbasis *Web Speech Recognition* dengan alternatif latihan mandiri. | Umpan balik persentase kecocokan ucap & pencatatan penyelesaian stasiun. |

### 2.2 Alur Pengalaman Belajar (5 Stasiun Gamifikasi)
```
[Header & Hero: Identitas Siswa + Progres + XP/Streak]
        │
        ├── Stasiun 1: كَنْزُ المُفْرَدَاتِ (16 Flashcard + Filter + Audio)
        ├── Stasiun 2: لُعْبَةٌ وَاسْتِمَاعٌ (Cocokkan Pasangan + Tebak Audio)
        ├── Stasiun 3: تَرَاكِيبُ وَكِتَابَةٌ (3 Kaidah Inti + Susun Kata RTL)
        ├── Stasiun 4: قِرَاءَةٌ وَكَلَامٌ (Teks Interaktif + Toggle Harakat + Dialog)
        └── Stasiun 5: التَّقْيِيمُ النِّهَائِيُّ (15 Soal + Diagnostik + Sertifikat PNG)
```

---

## BAB III — PENGEMBANGAN PRODUK & INOVASI (*Development*)

### 3.1 Arsitektur Teknis & Keunggulan Inovasi
Berbeda dengan media statis Canva/slide biasa, **Madrasatī al-Jamīlah** dibangun sebagai **aplikasi web HTML5 single-file mandiri**:
- **Zero-dependency & Offline-first:** Seluruh HTML, CSS, JavaScript, pola geometris SVG, efek suara (*Web Audio API*), dan generator sertifikat (*HTML5 Canvas*) tertanam dalam satu file `index.html` (±132 KB). Dapat dikirim lewat WhatsApp/Google Drive dan dibuka langsung di Chrome.
- **Tipografi Arab & Arah Teks (RTL/Bidi):** Menggunakan *fallback stack* `Amiri`, `Noto Naskh Arabic`, `Traditional Arabic`, tinggi baris lega (`line-height: 1.9–2.35`) agar harakat tidak terpotong, serta `<bdi dir="rtl">` untuk mencegah konflik tanda kurung Arab–Latin.
- **Suara & Gamifikasi Adaptif:** *Web Speech API* (`ar-SA`) untuk pelafalan dengan kontrol kecepatan (`0.7x` / `1.0x`), *Web Audio API* untuk efek suara benar/salah/menang tanpa file `.mp3` eksternal, dan `localStorage` untuk menyimpan XP, *streak*, kosakata hafal, dan nilai terbaik.
- **Sertifikat Digital Otomatis:** Dirender langsung di `<canvas>` (1000×620 px) dan dapat diunduh sebagai file PNG dengan nama peserta, skor akhir, predikat Arab (`مُمْتَازٌ`, `جَيِّدٌ جِدًّا`, `جَيِّدٌ`, `مَقْبُولٌ`), tanggal, serta identitas pengembang (**Asif Saeful Umam, NIM: 1242030119**).

### 3.2 Verifikasi Akurasi Bahasa Arab (Nahwu, Sharaf, & Imla')
Seluruh materi Arab telah diaudit dari sisi kaidah dan *tasykil*:
- **Keseimbangan Gender:** 8 *mudzakkar* (`فَصْلٌ، مَسْجِدٌ، مَقْصَفٌ، كِتَابٌ، قَلَمٌ، دَفْتَرٌ، مُدَرِّسٌ، طَالِبٌ`) dan 8 *mu'annats* (`مَدْرَسَةٌ، مَكْتَبَةٌ، سَاحَةٌ، حَقِيبَةٌ، سَبُّورَةٌ، مِسْطَرَةٌ، مُدَرِّسَةٌ، طَالِبَةٌ`).
- **Isim Ghairu Munsharif (Tanpa Tanwin):** Jamak taksir *shighah muntahal-jumu'* ditulis tepat tanpa tanwin (`مَدَارِسُ، مَسَاجِدُ، مَقَاصِفُ، دَفَاتِرُ، حَقَائِبُ، مَسَاطِرُ`), begitu pula nama `عُمَرُ`.
- **Imla' Hamzah & Fi'il:** `تَقْرَئِينَ` (hamzah di atas *nabrah*), `لِأَقْرَأَ الكِتَابَ` (nashab karena *lam ta'lil*), `أَنْ أَقْرَأَ كِتَابًا` (nashab karena `أَنْ`), `وَعَلَيْكُمُ السَّلَامُ` (*dhammah* penghindar pertemuan dua sukun), `هَلْ مَعَكِ` (kasrah untuk *mukhatabah*), serta `هُمَا` (dhamir *mutsanna* untuk *daftar wa qalam*).
- **Cakupan Kamus Kontekstual Otomatis:** Pengujian skrip otomatis (`node`) mengonfirmasi **0 kata hilang** (*missing glossary keys: `[]`*) — seluruh kata pada teks *qira'ah* memiliki arti kontekstual.

---

## BAB IV — PENGUJIAN, PERBAIKAN, DAN PERTANGGUNGJAWABAN (*Implementation & Evaluation*)

### 4.1 Hasil Uji Otomatis & Pengujian *Black-Box* Browser
Pengujian dilakukan pada tanggal **25 Desember 2026** menggunakan kombinasi skrip validasi otomatis (`node`) serta pengujian interaktif nyata pada browser Chromium di dua ukuran layar: **Desktop (1280×712)** dan **Mobile (390×844)**.

| Komponen Uji | Skenario | Status v1.0 | Status v1.1 | Catatan |
| :--- | :--- | :---: | :---: | :--- |
| Sintaks JS & Cakupan Kamus | Validasi parser JS & pemetaan kata *qira'ah* | Lulus | Lulus | 0 *missing glossary key*; 16 mufradat; 15 soal evaluasi. |
| Stasiun 1 (*Mufradat*) | Filter kategori, balik kartu, tandai hafal, update XP | Lulus (minor UX) | **Lulus** | Ditambahkan tombol `Tandai/Hafal` tersinkronisasi di sisi belakang kartu. |
| Stasiun 2 (*Game & Istima'*) | Cocokkan 6 pasang + sembunyikan teks Arab audio | Lulus (bug timer) | **Lulus** | Timer diperbaiki agar mulai saat klik kartu pertama, bukan sejak halaman dimuat. |
| Stasiun 3 (*Tarakib & Kitabah*) | 3 tabel kaidah + susun kata RTL + *feedback* | Lulus (spacing) | **Lulus** | Ditambah `padding` & `white-space: nowrap` pada tabel pasangan dhamir. |
| Stasiun 4 (*Qira'ah & Kalam*) | Klik kata kamus, *toggle* harakat, kuis, 7 dialog | Lulus (bidi bug) | **Lulus** | Isolasi `<bdi dir="rtl">` memperbaiki kurung terbalik pada `(jamak: طُلَّابٌ)`. |
| Stasiun 5 (*Evaluasi Akhir*) | Nama peserta, 15 soal lintas kompetensi, soal audio | Lulus | **Lulus** | Tidak ada *overflow* maupun *JS runtime error*. |
| Console & Asset | Cek log console browser | Minor 404/403 | **Lulus** | Inline SVG *favicon* ditambahkan untuk menghilangkan error `/favicon.ico`. |
| Responsif Mobile (390px) | Cek *overflow* horizontal & navigasi tab | Lulus (scrollbar) | **Lulus** | Lebar pas (375px), 0 *horizontal overflow*, scrollbar tab disembunyikan rapi. |
| Reset Progres | Reset penuh seluruh stasiun | Minor bug | **Lulus** | Dibenahi agar `bDone`, `istimaDeck`, `qiraahDone`, & tampilan evaluasi ikut tereset. |

### 4.2 Dokumentasi Perbaikan Iteratif (v1.0 → v1.1)
1. **Perbaikan UX Flashcard:** Menambahkan tombol `Tandai / Hafal` di sisi belakang kartu agar peserta didik yang telah membalik kartu dapat langsung menandainya tanpa membalik ulang.
2. **Perbaikan Logika Timer:** Memindahkan pemicu `setInterval` ke `startMatchTimer()` saat klik kartu pertama pada game *Cocokkan Pasangan*.
3. **Perbaikan Rendering Bidi (RTL/LTR):** Membungkus fragmen teks Arab di dalam definisi bahasa Indonesia dengan `<bdi dir="rtl">` agar tanda kurung Latin tetap sejajar.
4. **Perbaikan Tipografi Tabel Kaidah:** Menambah ruang vertikal (`padding: 9px 10px`, `line-height: 1.9`) dan `white-space: nowrap` pada sel Arab tabel `ضمائر ومضارع`.
5. **Pembersihan Teknis & Reset:** Menambahkan inline SVG favicon, menyembunyikan scrollbar native pada tab mobile, serta memastikan tombol `Reset Progres` mengembalikan seluruh penghitung dan tampilan ke kondisi awal.

### 4.3 Instrumen Validasi (Siap Pakai untuk Uji Lapangan Dosen/Ahli)
Untuk validasi lanjutan di kelas, berikut rubrik ringkas (skala Likert 1–4):
- **Ahli Materi Arab:** (1) Kesesuaian kosakata dengan capaian pembelajaran, (2) Ketepatan harakat/*tasykil*, (3) Ketepatan kaidah *nahwu/sharaf*, (4) Kejelasan penjelasan *feedback*.
- **Ahli Media Pembelajaran:** (1) Kemudahan navigasi, (2) Keterbacaan font Arab di HP & laptop, (3) Daya tarik visual & konsistensi tema, (4) Kecepatan & kestabilan fungsi offline.
- **Angket Respons Peserta Didik:** (1) Media terasa menyenangkan, (2) Audio membantu pelafalan, (3) Game mempermudah menghafal, (4) Tertarik mempelajari unit berikutnya.

### 4.4 Keterbatasan & Rencana Pengembangan Lanjutan
- **Keterbatasan:** Kualitas suara *Web Speech API* (`ar-SA`) dan fitur *Speech Recognition* bergantung pada mesin suara bawaan perangkat/browser (di beberapa perangkat offline suara Arab bisa tidak terpasang).
- **Solusi yang sudah disediakan:** Mode kecepatan lambat (`0.7x`), transliterasi Latin sebagai pendamping, serta alternatif checklist latihan *kalam* mandiri apabila mikrofon tidak tersedia.
- **Pengembangan berikutnya (v2.0):** Menambahkan file audio rekaman penutur asli (MP3 *embedded/CDN*) dan menambah unit tematik lanjutan (فِي البَيْتِ، الهِوَايَاتُ، السُّوقُ).

---

## LAMPIRAN — PANDUAN PENGGUNAAN & POIN PRESENTASI

### A. Cara Membuka Media (Seperti pada Video Referensi)
- **Di HP Android:** Simpan file `index.html` → buka pengelola file (**ZArchiver** / File Manager) → ketuk `index.html` → pilih **Google Chrome**. Seluruh fitur interaktif berjalan seketika tanpa instalasi aplikasi tambahan!
- **Di Laptop / PC:** Cukup klik ganda (*double-click*) file `index.html` agar terbuka di Google Chrome / Edge / Firefox.
- **Untuk Pengumpulan Tugas:** Lampirkan `index.html` (produk utama), `laporan.html` (versi cetak PDF rapi), dan `LAPORAN_PERANCANGAN_DAN_PENGEMBANGAN.md`.

### B. Kunci Jawaban Evaluasi Akhir (15 Soal)
1. **Mufradat:** B (Kantin) · 2. C (`حَقَائِبُ`) · 3. C (`سَبُّورَةٌ`) · 4. A (`المُدَرِّسُ`)
5. **Istima':** B (Penggaris) · 6. C (`مَسْجِدٌ`) · 7. B (Ini siswi yang cerdas)
8. **Tarakib:** B (`هٰذِهِ`) · 9. C (`نَظِيفَةٌ`) · 10. D (`تَقْرَئِينَ`) · 11. C (`ذٰلِكَ`)
12. **Qira'ah:** C (Pak Guru / `المُدَرِّسُ`) · 13. D (`المَسْجِدِ`)
14. **Kitabah:** B (`هٰذَا كِتَابٌ مُفِيدٌ`) · 15. A (`أَكْتُبُ الدَّرْسَ فِي الدَّفْتَرِ`)

### C. Poin Pertanggungjawaban Saat Presentasi / Tanya Jawab Dosen
- *Mengapa memilih HTML5 single-file?* → Mengikuti semangat portabilitas seperti pada referensi video: ringan (132 KB), dapat dibuka di Chrome HP tanpa internet, namun jauh lebih lengkap secara pedagogis dibanding kuis tunggal.
- *Apa inovasi utamanya dibanding Canva/Wordwall?* → Terintegrasi 5 stasiun (4 maharah + mufradat + tarakib), teks Arab klik-untuk-arti dengan *toggle* harakat, *audio Istima'* tanpa membocorkan teks sebelum menjawab, *feedback* kaidah otomatis, serta sertifikat PNG lokal tanpa bergantung pada akun/langganan berbayar.
- *Bagaimana memastikan keakuratan Bahasa Arab?* → Seluruh 16 kata, jamak *diptote*, kesesuaian gender 8/8, *tasykil* teks bacaan, dan *imla'* hamzah (`تَقْرَئِينَ`, `لِأَقْرَأَ`) telah diaudit satu per satu dan diuji cakupan kamusnya secara otomatis (`0 missing keys`).
