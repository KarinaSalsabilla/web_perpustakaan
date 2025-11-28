<h1 align="center">📖 Libco — Perpustakaan Digital Modern</h1>

<p align="center">
  Libco adalah aplikasi <b>perpustakaan digital</b> yang modern, responsif, dan mudah digunakan.
  Dibuat untuk mempermudah pengguna dalam mencari, membaca, dan mengelola koleksi buku secara online.
</p>

<p align="center">
  <img src="tampilan_web_gelap.jpeg" width="45%" />
  <img src="tampilan_web_terang.jpeg" width="45%" />
</p>

---

## ✨ Fitur Utama

- 🔍 **Pencarian Buku Cepat** — Berdasarkan judul, pengarang, atau kategori.  
- 📚 **Kategori & Filter Buku** — Membantu pengguna menemukan buku sesuai minat.  
- 🌗 **Dark & Light Mode** — Pilihan mode tampilan sesuai kenyamanan.  
- 📱 **Responsive Design** — Tampilan otomatis menyesuaikan ukuran layar.  
- 📘 **Detail Buku Lengkap** — Sinopsis, pengarang, jumlah halaman, dan lainnya.  
- 🧭 **Navigasi Intuitif** — Menu sederhana & mudah digunakan.  

---

## 🎯 Kegunaan Aplikasi

- Mempermudah pengelolaan koleksi buku digital.  
- Menjadi referensi belajar bagi pelajar, mahasiswa, hingga masyarakat umum.  
- Memberikan pengalaman membaca yang nyaman dengan mode gelap/terang.  
- Mempercepat akses informasi tanpa harus datang ke perpustakaan fisik.  

---

## 🗂️ Struktur Database (ERD Concept)

### **1. Tabel `users`**
| Kolom      | Tipe Data                         | Keterangan |
|------------|------------------------------------|------------|
| id_user    | INT (5) PRIMARY KEY AUTO_INCREMENT | ID unik user |
| email      | VARCHAR(50) UNIQUE NOT NULL        | Email login |
| password   | VARCHAR(255) NOT NULL              | Password terenkripsi |
| role       | ENUM('admin', 'anggota') NOT NULL  | Hak akses |
| status     | TINYINT(1)                         | Status aktif/nonaktif |

---

### **2. Tabel `anggota`**
| Kolom         | Tipe Data       | Keterangan |
|---------------|-----------------|------------|
| id_user       | INT (5) FOREIGN KEY | Relasi ke tabel users |
| nama          | VARCHAR(40)     | Nama anggota |
| nohp          | VARCHAR(15)     | Nomor HP |
| kota          | VARCHAR(20)     | Kota |
| jenis_kelamin | CHAR(1)         | L/P |
| agama         | VARCHAR(10)     | Agama |
| tempat_lahir  | VARCHAR(30)     | Tempat lahir |
| tgl_lahir     | DATE            | Tanggal lahir |

---

### **3. Tabel `e_book`**
| Kolom        | Tipe Data                          | Keterangan |
|--------------|-------------------------------------|------------|
| id_buku      | INT (4) PRIMARY KEY AUTO_INCREMENT  | ID buku |
| judul_buku   | VARCHAR(40)                        | Judul |
| pengarang    | VARCHAR(50)                        | Penulis |
| penerbit     | VARCHAR(30)                        | Penerbit |
| tahun_terbit | YEAR                               | Tahun |
| id_kategori  | INT (3) FOREIGN KEY                | Kategori |
| cover        | VARCHAR(100)                       | Gambar cover |
| file_ebook   | VARCHAR(100)                       | File ebook |
| sinopsis     | TEXT                               | Deskripsi |
| jumlah_ebook | INT NOT NULL                       | Stok |
| no_isbn      | VARCHAR(20)                        | ISBN |

---

### **4. Tabel `kategori`**
| Kolom        | Tipe Data         | Keterangan |
|--------------|--------------------|------------|
| id_kategori  | INT (3) PRIMARY KEY | ID kategori |
| nama_kategori| VARCHAR(30)         | Nama kategori |

---

### **5. Tabel `transaksi`**
| Kolom             | Tipe Data        | Keterangan |
|-------------------|------------------|------------|
| id_peminjam       | INT (5) PRIMARY KEY AUTO_INCREMENT | ID transaksi |
| id_buku           | INT (4) FOREIGN KEY | Buku |
| id_user           | INT (5) FOREIGN KEY | Peminjam |
| tanggal_pinjam    | DATE             | Tanggal pinjam |
| tanggal_batas     | DATE             | Tenggat |
| status_peminjaman | ENUM('aktif','pinjam','kadaluarsa') DEFAULT 'aktif' | Status |

---

### **6. Tabel `riwayat_ebook`**
| Kolom         | Tipe Data       | Keterangan |
|---------------|-----------------|------------|
| id_riwayat    | INT AUTO_INCREMENT PRIMARY KEY | ID riwayat |
| id_user       | INT (5) FOREIGN KEY | User |
| id_buku       | INT (4) FOREIGN KEY | Buku |
| tanggal_pinjam| DATE            | Mulai baca |
| tanggal_batas | DATE            | Batas |
| status_riwayat| ENUM('dibaca','selesai') DEFAULT 'dibaca' | Status |

---

## 🚀 Cara Menjalankan Proyek

```bash
git clone https://github.com/username/libco.git
cd libco
