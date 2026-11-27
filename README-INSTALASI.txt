PJOK DIGITAL SMPN 4 TALANG KELAPA — PWA

ISI PAKET
- index.html: Dashboard PJOK Digital yang sudah dipasangi dukungan PWA.
- manifest.webmanifest: identitas aplikasi, ikon, dan mode tampilan mandiri.
- sw.js: service worker untuk menyimpan file aplikasi (app shell) dan membuka kembali saat koneksi terputus.
- icons/: ikon aplikasi 192px dan 512px.

PENTING
PWA tidak bisa dipasang langsung dengan membuka index.html melalui file:///.
Seluruh folder ini harus diunggah ke hosting HTTPS (misalnya GitHub Pages, Netlify, atau hosting sekolah).
Google Apps Script tetap digunakan sebagai API online. Service worker sengaja tidak menyimpan respons API agar nilai LMS selalu diminta secara langsung dari server.

CARA PAKAI SETELAH DI-HOSTING HTTPS
1. Buka alamat HTTPS aplikasi di Chrome Android.
2. Tunggu halaman selesai dimuat.
3. Pilih menu Chrome (tiga titik) > Install app / Tambahkan ke layar utama.
4. Buka ikon PJOK Digital dari layar utama.

DI LAPTOP
Buka alamat HTTPS di Chrome atau Edge, lalu klik ikon Install di bilah alamat (jika tersedia) atau menu browser > Install page as app.

CATATAN DATA
Data yang disimpan aplikasi versi HTML ini masih menggunakan localStorage pada browser/perangkat. Data lokal tidak otomatis berpindah antar-HP/laptop. Fitur API Google Sheets yang sudah ada tetap memerlukan koneksi internet. Sebelum pindah perangkat atau menghapus data browser, lakukan backup dari menu Pengaturan Dashboard.

PEMBARUAN
Jika file aplikasi diperbarui, unggah kembali index.html dan naikkan nilai CACHE_NAME di sw.js agar perangkat mengambil versi baru.
