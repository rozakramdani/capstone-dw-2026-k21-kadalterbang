# Data Dictionary — <Tim Kadal Terbang>

Dokumen ini menjelaskan struktur, tipe data, satuan, aturan nilai, sumber, dan keterangan setiap keluaran data pada proyek Capstone Data Wrangling Kasus 21: Keamanan dan Pencatatan Sipil.

Data diproses melalui tahapan Bronze, Silver, dan Gold. Data Silver menyimpan observasi hasil ekstraksi dan pembersihan, sedangkan Gold menyimpan data yang telah dipilih, ditransformasikan, disusun menjadi panel, dan direkonsiliasi.

Sumber data yang digunakan adalah Badan Pusat Statistik (BPS) dan World Development Indicators (WDI).

## 1. Data Silver

### `data/silver/silver.parquet`

Berisi 2.002 baris observasi dari 8 seri indikator, 39 kode wilayah, dan dua sumber data. Seluruh kolom tidak memiliki nilai kosong pada hasil profiling.

| Kolom | Tipe | Satuan/format | Boleh kosong | Rentang atau nilai sah | Asal (berkas/aturan) | Keterangan |
|---|---|---|---|---|---|---|
| `sumber` | string | Identitas sumber | Tidak | `bps`, `wdi` | Metadata berkas raw | Sumber data |
| `seri_kode` | string | Kode indikator | Tidak | 6 seri BPS dan 2 seri WDI | Metadata indikator | Identitas seri |
| `wilayah_kode` | Int64 | Kode wilayah BPS | Tidak | Kode 38 provinsi atau `9999` | Data sumber | `9999` menandai Indonesia |
| `nama_wilayah` | string | Nama wilayah | Tidak | Nama provinsi atau Indonesia | Data sumber | Nama wilayah observasi |
| `periode` | string | Periode | Tidak | Tahun atau periode sesuai sumber | Data sumber | Periode pengamatan |
| `jenis_periode` | string | Jenis periode | Tidak | `tahun` | Metadata periode | Menjelaskan jenis periode observasi |
| `rincian` | string | Kategori rincian | Tidak | Sesuai rincian sumber | Data sumber | Pembeda kategori observasi |
| `nilai` | float64 | Satuan per indikator | Tidak | Persentase 0–100 atau nilai per 100.000 penduduk | Data sumber | Nilai indikator |
| `satuan` | string | Satuan indikator | Tidak | `persen`, `per 100.000 penduduk` | Katalog indikator | Satuan pengukuran |
| `_berkas_raw` | string | Path/nama berkas | Tidak | Identitas berkas raw | Metadata ekstraksi | Menunjukkan asal observasi |
| `_sha256_raw` | string | SHA-256 | Tidak | Hash berkas sumber | Metadata ekstraksi | Digunakan untuk pemeriksaan integritas dan lineage |

**Aturan penting:**
- Data berasal dari sumber BPS dan WDI.
- Kode wilayah Indonesia menggunakan `9999`.
- Nilai indikator tetap mengikuti satuan masing-masing seri. Rentang 0–100 hanya berlaku untuk indikator persentase, bukan untuk seluruh satuan.
- `_berkas_raw` dan `_sha256_raw` digunakan untuk menelusuri asal data.

## 2. Data Gold — Panel Provinsi

### `data/gold/panel_provinsi.parquet`

Berisi 1.558 baris panel provinsi dari 6 seri indikator dan 38 provinsi. Sebanyak 1.315 sel memiliki nilai dan 243 sel tidak memiliki observasi.

