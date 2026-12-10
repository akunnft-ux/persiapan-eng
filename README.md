# EngLab Grade 8 — Belajar & Kuis Bahasa Inggris

Aplikasi web statis untuk persiapan **ujian Bahasa Inggris Kelas VIII Semester Ganjil 2026/2027**. Seluruh konten berjalan di sisi klien (tanpa backend) dan progres belajar disimpan otomatis di `localStorage` peramban.

## Fitur

- **Dashboard** — ringkasan 3 unit utama, peta 15 topik, dan progres menuju target ≥ 90%.
- **Materi Interaktif** — 15 kartu topik bergambar dengan ringkasan dan tips cepat, dilengkapi filter unit serta pencarian.
- **Lab Praktik** — grammar booster (Simple Past, Present Continuous, Should/Shouldn't), kalkulator durasi kegiatan, dan konversi gram → kilogram.
- **Kuis Ujian** — 50 soal berpembahasan yang terbagi ke Unit 1 (soal 1–17), Unit 2 (18–34), dan Unit 3 (35–50); tersedia mode per unit, 15 soal acak, atau semua soal.
- **Mode gelap/terang** dan tata letak responsif (mobile-first).
- **Tanpa build step** — satu file `index.html`, siap di-hosting statis.

## Menjalankan Secara Lokal

Tidak butuh Node.js atau proses build. Jalankan server statis dari folder ini:

```bash
cd persiapan-eng
python3 -m http.server 8080
```

Buka <http://localhost:8080/>.

> Membuka `index.html` langsung lewat `file://` juga bisa, tetapi server lokal lebih mendekati kondisi hosting dan menghindari batasan peramban tertentu.

## Deploy ke GitHub Pages

1. Push folder ini ke branch `main`.
2. Buka **Settings → Pages**, pilih **Deploy from a branch**.
3. Pilih branch `main` dan folder `/ (root)`, lalu **Save**.
4. Situs tersedia di `https://<username>.github.io/persiapan-eng/`.

File `.nojekyll` sudah disertakan agar GitHub Pages tidak memproses situs dengan Jekyll.

### Push pertama (contoh)

```bash
cd persiapan-eng
git init -b main
git add .
git commit -m "Deploy EngLab Grade 8"
git remote add origin https://github.com/<username>/persiapan-eng.git
git push -u origin main
```

### Catatan: deploy otomatis via GitHub Actions

Alternatifnya, GitHub Pages dapat menerbitkan situs lewat Actions setiap push ke `main`. Namun Personal Access Token yang dipakai untuk push harus memiliki scope `workflow`, karena GitHub menolak push file di `.github/workflows/` tanpa scope tersebut. Untuk kesederhanaan, proyek ini memakai deploy dari branch.

## Struktur Proyek

```
persiapan-eng/
├── .nojekyll                      # matikan pemrosesan Jekyll
├── .gitignore
├── LICENSE
├── README.md
└── index.html                     # seluruh aplikasi (HTML + CSS + JS)
```

## Catatan Teknis

- Tailwind CSS dimuat dari CDN (`cdn.tailwindcss.com`) dan font dari Google Fonts, sehingga halaman memerlukan koneksi internet saat pertama kali dibuka.
- Semua data materi dan 50 soal tertanam di dalam `index.html`; tidak ada API atau database.
- Progres disimpan di `localStorage` dengan kunci `englab_grade8_2026_state_v1`. Menghapus data situs di peramban akan mengatur ulang progres.
- Semua aset inti bersifat relatif/inline, sehingga aman di-host pada sub-path seperti `/<nama-repo>/`.
