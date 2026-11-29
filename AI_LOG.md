## Danil (124450103) - Sprint 1
- **Alat:** Gemini/ChatGPT
- **Bagian:** Menyusun sintaks Pandas untuk deteksi outlier (IQR & Z-Score) dan visualisasi Seaborn (Boxplot/Lineplot).
- **Verifikasi:** Saya mengecek langsung file CSV yang dihasilkan dan membuka gambar grafik untuk memastikan tidak ada data yang salah plot.


## Bimo (124450113) - Sprint 1
- **Alat:** GitHub Copilot (agent)
- **Bagian:** DDL SQLite, pemuat Silver ke SQLite, draf alasan pilihan basis data (tahap 5).
- **Verifikasi:** Membaca seluruh kode, menjalankan pemuat dengan .venv, mencocokkan 2.002 baris dengan silver.parquet, dan membuktikan selisih dengan 1.988: 1.988 baris BPS + 14 baris WDI = 2.002.


## Rozak (124450100) - Sprint 1
- **Alat:** GitHub Copilot menggunakan Copilot SDK di VS Code
- **Bagian:** Membantu menyiapkan pembaca CSV/JSON BPS dan JSON/metadata WDI, menyatukan keluaran ekstraksi ke `pipeline.py`, serta mempertahankan `_berkas_raw` dan `_sha256_raw`. AI mendukung penanganan struktur bersarang, satuan data mentah, paginasi WDI, dan persiapan hasil ekstraksi.
- **Verifikasi:** Saya menjalankan proses ekstraksi dan pipeline, memeriksa 26 berkas terhadap manifest, serta mencocokkan hasil 4.261 baris mentah dan 2 format data dengan catatan Sprint 1 dan artefak `results/124450100/metrics.json`.


## Bimo (124450113) - Sprint 2
- **Alat:** GitHub Copilot (agent)
- **Bagian:** src/gold/rekonsiliasi.py, pemanggilan di pipeline.py, draf laporan tahap 6.
- **Verifikasi:** Membaca kode, mengecek metadata WDI (sourceNote) dan BPS var1410 (anak <5 tahun, Susenas, akta), menjalankan pipeline, dan mengubah median agar hanya var1410.


## Rozak (124450100) - Sprint 2
- **Alat:** GitHub Copilot menggunakan Copilot SDK di VS Code
- **Bagian:** Membantu persiapan tabel nasional Tahap 6 dari enam seri BPS dan dua seri pembanding WDI. AI mendukung perancangan satu baris per periode × seri, kolom `asal_nilai`, aturan tidak melakukan agregasi provinsi tanpa bobot/penyebut, serta penyimpanan lineage `_berkas_raw`/`_sha256_raw` melalui `pipeline.py`.
- **Verifikasi:** Saya memeriksa implementasi dan menjalankan pipeline; tabel tersimpan di `data/gold/tabel_nasional.parquet` dan hasilnya cocok dengan catatan serta artefak Sprint 2.