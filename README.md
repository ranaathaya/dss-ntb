# DSS NTB — Public Website

Situs informasi publik DSS NTB untuk data wilayah, analisis spasial, dan wawasan pembangunan berkelanjutan di Nusa Tenggara Barat.

## Struktur

- `index.html` — halaman utama.
- `assets/css/style.css` — desain responsif.
- `assets/js/main.js` — navigasi mobile dan tahun footer.
- `_headers` — header keamanan dasar untuk Cloudflare Pages.

## Prinsip pemisahan public dan internal

Repositori ini adalah frontend **publik** dan tidak memuat backend privat, kredensial, koneksi database, file data rumah tangga, identitas penduduk, model terlatih, atau hasil prediksi tingkat rumah tangga.

Sebelum menambahkan angka, tabel, atau peta:
1. Gunakan data agregat yang telah diverifikasi dan disetujui untuk publikasi.
2. Sertakan sumber, periode, definisi indikator, dan tanggal pembaruan.
3. Terapkan agregasi yang memadai agar rumah tangga/individu tidak dapat diidentifikasi.
4. Hindari endpoint internal dan jangan menaruh secret/API key di JavaScript sisi klien.

## Menjalankan lokal

Buka `index.html` di browser atau jalankan server statis:

```bash
python -m http.server 8080
```

Lalu buka `http://localhost:8080`.

## Deploy

Hubungkan repository ini ke Cloudflare Pages:
- Framework preset: None
- Build command: kosong (atau `exit 0`)
- Build output directory: `.` (root repository)

Pastikan domain public diarahkan ke proyek Pages yang terpisah dari server DSS internal.
