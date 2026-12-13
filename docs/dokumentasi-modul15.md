# Dokumentasi Modul 15: UAT, Keamanan, dan Deployment

## Status deployment
Aplikasi dijalankan secara lokal dengan `php artisan serve` dan **belum dideploy** ke staging atau hosting.
(Ubah bagian ini bila aplikasi benar-benar dideploy, lengkap dengan URL-nya.)
Server development (`php artisan serve`) hanya dipakai untuk demonstrasi, bukan sebagai layanan produksi.

## Cara menjalankan aplikasi secara lokal
1. Pastikan PHP, Composer, dan MySQL/MariaDB tersedia.
2. Salin berkas contoh konfigurasi, lalu isi koneksi basis data milik sendiri:
   `copy .env.example .env`
3. Pasang dependensi dan buat kunci aplikasi:
   `composer install` lalu `php artisan key:generate`
4. Buat basis data kosong, lalu jalankan:
   `php artisan migrate` dan `php artisan db:seed`
5. Jalankan server lokal: `php artisan serve`, lalu buka `http://127.0.0.1:8000/login`.

## Akun uji
Dua akun uji (admin dan pembaca) dibuat lewat `php artisan tinker`. Kata sandi tidak dicantumkan di repository
dan disampaikan kepada dosen secara terpisah.

## Checklist deployment aman
| Tahap | Tindakan dan pemeriksaan |
|---|---|
| Sebelum unggah | Commit kode, backup basis data, catat versi PHP/Composer dan dependensi |
| Konfigurasi | `APP_ENV=production`, `APP_DEBUG=false`, `APP_URL` sesuai lokasi; `.env` disimpan privat (lihat `docs/env.production.example`) |
| Server | Document root diarahkan ke `public`; `storage` dan `bootstrap/cache` dapat ditulis web server |
| Rilis | `composer install --no-dev --optimize-autoloader`; migrasi hanya setelah backup dan izin; `php artisan optimize` |
| Verifikasi | Buka `/login` dan `/buku`; uji admin/pembaca, filter, dan logout; catat URL atau bukti lokal |

Catatan: jangan menjalankan migrasi pada basis data bersama tanpa backup dan persetujuan pengelola, dan jangan membuat
`APP_KEY` baru pada aplikasi produksi yang sudah dipakai.

## Menjalankan tes
`php artisan test --filter=AksesBukuTest` dan `php artisan test`.
Tes memakai `RefreshDatabase`, jadi pastikan `phpunit.xml` mengarah ke basis data terpisah (mis. SQLite in-memory),
bukan basis data pengembangan. Pengujian CSRF dilakukan manual karena middleware CSRF dinonaktifkan pada HTTP test Laravel.