| Kolom | Tipe | Satuan/format | Boleh kosong | Rentang atau nilai sah | Asal (berkas/aturan) | Keterangan |
|---|---|---|---|---|---|---|
| `seri_kode` | string | Kode indikator | Tidak | 6 seri utama BPS | Silver | Identitas indikator |
| `periode` | string | Tahun | Tidak | 2014–2025 | Silver dan transformasi periode | Periode tahunan |
| `wilayah_kode` | string | Kode provinsi | Tidak | 38 kode provinsi | Silver dan pemetaan provinsi | Identitas provinsi |
| `nama_wilayah` | string | Nama provinsi | Tidak | 38 nama provinsi | Pemetaan kode provinsi | Nama provinsi |
| `rincian` | string | Kategori rincian | Ya | `Tidak ada` atau kosong | Silver dan pembentukan grid | Rincian indikator |
| `nilai` | float64 | Persen | Ya | 0–100 atau kosong | Agregasi observasi Silver | Nilai indikator tahunan |
| `satuan` | string | Satuan indikator | Tidak | `persen` | Katalog indikator | Satuan seluruh indikator panel |
| `snapshot` | string | Tanggal `YYYY-MM-DD` | Ya | Snapshot terbaru per seri atau kosong | `_berkas_raw` Silver | Tanggal snapshot sumber |
| `periode_sumber` | string | Periode sumber | Ya | Periode sumber yang digabung atau kosong | Silver | Periode observasi pembentuk nilai Gold |
| `jumlah_periode_sumber` | float64 | Jumlah observasi | Ya | Jumlah observasi pembentuk sel atau kosong | Proses agregasi Gold | Jumlah periode sumber yang digabung |
| `_berkas_raw` | string | Path/nama berkas | Ya | Path sumber; beberapa path dipisahkan `;` | Silver | Asal berkas observasi |
| `_sha256_raw` | string | SHA-256 | Ya | Hash sumber; beberapa hash dipisahkan `;` | Silver | Hash berkas sumber |
| `kategori_anomali` | string | Kategori anomali | Tidak | `outlier_asli`, `galat_input`, `patahan_seri`, atau string kosong | Tabel calon anomali | Kategori penanda anomali |
| `flag_kandidat_anomali` | bool | Boolean | Tidak | `True` atau `False` | Tabel calon anomali | Penanda kandidat anomali |
| `flag_outlier` | bool | Boolean | Tidak | `True` atau `False` | Tabel calon anomali | Penanda outlier asli |
| `flag_galat_input` | bool | Boolean | Tidak | `True` atau `False` | Tabel calon anomali | Penanda dugaan kesalahan input |
| `flag_patahan_seri` | bool | Boolean | Tidak | `True` atau `False` | Tabel patahan seri dan calon anomali | Penanda indikasi patahan seri |
| `tersedia` | bool | Boolean | Tidak | `True` atau `False` | Pembentukan grid Gold | `True` jika nilai tersedia |

**Aturan pembentukan:**
- Snapshot terbaru dipilih untuk setiap seri.
- Rincian yang digunakan adalah `Tidak ada`.
- Periode dikonversi menjadi tahun.
- Beberapa observasi dalam satu provinsi, tahun, dan seri digabung menggunakan rata-rata.
- Grid dibentuk dari kombinasi 38 provinsi, tahun terbit, dan seri indikator.
- Sel tanpa observasi tetap dipertahankan dengan `nilai` kosong.
- `tersedia` harus sesuai dengan kondisi `nilai.notna()`.

## 3. Data Gold — Grid Provinsi

### `data/gold/grid_provinsi.parquet`

Berisi grid lengkap dengan struktur 18 kolom yang sama seperti `panel_provinsi.parquet`. File ini merupakan keluaran pembentukan grid sebelum disimpan sebagai panel provinsi.

