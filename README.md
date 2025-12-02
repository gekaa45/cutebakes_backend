# 🍰 CuteBakes Backend
Backend sederhana untuk toko roti **CuteBakes**.  
Aplikasi ini menyediakan CRUD (Create, Read, Update, Delete) untuk produk bakery seperti cake, muffin, cookies, dan lainnya.

## 📌 Deskripsi Singkat
Sistem backend ini dirancang untuk mengelola data produk dengan atribut:

- `name`
- `category`
- `price`
- `stock`
- `status`
- 
  cutebakes_backend/
  ├── public/           # web root (index.php, create.php, edit.php, delete.php, style.css)
  ├── includes/         # config & classes (Database.php, BakeryRepository.php, config.php)
  ├── uploads/          # folder untuk menyimpan file gambar
  └── schema.sql        # struktur tabel database
  ```

### 🔑 Class Utama
- **Database.php** → Singleton PDO
- **BakeryRepository.php** → Implementasi CRUD (prepared statements)

## 🚀 Cara Menjalankan

### **1. Import database**
Pakai CLI:
mysql -u root -p < schema.sql
Atau bisa lewat **phpMyAdmin** → Import → pilih `schema.sql`.
### **2. Sesuaikan konfigurasi DB**
Edit file:
includes/config.php
### **3. Jalankan server**
Pakai built-in PHP:
php -S localhost:8000 -t public
### **4. Akses aplikasi**
Buka browser:
http://localhost:8000/index.php
## 🎯 Fitur Aplikasi
- Tambah produk
- Melihat daftar produk
- Mengubah data produk
- Menghapus data
- Validasi server side
- Tampilan HTML sederhana & cute
## 🧪 Contoh Skenario Pengujian
1. **Tambah produk:** buka *Add New Treat*, isi form + upload gambar.
2. **Cek list produk:** kembali ke halaman utama, data baru muncul.
3. **Edit produk:** klik *Edit*, ubah harga/kategori dsb.
4. **Hapus produk:** klik *Delete* lalu konfirmasi.
