# Ruang Psikotes PWA

Pembungkus PWA statis untuk web app Google Apps Script **Ruang Psikotes**. Membuka aplikasi layar penuh dan bisa dipasang di HP/komputer dengan ikon sendiri. Hosting: GitHub Pages.

## 1. Ubah doGet di Apps Script (wajib)
Buka `Kode.gs` dan ganti `doGet()` sesuai `PATCH-doGet.txt` (menambah `.setXFrameOptionsMode(...ALLOWALL)`). Lalu **Deploy > Kelola deployment > Edit > Versi baru > Deploy**. URL `/exec` tetap sama.

Pengaturan web app Anda (`ANYONE_ANONYMOUS`, jalan sebagai pemilik) sudah cocok, jadi peserta tidak perlu login Google.

## 2. Isi config.js
Ganti `url` dengan URL web app berakhiran `/exec`.

## 3. Deploy ke GitHub Pages
```bash
git init
git add .
git commit -m "Ruang Psikotes PWA"
git branch -M main
git remote add origin https://github.com/USERNAME/psikotes-pwa.git
git push -u origin main
```
Di GitHub: **Settings > Pages > Source: GitHub Actions**. Setelah workflow selesai, alamatnya `https://USERNAME.github.io/psikotes-pwa/`.

## 4. Pasang
- Android (Chrome): menu ⋮ > Instal aplikasi.
- iPhone (Safari): Bagikan > Tambah ke Layar Utama.
- Komputer (Chrome/Edge): ikon pasang di bilah alamat.

## Ganti ikon / nama
- Ikon: `make-icons.html`, lalu timpa isi `icons/`. (Ikon bawaan: huruf "R" biru sesuai brand.)
- Nama: `config.js` dan `manifest.webmanifest`.
- Setelah mengubah file, naikkan `CACHE` di `sw.js` agar pengguna mendapat versi baru.

## Catatan
- Aplikasi tetap butuh internet; service worker hanya menyimpan cangkang pembungkus.
- Timer dan penyimpanan jawaban berjalan di server Apps Script, jadi tidak terpengaruh pembungkus. Tetap uji satu sesi tes penuh di HP sebelum dipakai peserta.
- `ALLOWALL` berarti halaman tes bisa dibingkai situs lain. Data tetap dilindungi kode peserta/admin.
