# Dashboard Analisis Perjumpaan Flora dan Fauna – Balai KSDA Yogyakarta

Dashboard interaktif data patroli Gunungan Flona (April 2023 – November 2026): pengisian data per resort, tren perjumpaan dan kegiatan, komposisi takson, jenis dilindungi, serta peta sebaran satwa terhadap fungsi kawasan hutan DIY. Filter unit kerja dan tahun berlaku untuk semua grafik dan peta.

## Isi folder

| File / folder | Isi |
|---|---|
| `index.html` | Halaman dashboard |
| `data/perjumpaan.csv` | Data perjumpaan yang sudah dirapikan (nama petugas diganti kode) |
| `data/kawasan_hutan.json` | Poligon fungsi kawasan hutan DIY |
| `data/batas_kabupaten.json` | Batas kabupaten/kota DIY (GADM 4.0) |
| `assets/d3.min.js` | Pustaka grafik D3 v7 (disertakan agar tidak bergantung CDN) |
| `unduhan/` | Laporan PDF dan peta A3 (PNG) |
| `.nojekyll` | Memberi tahu GitHub Pages agar menyajikan file apa adanya |

## Cara memasang di GitHub Pages

1. Masuk ke github.com, klik **New repository**. Beri nama, misalnya `dashboard-flona-bksda-diy`, pilih **Public**, lalu **Create repository**.
2. Di halaman repo, klik **uploading an existing file** (atau **Add file → Upload files**). Seret **semua isi** folder ini (termasuk folder `data`, `assets`, `unduhan` dan file `.nojekyll`) ke jendela upload, lalu klik **Commit changes**.
   - File `.nojekyll` tersembunyi di sebagian komputer. Kalau tidak ikut terunggah, dashboard tetap jalan; file ini hanya pengaman.
3. Buka **Settings → Pages**. Pada **Build and deployment**, pilih **Source: Deploy from a branch**, **Branch: main**, folder **/ (root)**, lalu **Save**.
4. Tunggu 1–3 menit. Alamat dashboard muncul di bagian atas halaman Pages, bentuknya:
   `https://NAMA-AKUN.github.io/dashboard-flona-bksda-diy/`
5. Bagikan alamat itu. Penerima cukup membukanya di browser (komputer atau HP), tanpa login.

## Memperbarui data

Ganti `data/perjumpaan.csv` dengan file baru yang kolomnya sama (Add file → Upload files, timpa file lama, Commit). Dashboard otomatis memakai data baru setelah 1–2 menit.

## Catatan

- Repo **Public** berarti data dapat dibuka siapa saja. Untuk perlindungan satwa, koordinat catatan jenis dilindungi pada `data/perjumpaan.csv` sudah dibulatkan ke 0,01° (sekitar 1 km). Jangan mengunggah data dengan koordinat asli jenis dilindungi ke repo publik.
- GitHub Pages pada repo **Private** hanya tersedia di paket GitHub berbayar (Pro/Team/Enterprise).
- Membuka `index.html` langsung dengan klik ganda di komputer tidak akan memuat data (browser memblokirnya). Untuk mencoba di komputer sendiri, jalankan `python -m http.server` di folder ini lalu buka `http://localhost:8000`.

Sumber data: aplikasi Gunungan Flona Balai KSDA Yogyakarta; Peta Perkembangan Pengukuhan Kawasan Hutan 2020 (SK.6605 & SK.6611/MENLHK-PKTL/KUH/PLA.2/10/2021, skala 1:250.000); GADM 4.0.