| Kolom | Tipe | Satuan/format | Boleh kosong | Rentang atau nilai sah | Asal (berkas/aturan) | Keterangan |
|---|---|---|---|---|---|---|
| `seri_kode` | string | Kode indikator | Tidak | 6 seri utama BPS | Silver | Identitas indikator |
| `periode` | string | Tahun | Tidak | 2014–2025 | Silver dan pembentukan grid | Tahun terbit |
| `wilayah_kode` | string | Kode provinsi | Tidak | 38 kode provinsi | Pemetaan provinsi | Identitas provinsi |
| `nama_wilayah` | string | Nama provinsi | Tidak | 38 nama provinsi | Pemetaan provinsi | Nama provinsi |
| `rincian` | string | Kategori rincian | Ya | `Tidak ada` atau kosong | Silver | Rincian indikator |
| `nilai` | float64 | Persen | Ya | 0–100 atau kosong | Silver dan agregasi Gold | Nilai indikator |
| `satuan` | string | Satuan indikator | Tidak | `persen` | Katalog indikator | Satuan pengukuran |
| `snapshot` | string | Tanggal `YYYY-MM-DD` | Ya | Snapshot terbaru atau kosong | Silver | Tanggal snapshot |
| `periode_sumber` | string | Periode sumber | Ya | Periode sumber atau kosong | Silver | Periode yang membentuk nilai |
| `jumlah_periode_sumber` | float64 | Jumlah observasi | Ya | Jumlah observasi atau kosong | Agregasi Gold | Banyaknya observasi sumber |
| `_berkas_raw` | string | Path/nama berkas | Ya | Path sumber atau kosong | Silver | Asal berkas raw |
| `_sha256_raw` | string | SHA-256 | Ya | Hash sumber atau kosong | Silver | Hash berkas raw |
| `kategori_anomali` | string | Kategori anomali | Tidak | `outlier_asli`, `galat_input`, `patahan_seri`, atau string kosong | Tabel calon anomali | Kategori penanda |
| `flag_kandidat_anomali` | bool | Boolean | Tidak | `True` atau `False` | Tabel calon anomali | Penanda kandidat anomali |
| `flag_outlier` | bool | Boolean | Tidak | `True` atau `False` | Tabel calon anomali | Penanda outlier |
| `flag_galat_input` | bool | Boolean | Tidak | `True` atau `False` | Tabel calon anomali | Penanda kesalahan input |
| `flag_patahan_seri` | bool | Boolean | Tidak | `True` atau `False` | Tabel patahan seri | Penanda patahan seri |
| `tersedia` | bool | Boolean | Tidak | `True` atau `False` | Pembentukan grid | Ketersediaan nilai |

**Catatan:** Struktur dan jumlah baris grid sama dengan panel provinsi, yaitu 1.558 baris. Nilai kosong tidak diisi dengan nol atau hasil imputasi.

## 4. Data Gold — Indonesia Terpisah

### `data/gold/indonesia_terpisah.parquet`

Berisi 41 observasi nasional yang dipisahkan dari panel provinsi karena kode wilayah Indonesia (`9999`) tidak termasuk dalam 38 provinsi.

| Kolom | Tipe | Satuan/format | Boleh kosong | Rentang atau nilai sah | Asal (berkas/aturan) | Keterangan |
|---|---|---|---|---|---|---|
| `seri_kode` | string | Kode indikator | Tidak | 6 seri utama BPS | Silver dan pemilihan Gold | Identitas seri |
| `wilayah_kode` | string | Kode wilayah | Tidak | `9999` | Silver | Kode Indonesia |
| `nama_wilayah` | string | Nama wilayah | Tidak | `INDONESIA` | Silver | Nama wilayah nasional |
| `rincian` | string | Kategori rincian | Tidak | `Tidak ada` | Silver | Rincian terpilih |
| `nilai` | float64 | Persen | Tidak | 0–100 | Silver dan agregasi Gold | Nilai indikator nasional |
| `satuan` | string | Satuan indikator | Tidak | `persen` | Katalog indikator | Satuan pengukuran |
| `snapshot` | string | Tanggal `YYYY-MM-DD` | Tidak | Snapshot terbaru per seri | `_berkas_raw` Silver | Tanggal snapshot |
| `periode_sumber` | string | Periode sumber | Tidak | Periode tahunan | Silver | Periode pembentuk nilai |
| `jumlah_periode_sumber` | int64 | Jumlah observasi | Tidak | Bilangan bulat positif | Agregasi Gold | Banyaknya observasi sumber |
| `_berkas_raw` | string | Path/nama berkas | Tidak | Path sumber | Silver | Asal data |
| `_sha256_raw` | string | SHA-256 | Tidak | Hash sumber | Silver | Integritas berkas |
| `kategori_anomali` | string | Kategori anomali | Tidak | Kategori anomali atau string kosong | Tabel calon anomali | Penanda kategori |
| `flag_kandidat_anomali` | bool | Boolean | Tidak | `True` atau `False` | Tabel calon anomali | Penanda kandidat |
| `flag_outlier` | bool | Boolean | Tidak | `True` atau `False` | Tabel calon anomali | Penanda outlier |
| `flag_galat_input` | bool | Boolean | Tidak | `True` atau `False` | Tabel calon anomali | Penanda kesalahan input |
| `flag_patahan_seri` | bool | Boolean | Tidak | `True` atau `False` | Tabel patahan seri | Penanda patahan seri |
| `periode` | string | Tahun | Tidak | Tahun observasi | Transformasi periode | Tahun hasil konversi periode |

