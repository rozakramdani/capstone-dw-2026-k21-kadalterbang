# Log Gabungan Sprint 2

**Kelompok:** 21 - Kadal Terbang

## Sprint Goal

Melengkapi Tahap 4–6 pada pipeline data:

1. Membentuk panel Gold provinsi × periode × indikator dari data Silver (Tahap 4).
2. Menyimpan Silver dan Gold dalam SQL beserta alasan pemilihan penyimpanan tersebut (Tahap 5).
3. Membentuk tabel rekonsiliasi seri utama BPS versus pembanding nasional WDI serta menjelaskan selisih dan batas interpretasinya (Tahap 6).

Goal Sprint 2 dicatat pada Papan Tim dan dirinci pada README sprint ini. `sprint/README.md` berfungsi sebagai indeks ringkasan tujuan Sprint 0-3.

## Bukti Demo Sprint 2

- **Tautan rekaman:** [Demo Sprint 2](https://drive.google.com/file/d/1nnO4kD9O3rcLBQzp1-NFL2MCJhdBwK6P/view)
- **Bukti unggah:** aktivitas Papan Tim mencatat lampiran tautan pada 29 Nov 2026 pukul 22.58 WIB, sebelum tenggat demo 29 Nov.
- **Berkas:** `demo sprint 2 .mp4`
- **Isi yang ditunjukkan:** pembentukan panel/profil Gold, penyimpanan Silver dan Gold pada SQLite beserta alasannya, rekonsiliasi BPS–WDI beserta kategori dan batas interpretasi, serta hasil `python pipeline.py`.

Rekaman dapat diperiksa melalui tautan Google Drive di atas dan dipasangkan sebagai bukti materi Demo pada peninjauan Papan Tim.

## Pengecekan Definition of Done

| Butir DoD Sprint 2 | Bukti dari jejak Papan Tim dan repo |
|---|---|
| Sprint Goal Sprint 2 terisi | Aktivitas mencatat Goal pada 29 Nov 2026; tujuan lengkap tercantum pada bagian Sprint Goal README ini dan diringkas pada `sprint/README.md` |
| Log Sprint semua anggota terisi | Enam berkas `sprint/sprint-2/<NIM>.md` memuat tiga kolom: Apa yang sudah diselesaikan, Apa yang akan dilakukan selanjutnya, dan Kendala |
| Demo Sprint 2 diunggah paling lambat 29 Nov | Rekaman Google Drive terlampir pada Papan Tim pada 29 Nov 2026 pukul 22.58 WIB |

## Hasil Gabungan

### Pull request dan tinjauan integrasi

PR berikut sudah ter-merge ke `main` dan menjadi jalur integrasi pekerjaan utama tiap
anggota. Tinjauan pasca-merge di bawah dilakukan dengan memeriksa keluaran pipeline dan
artefak pada basis `main`; endpoint GitHub tidak menunjukkan submission review formal
untuk PR-PR ini, jadi catatan ini bukan klaim approval formal di GitHub.

| Anggota | Pekerjaan Sprint 2 | PR ter-merge | Hasil tinjauan pasca-merge |
|---|---|---:|---|
| Danil Nur Fadillah (124450103) | Aturan pemilihan Gold | [#35](https://github.com/rozakramdani/capstone-dw-2026-k21-kadalterbang/pull/35) | Pemilihan Gold terintegrasi; pipeline menghasilkan panel 1.558 baris dan seluruh validasi lolos. |
| Muhammad Daffa Arrafi (124450120) | Panel Gold provinsi | [#36](https://github.com/rozakramdani/capstone-dw-2026-k21-kadalterbang/pull/36) | Panel berisi 1.315 nilai tersedia dan 243 sel kosong; pemeriksaan kunci panel lolos. |
| Rozak Ramdani (124450100) | Tabel nasional Gold | [#37](https://github.com/rozakramdani/capstone-dw-2026-k21-kadalterbang/pull/37) | Tabel nasional berisi 55 baris; seluruh 55 nilai terbit dan validasi lineage pipeline lolos. |
| Andra Ilham Bintang (124450060) | Integrasi tabel ke SQLite | [#45](https://github.com/rozakramdani/capstone-dw-2026-k21-kadalterbang/pull/45) | Tinjauan menemukan tabel rekonsiliasi SQL masih membaca CSV Sprint 1 (55 baris), bukan Gold Parquet (30 baris). Perbaikannya ada di worktree saat ini dan masih perlu PR untuk masuk `main`. |
| Ahmad Bimo Akbar Arkana Putra (124450113) | Tabel rekonsiliasi nasional | [#39](https://github.com/rozakramdani/capstone-dw-2026-k21-kadalterbang/pull/39) | Gold rekonsiliasi berisi 30 baris, termasuk 5 periode berpasangan; kategori pada pasangan lolos validasi. |
| Layina Ropiqo (124450016) | Validasi Gold dan rekonsiliasi | [#40](https://github.com/rozakramdani/capstone-dw-2026-k21-kadalterbang/pull/40) | Seluruh 10 aturan validasi lolos pada pipeline. |

### Capaian lintas anggota

- **Layina Ropiqo (124450016)** melanjutkan aturan validasi Silver dan Gold, menambahkan pemeriksaan kunci panel, konsistensi satuan, pasangan data Silver–Gold, dan kategori rekonsiliasi, lalu mengintegrasikannya ke pipeline serta memperbarui laporan dan metrik. Seluruh 10 aturan validasi dilaporkan berhasil.
- **Andra Ilham Bintang (124450060)** menyusun penyimpanan SQLite untuk Silver dan Gold, membuat DDL dan pemuat SQL, memverifikasi jumlah baris serta primary key, dan mendokumentasikan perbandingan SQL dengan JSON serta alasan pilihan penyimpanan. Ia juga menyusun dokumentasi rekonsiliasi untuk empat periode `var1410`–`SP.REG.BRTH.ZS` dan satu periode `var1311`–`VC.IHR.PSRC.P5`.
- **Rozak Ramdani (124450100)** membangun tabel nasional Gold untuk enam seri BPS dan dua pembanding WDI, mempertahankan asal nilai dan lineage, serta menangani periode tanpa baris Indonesia nasional sebagai nilai kosong dan bukan agregasi provinsi. Tabel nasional menghasilkan 55 baris.
- **Muhammad Daffa Arrafi (124450120)** membentuk panel dan matriks ketersediaan Gold provinsi × periode × indikator, menerapkan snapshot terbaru, rincian, periode tahunan, flag anomali dan patahan, lalu memisahkan agregat Indonesia. Panel menghasilkan 1.558 sel dengan 243 sel kosong.
- **Ahmad Bimo Akbar Arkana Putra (124450113)** membangun tabel rekonsiliasi nasional dari tabel nasional Gold, mengintegrasikannya ke pipeline, dan menyusun dokumentasi kategori serta batas interpretasi. Rekonsiliasi menghasilkan 30 baris, terdiri atas 5 periode berpasangan dan 25 periode tanpa pasangan.
- **Danil Nur Fadillah (124450103)** melanjutkan bukti profil dan pembersihan yang mendukung Gold melalui deteksi outlier, visualisasi, serta dokumentasi hasil screening dan evaluasi data.

### Keluaran Tahap 4

Pipeline membentuk grid panel provinsi × periode × indikator untuk enam seri BPS. Tabel menyimpan nilai terpilih dari snapshot terbaru, satu rincian yang ditetapkan, periode tahunan, lineage sumber, serta flag anomali dan patahan seri. Agregat Indonesia disimpan terpisah dari provinsi. Matriks ketersediaan mendokumentasikan sel tersedia dan kosong pada setiap seri.

### Keluaran Tahap 5

Pipeline menyimpan data Silver dan Gold ke SQLite melalui DDL bertipe eksplisit dan primary key sesuai grain. Penyimpanan SQL dipilih untuk struktur tipe, kunci relasional, dan kueri lintas tabel pada skala proyek lokal. JSON mentah tetap dipertahankan sebagai arsip Bronze, sedangkan database SQLite merupakan artefak turunan yang dapat dibangun ulang dan tidak disimpan sebagai berkas Git.

Setelah sinkronisasi pemuat SQL dengan Parquet Gold, tabel `rekonsiliasi_nasional` berisi 30 baris yang sama dengan artefak Gold (5 berpasangan dan 25 tanpa pasangan), bukan 55 baris dari CSV rekonsiliasi Sprint 1. Perubahan pemuat ini belum ter-merge ke `main`.

### Keluaran Tahap 6

Pipeline membentuk rekonsiliasi dua pasangan nasional:

- `var1410` versus `SP.REG.BRTH.ZS` pada periode 2016, 2017, 2018, dan 2021 dikategorikan sebagai **metode berbeda**.
- `var1311` versus `VC.IHR.PSRC.P5` pada 2022 dikategorikan sebagai **definisi berbeda**.

Selisih BPS dikurangi pembanding tetap tersimpan sebagai angka ketika kedua nilai tersedia, tetapi tidak disamakan secara substantif apabila satuan atau definisinya berbeda. Laporan menyimpan batas interpretasi agar hasil rekonsiliasi tidak keliru sebagai ukuran yang sepenuhnya sebanding.
