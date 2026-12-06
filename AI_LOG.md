## Rozak Ramdani (124450100) - Sprint 0
- **Alat:** Hermes Agent.
- **Bagian:** Menggunakan AI sebagai petunjuk instruksi dan alur kerja awal agar anggota mengikuti langkah yang tepat dan mengurangi kesalahan saat menyiapkan kontrak tim, repository, unduhan data, dan log keputusan.
- **Verifikasi:** Keluaran AI tidak disalin begitu saja; digunakan sebagai panduan/checklist dan disesuaikan dengan template serta kebutuhan tim. Kontrak tim diisi dengan satu komponen per anggota; repository dibuat dari template starter dan semua anggota terhubung ke GitHub serta melakukan push; `python unduh_data.py --kasus N` lolos pemeriksaan SHA-256 di laptop setiap anggota; dan baris pertama `log-keputusan.csv` mencatat aturan pemetaan wilayah ke 38 provinsi.

## Danil (124450103) - Sprint 1
- **Alat:** Gemini/ChatGPT
- **Bagian:** Menyusun sintaks Pandas untuk deteksi outlier (IQR & Z-Score) dan visualisasi Seaborn (Boxplot/Lineplot).
- **Verifikasi:** Saya mengecek langsung file CSV yang dihasilkan dan membuka gambar grafik untuk memastikan tidak ada data yang salah plot.


## Bimo (124450113) - Sprint 1
- **Alat:** GitHub Copilot (agent)
- **Bagian:** DDL SQLite, pemuat Silver ke SQLite, draf alasan pilihan basis data (tahap 5).
- **Verifikasi:** Membaca seluruh kode, menjalankan pemuat dengan .venv, mencocokkan 2.002 baris dengan silver.parquet, dan membuktikan selisih dengan 1.988: 1.988 baris BPS + 14 baris WDI = 2.002.


## Rozak (124450100) - Sprint 1
- **Alat:** Hermes Agent
- **Bagian:** Membantu menyiapkan pembaca CSV/JSON BPS dan JSON/metadata WDI, menyatukan keluaran ekstraksi ke `pipeline.py`, serta mempertahankan `_berkas_raw` dan `_sha256_raw`. AI mendukung penanganan struktur bersarang, satuan data mentah, paginasi WDI, dan persiapan hasil ekstraksi.
- **Verifikasi:** Saya menjalankan proses ekstraksi dan pipeline, memeriksa 26 berkas terhadap manifest, serta mencocokkan hasil 4.261 baris mentah dan 2 format data dengan catatan Sprint 1 dan artefak `results/124450100/metrics.json`.

## Layina Ropiqo (124450016) - Sprint 1
- **Alat:** ChatGPT
- **Bagian:** Digunakan sebagai alat bantu untuk memahami konsep validasi data Silver, menyusun ide aturan validasi, serta memperoleh arahan terkait penggunaan Pandera, integrasi validasi ke pipeline.py, dan dokumentasi hasil validasi.
- **Verifikasi:** Saya menyusun dan menerapkan aturan validasi, melakukan perubahan pada kode program, menjalankan pipeline, serta memeriksa laporan validasi dan metrik. Hasil pengujian menunjukkan enam aturan validasi berhasil diterapkan (6/6).

## Muhammad Daffa Arrafi (124450120) - Sprint 1
- **Alat:** GitHub Agent.
- **Bagian:** Membantu meninjau metadata enam seri BPS dan dua indikator WDI, menyusun katalog seri, menstandarkan struktur Silver untuk WDI, dan menambahkan pemeriksaan skema serta kunci.
- **Verifikasi:** Rekomendasi disesuaikan agar rincian sumber tetap tersimpan sebagai teks dan tidak di-encode atau dipilih pada tahap Silver; satuan WDI ditetapkan dengan merujuk judul/definisi indikator. Pipeline dan pemeriksaan skema lolos dengan 2.002 baris, 8 seri, dan 39 wilayah.

## Andra Ilham Bintang (124450060) - Sprint 1
- **Alat:** GitHub Agent.
- **Bagian:** Membantu menyusun tabel nasional periode × seri dari baris Indonesia di Silver, mendokumentasikan pasangan rekonsiliasi BPS–WDI dan metriknya, memperbarui penggabungan metrik di `src/common/hasil.py`, serta melengkapi bagian integrasi laporan tim.
- **Verifikasi:** Saran disesuaikan agar metrik baru digabung tanpa menghapus kunci lama dan periode tanpa pasangan tidak dipaksakan menjadi perbandingan setara. Pemeriksaan skema Silver lolos pada 2.002 baris, 8 seri, 39 wilayah, dan 11 berkas sumber; perilaku penggabungan metrik juga diuji.

