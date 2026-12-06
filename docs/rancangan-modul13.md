# Rancangan Praktik Aplikasi Terintegrasi (Modul 13)

Katalog buku laboratorium. Dokumen ini hanya berisi rancangan; belum ada kode fitur baru.
Rencana ini menjadi acuan implementasi Modul 14 dan evaluasi Modul 15.

## 1. Pengguna dan kebutuhan

| Pengguna | Masalah | Kebutuhan terukur |
|---|---|---|
| Admin (petugas laboratorium) | Daftar buku sulit ditelusuri. | Cari judul dan filter kategori, tetap bisa tambah/ubah/hapus. |
| Pembaca (mahasiswa) | Tidak cepat menemukan buku. | Cari dan filter tanpa akses fungsi tulis. |

Batasan: HTML dan kontrol browser biasa tanpa CSS; satu aplikasi dan satu repository individu
dari Modul 12; tidak ada fitur peminjaman atau tabel baru di luar kebutuhan ini.

## 2. Use case

| Kode | Use case | Aktor |
|---|---|---|
| UC1 | Login dan logout | Admin, pembaca |
| UC2 | Mencari buku berdasarkan judul | Admin, pembaca |
| UC3 | Memfilter buku berdasarkan kategori | Admin, pembaca |
| UC4 | Menambah buku | Admin |
| UC5 | Mengubah buku | Admin |
| UC6 | Menghapus buku | Admin |

## 3. Matriks fitur dan hak akses

| Fitur | Admin | Pembaca | Kriteria penerimaan |
|---|---|---|---|
| Login/logout | Ya | Ya | Akun ber-hash; keluar mengakhiri sesi. |
| Daftar dan cari | Ya | Ya | `cari=Laravel` menghasilkan BK002. |
| Filter kategori | Ya | Ya | Pemrograman menampilkan BK001 dan BK002. |
| Tambah/ubah/hapus | Ya | Tidak | Pembaca mendapat 403 walau mengetik URL langsung. |

## 4. Skema data (tiga tabel)

| Tabel | Atribut pokok | Relasi / aturan |
|---|---|---|
| users | id, name, email, password, role | Email unik; role admin/pembaca. |
| kategoris | id, nama | Nama unik; satu kategori punya banyak buku. |
| bukus | id, kode, judul, kategori_id | Kode unik; kategori_id FK ke kategoris.id. |

![Skema tiga tabel](images/erd-modul13.png)

## 5. Alur MVC

![Alur MVC](images/alur-modul13.png)

## 6. Wireframe (rancangan, bukan hasil kode)

![Wireframe pembaca](images/wireframe-pembaca.png)
![Wireframe admin](images/wireframe-admin.png)

## 7. Kriteria penerimaan

1. Diberikan akun pembaca dan BK001/BK002; ketika GET `/buku?cari=Laravel`; maka hanya BK002 tampil dan tidak ada kolom Aksi.
2. Diberikan akun admin; ketika GET `/buku?cari=Laravel`; maka BK002 tampil dengan kolom Aksi dan tautan Tambah Buku.
3. Diberikan akun apa pun dan kategori Pemrograman; ketika kategori dipilih; maka BK001 dan BK002 tampil.
4. Diberikan kata kunci kosong dan kategori Semua; ketika filter diterapkan; maka semua buku tampil.
5. Diberikan akun pembaca; ketika membuka `/buku/create` atau mengirim POST/PUT/DELETE; maka respons 403.
6. Diberikan kata kunci lebih dari 100 karakter atau kategori_id yang tidak ada; ketika filter dikirim; maka permintaan ditolak validasi dan daftar tidak rusak.
7. Diberikan akun admin; ketika tambah, ubah, dan hapus buku; maka ketiganya tetap berfungsi seperti Modul 12.
8. Diberikan kata kunci yang tidak cocok (atau kombinasi cari dan kategori tanpa hasil); ketika filter diterapkan; maka tampil pesan "Data buku tidak ditemukan.".

## 8. Backlog praktik individu (Modul 14)

| Urutan | Langkah praktik | Bukti selesai | Kriteria |
|---|---|---|---|
| 1 | Validasi `cari` (maks 100 karakter) dan `kategori_id` yang ada. | Input salah ditolak; input benar diterima. | 4, 6 |
| 2 | `BukuController@index` memfilter data dengan Eloquent. | BK002 saja pada `cari=Laravel`. | 1, 3, 8 |
| 3 | Blade daftar menampilkan filter dan tetap membedakan peran. | Admin melihat aksi, pembaca tidak. | 1, 2, 8 |
| 4 | Uji CRUD admin, larangan pembaca, dan relasi kategori. | Matriks uji terisi dan issue ditutup. | 2, 5, 7 |
| 5 | Commit perubahan dan susun laporan. | Riwayat Git dan bukti browser asli. | semua |

## 9. Repository

- Branch utama `main` dipertahankan.
- Modul 14 dikerjakan di branch `praktik/filter-buku`.
- Perubahan direncanakan hanya pada `BukuController@index`, view `buku/index`, serta tes dan dokumentasi.
- Rancangan diperiksa bersama dosen sebelum dikodekan.
