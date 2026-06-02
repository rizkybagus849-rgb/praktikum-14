# 📰 Web Berita Admin Panel — Praktikum 14 (Pemrograman Web)

[![Laravel Version](https://img.shields.io/badge/Laravel-12.x-FF2D20?style=for-the-badge&logo=laravel)](https://laravel.com)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-4169E1?style=for-the-badge&logo=postgresql)](https://www.postgresql.org)
[![Docker Sail](https://img.shields.io/badge/Laravel%20Sail-Docker-09D426?style=for-the-badge&logo=docker)](https://laravel.com/docs/11.x/sail)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-4.6%20%2F%205-563D7C?style=for-the-badge&logo=bootstrap)](https://getbootstrap.com)

Repository ini merupakan hasil pengembangan sistem manajemen konten (**CMS Web Berita**) pada Praktikum 11. Proyek ini mengintegrasikan mesin templat **Blade**, sistem autentikasi tradisional Laravel, kontrol keamanan database, dan modifikasi penuh pada template **SB Admin 2** untuk menghasilkan dashboard panel admin yang dinamis dan aman.

---

# 🚀 Fitur Utama & Pembaruan Sistem

Aplikasi ini tidak hanya menerapkan dasar integrasi tampilan, melainkan sudah dilengkapi dengan logika bisnis (*business logic*) yang kokoh sesuai dengan rubrik evaluasi.

## 1. 🔐 Autentikasi & Proteksi Keamanan Akun

- **Sistem Auth Tradisional** menggunakan arsitektur controller bawaan Laravel (`LoginController`, `RegisterController`).
- **Password Hashing** menggunakan `Hash::make()` sebelum data masuk ke database.
- **Proteksi Self-Delete** pada `UserController` untuk mencegah admin menghapus akun sendiri.

## 2. 🗂️ Manajemen Kategori dengan Slug Dinamis

- **Automated Slug Generation** menggunakan `Str::slug()`.
- **Relational Integrity Protection** agar kategori yang masih memiliki artikel tidak dapat dihapus.

## 3. ✍️ Manajemen Berita Menyeluruh (CRUD Relasional)

- **Eager Loading Optimization** menggunakan:

```php
Article::with(['category', 'user'])
```

- Validasi judul artikel menggunakan aturan:

```php
'judul' => 'required|min:10|max:255'
```

## 4. 📊 Dashboard Ringkas & UX Informatif

- Dashboard menampilkan:
  - Total Pengguna
  - Total Kategori
  - Total Berita
- Sidebar terintegrasi dengan branding **WEB BERITA**.

---

# 📂 Struktur Proyek Terkini

```text
praktikum-11/
├── app/
│   ├── Http/
│   │   └── Controllers/
│   │       ├── Auth/
│   │       │   ├── LoginController.php
│   │       │   └── RegisterController.php
│   │       ├── ArticleController.php
│   │       ├── CategoryController.php
│   │       ├── UserController.php
│   │       └── HomeController.php
│   └── Models/
│       ├── Article.php
│       ├── Category.php
│       └── User.php
│
├── resources/
│   └── views/
│       ├── layouts/
│       │   ├── admin.blade.php
│       │   ├── app.blade.php
│       │   └── auth.blade.php
│       │
│       ├── admin/
│       │   ├── dashboard.blade.php
│       │   ├── articles/
│       │   ├── categories/
│       │   └── users/
│       │
│       └── public/
│           └── home.blade.php
│
├── routes/
│   └── web.php
│
└── public/
    └── sbadmin2/
```

---

# 🛣️ Pemetaan Route Panel

| Method | URI | Nama Route | Keterangan | Proteksi |
|---|---|---|---|---|
| GET | `/` | `home` | Landing page publik | Public |
| GET | `/admin/dashboard` | `admin.dashboard` | Dashboard statistik | Middleware Auth |
| GET/POST | `/login` | `login` | Form & proses login | Middleware Guest |
| POST | `/logout` | `logout` | Logout sistem | Middleware Auth |
| CRUD | `/admin/users` | `users.*` | Manajemen pengguna | Middleware Auth |
| CRUD | `/admin/categories` | `categories.*` | Manajemen kategori | Middleware Auth |
| CRUD | `/admin/articles` | `articles.*` | Manajemen berita | Middleware Auth |

---

# 🛠️ Instalasi & Menjalankan Project

## Prasyarat

- Docker Desktop aktif
- Composer terpasang

## 1. Clone Repository

```bash
git clone https://github.com/frizennwave/praktikum-11.git
cd praktikum-11
```

## 2. Siapkan File Environment

```bash
cp .env.example .env
```

## 3. Install Dependency

```bash
composer install
```

## 4. Setup SB Admin 2

```bash
chmod +x setup-sbadmin2.sh
./setup-sbadmin2.sh
```

## 5. Jalankan Laravel Sail

```bash
./vendor/bin/sail up -d
```

## 6. Generate Key & Migrasi Database

```bash
./vendor/bin/sail artisan key:generate
./vendor/bin/sail artisan migrate --seed
```

## 7. Buat Storage Link

```bash
./vendor/bin/sail artisan storage:link
```

Akses aplikasi melalui:

- http://127.0.0.1:8080
- http://localhost:8080

---

# 📝 Lisensi & Penggunaan Akademik

Proyek ini dikembangkan khusus untuk kebutuhan praktikum dan pembelajaran mata kuliah **Pemrograman Web Berbasis Framework** Tahun Ajaran **2025/2026**.

Source code dalam repositori ini dapat digunakan sebagai:

- Media pembelajaran Laravel tingkat lanjut
- Referensi implementasi Eloquent ORM
- Contoh fitur keamanan backend Laravel
- Sarana pengembangan arsitektur backend berbasis framework

Diperbolehkan untuk memodifikasi, mempelajari, dan mengembangkan proyek ini untuk kepentingan edukasi dengan tetap mencantumkan atribusi kepada pengembang asli.

---

© 2026 — **Praktikum Pemrograman Web Berbasis Framework**

Dibangun menggunakan **Laravel 12** dan **PostgreSQL (via Laravel Sail)** untuk kebutuhan pembelajaran akademik.
