# Susun Kata Abjad v2

Berkas: index.html, manifest.webmanifest, sw.js, tiga ikon, daftar-kata.txt, PANDUAN.md

## Memperbarui dari v1 (GitHub)
Unggah semua berkas ini ke repositori (Add file, Upload files) dan timpa yang lama. Versi di sw.js sudah dinaikkan ke v2.

## Mengatur tujuan Saran dan Kritik
Buka index.html, cari dua baris di bagian atas skrip:
  var FB_EMAIL="...";   sudah berisi muhammadiksanaffandi@gmail.com
  var FB_WA="";      isi nomor WhatsApp, contoh 6281234567890
Jika keduanya kosong, pengguna hanya melihat tombol Salin teks. Naikkan versi di sw.js setiap kali mengubah berkas.

## Rekaman suara dan gambar sendiri (opsional)
Buat folder audio/kata, audio/huruf, dan images di samping index.html. Nama berkas ada di daftar-kata.txt.
Aplikasi memakai rekaman jika ada, dan suara bawaan perangkat jika tidak ada. Untuk audio/huruf, rekam bunyinya ("b", bukan "be").
Agar rekaman dan gambar juga tersedia saat offline pada pembukaan pertama, tambahkan nama berkasnya ke daftar FILES di sw.js.

## Menu Guru
Ketuk ikon roda gigi di permainan, atau tautan Menu Guru di halaman awal. Jawab soal penjumlahan. Isinya: mode latihan, huruf besar/kecil, urutan kata, lompat ke abjad, laporan kata sulit, hapus progres, dan Saran dan Kritik.
Progres tersimpan di perangkat masing-masing (tidak dikirim ke mana pun).