**Catatan:** Data nasional disimpan terpisah dan tidak dimasukkan sebagai provinsi dalam panel.

## 5. Data Gold — Matriks Ketersediaan Panel

### `data/gold/matriks_ketersediaan_panel.parquet`

Berisi 41 baris ringkasan ketersediaan data berdasarkan seri dan tahun.

| Kolom | Tipe | Satuan/format | Boleh kosong | Rentang atau nilai sah | Asal (berkas/aturan) | Keterangan |
|---|---|---|---|---|---|---|
| `seri_kode` | string | Kode indikator | Tidak | 6 seri utama BPS | Grid provinsi | Identitas seri |
| `periode` | string | Tahun | Tidak | 2014–2025 | Grid provinsi | Tahun pengamatan |
| `rincian` | string | Kategori rincian | Tidak | `Tidak ada` | Grid provinsi | Rincian indikator |
| `provinsi_terisi` | int64 | Jumlah provinsi | Tidak | 16–38 | Agregasi grid | Banyak provinsi yang memiliki nilai |
| `jumlah_provinsi` | int64 | Jumlah provinsi | Tidak | 38 | Pemetaan provinsi | Total provinsi dalam panel |
| `sel_kosong` | int64 | Jumlah sel | Tidak | 0–22 | Perhitungan Gold | Jumlah provinsi tanpa nilai |
| `persen_sel_terisi` | float64 | Persen | Tidak | 42,11–100 | Perhitungan Gold | Persentase ketersediaan data |

Rumus perhitungan:

`sel_kosong = jumlah_provinsi - provinsi_terisi`

`persen_sel_terisi = (provinsi_terisi / jumlah_provinsi) × 100`

## 6. Data Gold — Tabel Nasional

### `data/gold/tabel_nasional.parquet`

Berisi 55 baris data untuk enam seri utama BPS dan dua seri pembanding WDI. Snapshot terbaru dipilih untuk setiap seri.

| Kolom | Tipe | Satuan/format | Boleh kosong | Rentang atau nilai sah | Asal (berkas/aturan) | Keterangan |
|---|---|---|---|---|---|---|
| `periode` | string | Tahun | Tidak | `YYYY` | Silver, snapshot terbaru | Periode tahunan |
| `seri_kode` | string | Kode indikator | Tidak | 6 seri utama dan 2 pembanding | Silver | Identitas seri |
| `sumber` | string | Identitas sumber | Tidak | `bps`, `wdi` | Silver | Sumber data |
| `wilayah_kode` | int64 | Kode wilayah | Tidak | `9999` | Aturan tabel nasional | Kode Indonesia |
| `nama_wilayah` | string | Nama wilayah | Tidak | `Indonesia` | Aturan tabel nasional | Wilayah nasional |
| `rincian` | string | Kategori rincian | Tidak | `Tidak ada`, `total` | Silver | Rincian yang dipilih |
| `nilai` | float64 | Satuan per indikator | Secara aturan dapat kosong | Nilai sumber atau kosong jika tidak ada publikasi nasional | Baris Indonesia Silver | Nilai nasional; tidak diagregasi dari provinsi |
| `satuan` | string | Satuan indikator | Tidak | `persen`, `per 100.000 penduduk` | Silver | Satuan pengukuran |
| `asal_nilai` | string | Keterangan provenance | Tidak | Publikasi langsung atau tidak ada padanan nasional | Aturan tabel nasional | Menjelaskan asal nilai dan alasan jika tidak tersedia |
| `_berkas_raw` | string | Path/nama berkas | Tidak | Path sumber; beberapa path dipisahkan `;` | Silver | Asal berkas raw |
| `_sha256_raw` | string | SHA-256 | Tidak | Hash sumber; beberapa hash dipisahkan `;` | Silver | Hash berkas sumber |

**Aturan penting:**
- Seri utama BPS menggunakan rincian `Tidak ada`.
- Seri pembanding WDI menggunakan rincian `total`.
- Jika tersedia, nilai nasional diambil langsung dari baris Indonesia (`wilayah_kode=9999`).
- Jika seri utama tidak memiliki publikasi nasional untuk periode tertentu, baris tetap dibuat dengan nilai kosong dan penjelasan pada `asal_nilai`.
- Nilai tidak diagregasi dari provinsi karena penyebut atau bobot populasi dan kelompok sasaran yang sesuai tidak tersedia di Silver.

