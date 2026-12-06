# Capstone Data Wrangling — Kasus 21: Keamanan dan Pencatatan Sipil

**Tim Kadal Terbang** — Program Studi Sains Data, Institut Teknologi Sumatera (ITERA)

Repositori ini berisi proyek Capstone Data Wrangling untuk mengolah indikator SDG 16 tentang Keamanan dan Pencatatan Sipil. Proyek menggunakan data dari Badan Pusat Statistik (BPS) dan World Development Indicators (WDI).

Pengolahan dilakukan melalui pipeline yang dapat dijalankan ulang, mulai dari ekstraksi data mentah, pembentukan Silver, transformasi Gold, penyimpanan SQL, hingga rekonsiliasi indikator nasional.

## Fokus Analisis

Proyek berfokus pada pengolahan dan pemeriksaan indikator keamanan serta pencatatan sipil di Indonesia, dengan perhatian pada:

- Profil dan karakteristik indikator SDG 16 dari BPS.
- Ketersediaan data indikator pada 38 provinsi.
- Perbandingan indikator nasional BPS dengan seri pembanding WDI.
- Pemeriksaan perbedaan definisi, metode, satuan, dan periode data.
- Penelusuran asal data melalui metadata lineage dan SHA-256.

## Sumber Data

| Sumber | Keterangan |
|---|---|
| Badan Pusat Statistik (BPS) | Enam seri indikator utama SDG 16 |
| World Development Indicators (WDI) | Dua seri indikator pembanding nasional |

Data mentah disimpan pada lapisan Bronze dan diunduh ulang menggunakan `unduh_data.py`. Berkas mentah tidak disimpan di repository Git.

## Pipeline Pengolahan Data

Pipeline proyek terdiri dari tahapan berikut:

1. **Bronze — Ekstraksi:** membaca data mentah dari berbagai format dan mencatat asal berkas.
2. **Silver — Pembersihan dan standardisasi:** menyatukan struktur data, periode, wilayah, satuan, serta mempertahankan lineage.
3. **Gold — Transformasi:** membentuk panel provinsi, memisahkan data Indonesia, membuat matriks ketersediaan, dan menyusun tabel nasional.
4. **SQL — Penyimpanan:** memuat data Silver dan Gold terpilih ke basis data SQLite.
5. **Rekonsiliasi — Integrasi:** membandingkan seri nasional BPS dan WDI serta mencatat perbedaan definisi atau metode.

## Hasil Utama

Berdasarkan hasil pipeline dan laporan validasi:

| Komponen | Hasil |
|---|---:|
| Berkas mentah sesuai manifest | 26 berkas |
| Baris hasil ekstraksi | 4.261 baris |
| Baris Silver | 2.002 baris |
| Seri indikator Silver | 8 seri |
| Kode wilayah Silver | 39 kode |
| Baris panel provinsi Gold | 1.558 baris |
| Sel panel dengan nilai tersedia | 1.315 sel |
| Sel panel tanpa observasi | 243 sel |
| Baris tabel nasional | 55 baris |
| Baris rekonsiliasi nasional | 30 baris |
| Aturan validasi yang lolos | 10 dari 10 |

### Temuan Rekonsiliasi

Rekonsiliasi nasional menghasilkan 5 periode berpasangan dan 25 periode tidak berpasangan.

- **Pendaftaran kelahiran:** `var1410` dari BPS dibandingkan dengan `SP.REG.BRTH.ZS` dari WDI. Perbedaan metode pengumpulan data perlu diperhatikan sehingga nilai tidak selalu dapat dibandingkan secara langsung.
- **Korban kejahatan kekerasan:** `var1311` dari BPS dibandingkan dengan `VC.IHR.PSRC.P5` dari WDI. Keduanya memiliki definisi dan satuan yang berbeda sehingga digunakan sebagai konteks, bukan sebagai ukuran yang setara.