## Bimo (124450113) - Sprint 2
- **Alat:** GitHub Copilot (agent)
- **Bagian:** src/gold/rekonsiliasi.py, pemanggilan di pipeline.py, draf laporan tahap 6.
- **Verifikasi:** Membaca kode, mengecek metadata WDI (sourceNote) dan BPS var1410 (anak <5 tahun, Susenas, akta), menjalankan pipeline, dan mengubah median agar hanya var1410.


## Rozak (124450100) - Sprint 2
- **Alat:** Hermes Agent
- **Bagian:** Membantu persiapan tabel nasional Tahap 6 dari enam seri BPS dan dua seri pembanding WDI. AI mendukung perancangan satu baris per periode × seri, kolom `asal_nilai`, aturan tidak melakukan agregasi provinsi tanpa bobot/penyebut, serta penyimpanan lineage `_berkas_raw`/`_sha256_raw` melalui `pipeline.py`.
- **Verifikasi:** Saya memeriksa implementasi dan menjalankan pipeline; tabel tersimpan di `data/gold/tabel_nasional.parquet` dan hasilnya cocok dengan catatan serta artefak Sprint 2.

## Layina Ropiqo (124450016) - Sprint 2
- **Alat:** ChatGPT
- **Bagian:** Digunakan sebagai alat bantu untuk memahami proses validasi data Gold, memperoleh masukan terkait penyempurnaan aturan validasi, serta mendapatkan arahan dalam pemeriksaan hasil pengolahan data Silver dan Gold.
- **Verifikasi:** Saya melakukan pengembangan dan penyesuaian kode, menjalankan pipeline, memeriksa hasil pengolahan data, serta memastikan aturan validasi berjalan sesuai kebutuhan. Hasil akhir proyek menunjukkan 10 aturan validasi berhasil (10/10).

## Muhammad Daffa Arrafi (124450120) - Sprint 2
- **Alat:** GitHub Agent.
- **Bagian:** Membantu membentuk panel provinsi × periode × indikator, grid dan matriks ketersediaan Gold, serta pemisahan agregat Indonesia.
- **Verifikasi:** Aturan disesuaikan untuk memakai snapshot terbaru, rincian `Tidak ada`, periode tahunan, dan penanda anomali/patahan; agregat Indonesia dipisahkan dari panel provinsi. Hasil 1.558 sel (1.315 tersedia dan 243 kosong) serta keunikan kunci panel diperiksa.

## Andra Ilham Bintang (124450060) - Sprint 2
- **Alat:** GitHub Agent.
- **Bagian:** Membantu membuat DDL dan pemuat SQLite untuk Silver/Gold, mengintegrasikan pemuatan ke `pipeline.py`, serta mendokumentasikan pilihan penyimpanan dan hasil rekonsiliasi.
- **Verifikasi:** Implementasi disesuaikan dengan skema dan grain keluaran Gold; pemuat memeriksa kunci, jumlah baris, dan ketersediaan panel. Hasil SQL dicocokkan dengan Parquet rekonsiliasi: 30 baris, 5 periode berpasangan, dan 25 tanpa pasangan; batas perbedaan definisi BPS–WDI tetap dicatat.

## Layina Ropiqo (124450016) - Sprint 3
- **Alat:** ChatGPT
- **Bagian:** Digunakan sebagai alat bantu untuk memperoleh masukan terkait pemeriksaan repository, konfigurasi .gitignore, penyusunan README.md, pelengkapan docs/data-dictionary.md, serta tahapan clean-clone test dan reproduksibilitas pipeline.
- **Verifikasi:** Saya melakukan pemeriksaan dan pembersihan repository, memperbarui dokumentasi, mengelola perubahan menggunakan Git, serta melakukan clean-clone test secara mandiri. Saya juga menginstal dependensi, mengunduh ulang 26 berkas data sesuai MANIFEST.csv, menjalankan pipeline, dan memeriksa hasilnya. Pengujian menghasilkan 2.002 baris Silver dengan 10/10 aturan validasi lolos. Durasi pengujian tercatat selama 1 menit 29 detik. Saya juga membuat Draft Portfolio ITERA dengan visibilitas privat.

## Rozak Ramdani (124450100) - Sprint 3
- **Alat:** Hermes Agent.
- **Bagian:** Menggunakan Hermes Agent sebagai panduan untuk melengkapi `reports/tim.md` beserta enam bagiannya, menyusun laporan individu sesuai templat untuk enam anggota, menyelaraskan perintah reproduksi dengan README, serta merapikan dokumentasi dan perubahan repository tim di GitHub.
- **Verifikasi:** Draft AI disunting dan diverifikasi, bukan disalin langsung. Angka dan keputusan laporan dicocokkan dengan `data/silver/`, `data/gold/`, dan `log-keputusan.csv`; hasil validasi 10/10 dan perintah reproduksi diperiksa, keterbatasan yang belum dikerjakan dicatat, serta perubahan README setelah merge diperiksa agar tidak ada penanda konflik.