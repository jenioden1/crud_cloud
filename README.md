# CRUD Siswa - Nama dan Kelas

Aplikasi CRUD sederhana untuk mengelola data siswa (nama dan kelas) menggunakan PHP dan Tailwind CSS.

## Fitur

- ✅ Tambah data siswa baru
- ✅ Lihat daftar semua siswa
- ✅ Edit data siswa yang sudah ada
- ✅ Hapus data siswa
- ✅ Interface yang responsif dengan Tailwind CSS
- ✅ Modal untuk edit dan konfirmasi hapus

## Instalasi

1. **Setup Database**
   - Pastikan XAMPP sudah terinstall dan MySQL service berjalan
   - Buka phpMyAdmin di browser: `http://localhost/phpmyadmin`
   - Import file `sql/create_table.sql` atau jalankan query berikut:
   ```sql
   CREATE DATABASE IF NOT EXISTS crud_siswa;
   USE crud_siswa;
   
   CREATE TABLE IF NOT EXISTS siswa (
       id INT AUTO_INCREMENT PRIMARY KEY,
       nama VARCHAR(100) NOT NULL,
       kelas VARCHAR(50) NOT NULL,
       created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
       updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
   );
   ```

2. **Setup Aplikasi**
   - Copy folder ini ke `C:\xampp\htdocs\CRUD`
   - Pastikan Apache service di XAMPP sudah berjalan
   - Buka browser dan akses: `http://localhost/CRUD`

## Struktur File

```
CRUD/
├── config/
│   └── database.php          # Konfigurasi koneksi database
├── sql/
│   └── create_table.sql      # Script untuk membuat database dan tabel
├── index.php                 # File utama aplikasi CRUD
└── README.md                 # Dokumentasi
```

## Penggunaan

1. **Tambah Data Siswa**
   - Isi form "Tambah Data Siswa" dengan nama dan kelas
   - Klik tombol "Tambah Data"

2. **Edit Data Siswa**
   - Klik tombol "Edit" pada baris data yang ingin diedit
   - Ubah data di modal yang muncul
   - Klik "Simpan" untuk menyimpan perubahan

3. **Hapus Data Siswa**
   - Klik tombol "Hapus" pada baris data yang ingin dihapus
   - Konfirmasi penghapusan di modal yang muncul

## Teknologi yang Digunakan

- **PHP 7.4+** - Backend logic
- **MySQL** - Database
- **PDO** - Database connection
- **Tailwind CSS** - Styling framework
- **HTML5** - Markup
- **JavaScript** - Frontend interactions

## Screenshot

Aplikasi memiliki interface yang clean dan modern dengan:
- Form input yang responsif
- Tabel data yang mudah dibaca
- Modal untuk edit dan konfirmasi hapus
- Design yang mobile-friendly

## Troubleshooting

- **Database connection error**: Pastikan MySQL service di XAMPP sudah berjalan
- **Page not found**: Pastikan file berada di folder `htdocs` dan Apache service berjalan
- **Permission denied**: Pastikan folder memiliki permission yang tepat