Data panel yang tidak tersedia dipertahankan sebagai nilai kosong, bukan diisi dengan nol atau hasil imputasi. Data nasional juga tidak dihitung dari rata-rata provinsi karena bobot atau penyebut yang sesuai tidak tersedia.

## Struktur Repository

```text
capstone-data-wrangling/
├── data/
│   ├── raw/                  # Data mentah hasil unduhan (tidak di-commit)
│   ├── silver/               # Data Silver
│   └── gold/                 # Keluaran Gold dan hasil transformasi
├── docs/
│   └── data-dictionary.md    # Kamus data Silver dan Gold
├── reports/
│   ├── gambar/               # Visualisasi hasil analisis
│   ├── individu/             # Laporan individu
│   ├── tables/               # Tabel hasil analisis
│   ├── tim.md                # Laporan tim
│   └── validasi.md           # Laporan validasi
├── results/                  # Metrik hasil pekerjaan anggota
├── sprint/                   # Dokumentasi pekerjaan sprint
├── src/
│   ├── common/               # Fungsi umum dan pemeriksaan skema
│   ├── ekstraksi/             # Proses ekstraksi
│   ├── silver/                # Proses Silver
│   ├── gold/                  # Proses Gold dan SQL
│   ├── skala/                 # Pengolahan skala data
│   └── validasi/              # Validasi data
├── AI_LOG.md                 # Dokumentasi penggunaan AI
├── log-keputusan.csv         # Catatan keputusan wrangling
├── pipeline.py               # Pipeline utama
├── unduh_data.py             # Pengunduhan data mentah
└── requirements.txt          # Dependensi Python
```

## Anggota Tim

| Nama | NIM | Tanggung Jawab |
|---|---|---|
| Rozak Ramdani | 124450100 | Ekstraksi dan lineage |
| Danil Nur Fadillah | 124450103 | Profil dan pembersihan |
| Muhammad Daffa Arrafi | 124450120 | Transformasi dan panel |
| Ahmad Bimo Akbar Arkana Putra | 124450113 | Integrasi dan penyimpanan |
| Andra Ilham Bintang | 124450060 | Integrasi dan penyimpanan |
| Layina Ropiqo | 124450016 | Validasi dan dokumentasi |

## Cara Menjalankan Ulang

### Perintah reproduksi satu blok (Bash)

```bash
git clone https://github.com/rozakramdani/capstone-dw-2026-k21-kadalterbang.git && cd capstone-dw-2026-k21-kadalterbang
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python unduh_data.py --kasus 21
python pipeline.py
python -m src.common.skema data/silver/silver.parquet
```

### 1. Clone repository

```powershell
git clone https://github.com/rozakramdani/capstone-dw-2026-k21-kadalterbang.git
cd capstone-dw-2026-k21-kadalterbang
```

### 2. Membuat virtual environment

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### 3. Menginstal dependensi

```powershell
pip install -r requirements.txt
```

### 4. Mengunduh data mentah

```powershell
python unduh_data.py --kasus 21
```

### 5. Menjalankan pipeline

```powershell
python pipeline.py
```

### 6. Memeriksa skema Silver

```powershell
python -m src.common.skema data/silver/silver.parquet
```

Data mentah akan diunduh ulang ke `data/raw/`. Pipeline kemudian membentuk keluaran Silver, Gold, dan basis data SQLite.

## Dokumentasi Pendukung

- [Data Dictionary](docs/data-dictionary.md) — struktur dan karakteristik data Silver dan Gold.
- [Laporan Tim](reports/tim.md) — proses, keputusan, dan hasil proyek.
- [Laporan Validasi](reports/validasi.md) — aturan dan hasil pemeriksaan data.
- [AI Log](AI_LOG.md) — dokumentasi penggunaan AI selama pengerjaan.
- [Log Keputusan](log-keputusan.csv) — catatan keputusan wrangling dan alasannya.

## Lisensi

Kode proyek mengikuti lisensi yang tercantum pada file `LICENSE`. Ketentuan penggunaan dan atribusi data mengikuti lisensi masing-masing sumber data.