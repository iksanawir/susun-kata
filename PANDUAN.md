# Susun Kata Abjad (PWA)

Isi folder ini:
- index.html (aplikasi)
- manifest.webmanifest (nama, ikon, warna)
- sw.js (service worker, membuat aplikasi jalan tanpa internet)
- icon-192.png, icon-512.png, icon-maskable-512.png

## Cara menayangkan (pilih salah satu)
PWA hanya bisa dipasang lewat alamat HTTPS, jadi berkas harus ditaruh di hosting.
1. Netlify Drop (paling mudah): buka app.netlify.com/drop, lalu seret folder hasil ekstrak zip ini.
2. GitHub Pages: unggah semua berkas ke repositori, aktifkan Pages di Settings.
3. Hosting lain yang mendukung HTTPS juga bisa.

## Cara memasang di ponsel
- Android (Chrome): buka alamatnya, ketuk "Pasang di layar ponsel" di halaman awal, atau menu titik tiga lalu "Instal aplikasi".
- iPhone (Safari): ketuk Bagikan lalu "Tambah ke Layar Utama".
Buka sekali dengan internet. Setelah itu aplikasi jalan tanpa internet.

## Saat Anda mengubah aplikasi
Naikkan angka versi di sw.js (susun-kata-v1 menjadi susun-kata-v2), supaya ponsel mengambil versi baru.

## Catatan
- Membuka index.html langsung dari berkas (tanpa hosting) tetap bisa dimainkan, tetapi tidak bisa dipasang dan tidak offline.
- Font Fredoka dihapus agar tidak butuh internet, jadi huruf memakai font bawaan perangkat.
- Suara memakai suara bawaan peramban. Ketersediaannya bergantung pada perangkat.