## 7. Data Gold — Rekonsiliasi Nasional

### `data/gold/rekonsiliasi_nasional.parquet`

Berisi 30 baris hasil rekonsiliasi dua pasangan seri nasional. Penggabungan dilakukan menggunakan outer join sehingga periode yang tidak memiliki pasangan tetap dipertahankan.

Pasangan seri:
- `var1410` dengan `SP.REG.BRTH.ZS` — kategori metode berbeda.
- `var1311` dengan `VC.IHR.PSRC.P5` — kategori definisi berbeda.

| Kolom | Tipe | Satuan/format | Boleh kosong | Rentang atau nilai sah | Asal (berkas/aturan) | Keterangan |
|---|---|---|---|---|---|---|
| `periode` | string | Tahun | Tidak | Periode yang tersedia pada salah satu seri | Tabel nasional | Periode perbandingan |
| `seri_utama` | string | Kode indikator | Tidak | `var1410`, `var1311` | Konfigurasi pasangan | Seri utama |
| `seri_pembanding` | string | Kode indikator | Tidak | `SP.REG.BRTH.ZS`, `VC.IHR.PSRC.P5` | Konfigurasi pasangan | Seri pembanding |
| `nilai_utama` | float64 | Satuan seri utama | Ya | Nilai nasional atau kosong | Tabel nasional | Nilai dari seri utama |
| `nilai_pembanding` | float64 | Satuan seri pembanding | Ya | Nilai nasional atau kosong | Tabel nasional | Nilai dari seri pembanding |
| `satuan_utama` | string | Satuan indikator | Ya | Satuan seri utama | Tabel nasional | Satuan nilai utama |
| `satuan_pembanding` | string | Satuan indikator | Ya | Satuan seri pembanding | Tabel nasional | Satuan nilai pembanding |
| `selisih` | float64 | Selisih numerik | Ya | Nilai utama dikurangi pembanding | Perhitungan rekonsiliasi | Hanya dihitung jika kedua nilai tersedia |
| `berpasangan` | bool | Boolean | Tidak | `True`, `False` | Perhitungan rekonsiliasi | Menandakan kedua nilai tersedia |
| `kategori_penjelasan` | string | Kategori penjelasan | Ya | `definisi berbeda`, `metode berbeda`, `vintage berbeda`, `cakupan berbeda`, `belum terjelaskan` | Konfigurasi rekonsiliasi | Kategori penjelasan perbedaan |
| `catatan` | string | Teks | Tidak | Penjelasan sesuai pasangan seri | Konfigurasi rekonsiliasi | Penjelasan definisi atau metode |
| `dugaan` | object | Teks | Ya | Kosong atau dugaan penyebab | Analisis rekonsiliasi | Dugaan yang perlu diuji |
| `bukti_dicari` | object | Teks | Ya | Kosong atau bukti yang diperlukan | Analisis rekonsiliasi | Bukti pendukung yang perlu dicari |
| `_berkas_raw_utama` | string | Path/nama berkas | Ya | Path sumber utama | Tabel nasional | Asal berkas seri utama |
| `_sha256_raw_utama` | string | SHA-256 | Ya | Hash sumber utama | Tabel nasional | Hash berkas seri utama |
| `_berkas_raw_pembanding` | string | Path/nama berkas | Ya | Path sumber pembanding | Tabel nasional | Asal berkas seri pembanding |
| `_sha256_raw_pembanding` | string | SHA-256 | Ya | Hash sumber pembanding | Tabel nasional | Hash berkas seri pembanding |

**Aturan perhitungan:**

`berpasangan = nilai_utama tersedia DAN nilai_pembanding tersedia`

`selisih = nilai_utama - nilai_pembanding`

Selisih hanya dihitung untuk periode berpasangan. Nilai dari dua seri tidak selalu dapat dibandingkan langsung karena perbedaan definisi dan satuan.

## 8. Struktur Basis Data SQLite

Basis data SQLite disimpan pada:

`data/gold/warehouse.sqlite3`

