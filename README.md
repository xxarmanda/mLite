<p align="right">
    <b>Project Code: Sabrina</b><br>
</p>

# 🏥 SIMRS mLITE 

**mLITE** adalah solusi Sistem Informasi Kesehatan (SIK) yang ringan, cepat, dan responsif. Proyek ini merupakan alternatif handal untuk manajemen rumah sakit atau klinik yang dapat diakses melalui browser maupun perangkat mobile.

Dibuat dengan fokus pada fleksibilitas, mLITE memungkinkan pengembang untuk membangun modul kustom secara mandiri berkat arsitektur *Independent Framework* yang sederhana namun bertenaga.

---

## 👥 Tim Pengembang 

Proyek ini dikelola dan dikembangkan lebih lanjut oleh:

* **Armanda Dala Raja** * 📍 Asal: Indramayu, Jawa Barat
    * *Software Engineer / Web Developer*
* **Abdul Fathir** * 📍 Asal: Indramayu, Jawa Barat
    * *Software Engineer / Collaborator*

---

## 🚀 Fitur Unggulan
* **Ultra Lightweight:** Performa cepat tanpa beban sistem yang berat.
* **Fully Responsive:** Tampilan admin dan user menggunakan Bootstrap yang nyaman diakses dari smartphone.
* **Easy Module System:** Kerangka kerja mandiri yang memudahkan pembuatan modul baru.
* **Security Focused:** Proteksi folder sistem dan konfigurasi yang sudah dioptimasi.

## 🛠 Kebutuhan Sistem
Untuk menjalankan mLITE dengan lancar, pastikan server kamu memenuhi kriteria:
* **Web Server:** Apache 2.2+ (dengan `mod_rewrite`) atau Nginx.
* **PHP:** Versi 7.4 hingga 8.3+.
* **Database:** MySQL atau MariaDB.
* **Ekstensi PHP:** `dom`, `gd`, `mbstring`, `pdo`, `zip`, `cURL`.

## 📦 Panduan Instalasi (Step-by-Step)

Ikuti urutan langkah di bawah ini untuk menjalankan aplikasi di lingkungan lokal (XAMPP/Laragon):

### 1. Persiapan Folder Proyek
* Salin folder proyek ini ke direktori server lokal Anda (Contoh: `C:/xampp/htdocs/mLite`).
* Pastikan semua file tersembunyi seperti `.htaccess` dan `.env` sudah ikut tersalin.

### 2. Instalasi Dependensi (Composer)
Buka **Git Bash** atau Terminal di dalam folder proyek tersebut, lalu jalankan perintah:
```bash
composer install

3.  **Persiapan Folder:**
    Pastikan folder `uploads/`, `tmp/`, dan `admin/tmp/` sudah ada dan memiliki izin akses yang benar.
4.  **Konfigurasi Database:**
    * Buat database baru di MySQL.
    * Import file `mlite_db.sql`.
    * Sesuaikan kredensial database pada file `.env`.
5.  **Akses Aplikasi:**
    Buka browser ke alamat proyek. Login Default:
    * **Username:** `admin`
    * **Password:** `admin`

---

## ⚠️ Catatan Penting
* **Keamanan:** Segera ubah password admin setelah login pertama kali.
* **Update:** Jika ada penambahan library di masa depan, jalankan `composer update`.
* **Server:** Untuk pengguna Nginx, pastikan konfigurasi `location` sudah diarahkan ke `index.php`.

---
<p align="center">
    Dikembangkan by Armanda Dala Raja&Abdul Fathir Iman
</p>