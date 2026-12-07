# Praktikum Basis Data - CRUD Sistem Informasi Perpustakaan (PHP Native)

Aplikasi web CRUD sederhana untuk pengelolaan perpustakaan dengan menggunakan bahasa pemrograman **PHP Native (PDO)** dan **MySQL** sesuai studi kasus praktikum Basis Data.

## Fitur Utama
- **Modul Buku**: Menampilkan sebuah daftar buku, pencarian berdasarkan judul/pengarang, tambah buku baru, ubah data buku (ID terkunci), dan hapus buku (dengan proteksi foreign key jika masih ada riwayat peminjaman).
- **Modul Peminjaman**: Menampilkan transaksi peminjaman dengan `INNER JOIN`, filter status (`dipinjam` / `kembali`), penanda keterlambatan (> 7 hari), pencatatan peminjaman buku baru (otomatis mengurangi stok buku dalam transaksi database), pengembalian buku, dan penghapusan transaksi.

## Cara Menjalankan Aplikasi
1. Letakkan folder `perpus-php` di dalam folder `htdocs` (XAMPP) atau `www` (Laragon).
2. Nyalakan **Apache** dan **MySQL** di XAMPP.
3. Buka `http://localhost/phpmyadmin/` dan import file `db_perpustakaan.sql`.
4. Buka browser dan akses `http://localhost/perpus-php/`.

## Tangkapan Layar (Screenshot) Aplikasi

### 1. Halaman Daftar Buku (Read)
![Daftar Buku](screenshots/01_daftar_buku.png)

### 2. Form Tambah / Edit Buku (Create & Update)
![Form Buku](screenshots/02_form_buku.png)

### 3. Halaman Data Peminjaman (Read with JOIN)
![Daftar Peminjaman](screenshots/03_daftar_peminjaman.png)

### 4. Form Catat Peminjaman (Create)
![Form Peminjaman](screenshots/04_form_peminjaman.png)