Basis data memuat empat tabel yang berasal dari Silver dan Gold.

### 8.1 `silver_observasi`

Sumber: `data/silver/silver.parquet`

| Kolom | Tipe SQLite | Aturan | Keterangan |
|---|---|---|---|
| `sumber` | TEXT | NOT NULL | Sumber data |
| `seri_kode` | TEXT | NOT NULL | Kode indikator |
| `wilayah_kode` | INTEGER | NOT NULL | Kode wilayah |
| `nama_wilayah` | TEXT | NOT NULL | Nama wilayah |
| `periode` | TEXT | NOT NULL | Periode |
| `jenis_periode` | TEXT | NOT NULL | Jenis periode |
| `rincian` | TEXT | NOT NULL | Rincian indikator |
| `nilai` | REAL | NOT NULL | Nilai indikator |
| `satuan` | TEXT | NOT NULL | Satuan |
| `_berkas_raw` | TEXT | NOT NULL | Asal berkas |
| `_sha256_raw` | TEXT | NOT NULL | Hash sumber |

Primary key: `sumber`, `seri_kode`, `wilayah_kode`, `periode`, `rincian`, `_berkas_raw`.

### 8.2 `panel_provinsi`

Sumber: `data/gold/panel_provinsi.parquet`

Memuat struktur panel provinsi, nilai indikator, metadata snapshot, lineage, kategori anomali, dan flag ketersediaan.

Primary key: `wilayah_kode`, `periode`, `seri_kode`.

Kolom flag (`flag_kandidat_anomali`, `flag_outlier`, `flag_galat_input`, `flag_patahan_seri`, dan `tersedia`) disimpan sebagai INTEGER dengan batasan nilai 0 atau 1. Kolom `nilai`, `rincian`, `snapshot`, `periode_sumber`, `jumlah_periode_sumber`, `_berkas_raw`, dan `_sha256_raw` dapat bernilai NULL untuk sel panel yang tidak memiliki observasi.

### 8.3 `tabel_nasional`

Sumber: `data/gold/tabel_nasional.parquet`

Memuat data indikator nasional, sumber, satuan, asal nilai, dan lineage.

Primary key: `periode`, `seri_kode`.

Kolom `nilai` dapat bernilai NULL jika tidak tersedia publikasi nasional untuk periode tersebut.

### 8.4 `rekonsiliasi_nasional`

Sumber: `data/gold/rekonsiliasi_nasional.parquet`

Memuat hasil rekonsiliasi dua seri nasional beserta nilai, satuan, selisih, kategori penjelasan, catatan, dan lineage masing-masing sumber.

Primary key: `periode`, `seri_utama`, `seri_pembanding`.

Kolom `berpasangan` disimpan sebagai INTEGER dengan batasan nilai 0 atau 1. Nilai dan metadata pembanding dapat bernilai NULL ketika salah satu seri tidak tersedia pada periode tersebut.

## 9. Aturan Validasi dan Integritas Data

Validasi dilakukan pada tahapan Silver dan Gold untuk memastikan data sesuai dengan struktur dan aturan yang ditetapkan.

Aturan utama meliputi:

1. Kelengkapan kolom sesuai skema.
2. Nilai indikator persentase berada pada rentang 0–100.
3. Keunikan kunci observasi Silver.
4. Konsistensi satuan setiap indikator.
5. Keunikan kunci Gold setelah pemilihan snapshot.
6. Pemisahan seri pendaftaran kelahiran `var1410` dan `var1831`.
7. Keunikan kunci panel Gold.
8. Konsistensi satuan indikator Gold.
9. Kelengkapan pasangan data Silver dan Gold sesuai aturan.
10. Kategori rekonsiliasi sesuai kategori yang diizinkan.

Berdasarkan laporan validasi, seluruh 10 aturan dinyatakan lolos.

Lineage data dipertahankan melalui `_berkas_raw` dan `_sha256_raw` agar setiap observasi dapat ditelusuri kembali ke berkas sumbernya.

**Catatan:** Jumlah baris, jumlah nilai kosong, tipe data, dan rentang nilai dalam dokumen ini mengacu pada hasil profiling data yang diperiksa selama penyusunan dokumentasi. Nilai tersebut dapat berubah apabila sumber data atau pipeline diperbarui.