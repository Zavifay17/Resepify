<div align="center">

# 🍳 Resepify (Resify)

### 🤖 Sistem Manajemen Inventaris Dapur Cerdas & Generator Resep Berbasis AI

[![Laravel 12](https://img.shields.io/badge/Laravel-12-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)](https://laravel.com)
[![PHP 8.2+](https://img.shields.io/badge/PHP-%5E8.2-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://www.php.net)
[![MySQL 8](https://img.shields.io/badge/MySQL-8.x-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com)
[![Supabase](https://img.shields.io/badge/Supabase-Cloud%20%26%20Storage-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com)
[![Google Gemini](https://img.shields.io/badge/Google%20Gemini-AI%20%26%20Vision-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white)](https://ai.google.dev)
[![Tests](https://img.shields.io/badge/Tests-87%20Passed-16A34A?style=for-the-badge&logo=phpunit&logoColor=white)](#-pengujian-otomatis-automated-testing)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](LICENSE)

*Mengurangi limbah makanan rumah tangga (**zero-waste kitchen**) lewat pemantauan stok kulkas pintar, deteksi bahan via kamera & Computer Vision, peringatan kedaluwarsa otomatis, dan rekomendasi resep Nusantara maupun modern berbasis AI.*

<br />

<img src="docs/images/tampilan-login.jpg" alt="Tampilan Halaman Masuk Resepify" width="760" />

<br />

[✨ Fitur Utama](#-fitur-utama) •
[🔄 Alur Kerja AI](#-alur-kerja-sistem) •
[🔧 Arsitektur RPL](#-arsitektur--standar-rekayasa-rpl) •
[💾 Desain Database & ERD](#-desain-basis-data--erd) •
[🚀 Instalasi](#-panduan-instalasi-cepat) •
[🧪 Pengujian](#-pengujian-otomatis-automated-testing)

</div>

---

## 📋 Daftar Isi

1. [📌 Ringkasan Proyek](#-ringkasan-proyek)
2. [✨ Fitur Utama](#-fitur-utama)
3. [🔄 Alur Kerja Sistem](#-alur-kerja-sistem)
4. [🔧 Arsitektur & Standar Rekayasa (RPL)](#-arsitektur--standar-rekayasa-rpl)
5. [🧰 Teknologi yang Digunakan](#-teknologi-yang-digunakan)
6. [💾 Desain Basis Data & ERD](#-desain-basis-data--erd)
7. [📁 Struktur Direktori Penting](#-struktur-direktori-penting)
8. [🚀 Panduan Instalasi Cepat](#-panduan-instalasi-cepat)
9. [🔑 Konfigurasi API & Cloud](#-konfigurasi-api--cloud)
10. [🧪 Pengujian Otomatis (Automated Testing)](#-pengujian-otomatis-automated-testing)
11. [🎨 Atribusi Aset Visual](#-atribusi-aset-visual)

---

## 📌 Ringkasan Proyek

**Resepify** adalah aplikasi web berbasis **Laravel 12** yang dirancang sesuai standar **Rekayasa Perangkat Lunak (RPL)** untuk membantu pengguna mengelola bahan makanan di dapur secara efisien dan berkelanjutan. Aplikasi ini memadukan basis data lokal (**MySQL**), cloud real-time & object storage (**Supabase**), serta kecerdasan buatan **Google Gemini API** untuk:

- 📸 **Mengenali bahan makanan langsung dari foto kamera atau unggahan gambar** tanpa input manual yang melelahkan.
- 🥗 **Langsung merekomendasikan 3 ide resep berbeda dari foto yang dipindai**, lengkap dengan foto hidangan open-source yang relevan & modal detail langkah memasak.
- ⏰ **Memantau masa simpan bahan dapur**, mengarsipkan bahan kedaluwarsa secara otomatis, dan menyelamatkan bahan yang hampir habis masa pakainya.
- 🍲 **Menyusun resep kuliner Indonesia** (tradisional Nusantara hingga modern kekinian) lengkap dengan takaran, langkah kerja, tips koki, substitusi bahan, dan estimasi gizi.
- 📊 **Mencatat hit token, latensi, serta penghematan cache AI** untuk kebutuhan audit sistem.

---

## ✨ Fitur Utama

| Ikon | Fitur | Ringkasan Kemampuan |
| :---: | :--- | :--- |
| 📸 | **Vision AI & Live Camera Capture** | Ambil foto langsung dari kamera perangkat (`getUserMedia`), unggah berkas, atau uji 4 sampel foto lokal (`/vision`). Gemini Vision mengenali nama bahan, kategori, jumlah, satuan, lokasi simpan, dan masa simpan dalam format JSON. |
| 🍽️ | **Rekomendasi Resep dari Deteksi Foto** | Setelah bahan terdeteksi, pengguna dapat memilih **Simpan Semua ke Inventaris** atau langsung menekan **Rekomendasikan Resep AI** untuk mendapat 3 ide masakan berbeda dengan foto hidangan open-source Wikimedia Commons yang beragam dan **Modal Detail Resep** interaktif. |
| 🧠 | **AI Recipe Generator & Cache L1/L2** | Meracik resep dari kombinasi stok kulkas & preferensi pengguna melalui `RecipeService` dengan **Caching Bertingkat** (**L1 Laravel Cache** + **L2 MySQL `recipes_cache`**) guna memangkas latensi dan menghemat kuota token API. |
| ⏰ | **Smart Expiration Alert & Arsip Otomatis** | Memprioritaskan bahan bersisa masa simpan **≤ 3 hari**, tombol 1-klik **Selamatkan Bahan**, scheduler harian `resepify:check-expirations` (`07:00`), serta pengarsipan otomatis (`archived_at`) untuk bahan kedaluwarsa `> 1 hari`. |
| 🔄 | **AI Substitute Suggestion** | Saat kekurangan bahan tertentu di halaman resep, Gemini AI memberikan 2–3 bahan pengganti terdekat di Indonesia lengkap dengan rasio takaran & catatan rasa (`SubstituteController` + `recipe_substitutions`). |
| 📚 | **Katalog Kuliner Nusantara** | Dilengkapi seeder berisi **83 bahan dapur Nusantara** (`IngredientSeeder`) dan **ratusan resep masakan Indonesia** (`RecipeSeeder` + 13 berkas dataset di `database/seeders/data/`) mencakup kuliner Jawa, Sumatera, Kalimantan, Sulawesi, Bali, NTB/NTT, Maluku, Papua, jajanan pasar, minuman, dan menu modern. |
| ☁️ | **Hybrid MySQL + Supabase Cloud** | MySQL lokal melayani proses utama berlatensi rendah, sementara **Supabase Cloud** menyinkronkan 9 tabel relasional (`SyncInventoryToSupabaseJob` via Laravel Queue) serta menyimpan foto unggahan di bucket `ingredients`. |
| 🔐 | **Autentikasi Manual & Google OAuth** | Registrasi & login menggunakan email/kata sandi maupun **Akun Google** via **Laravel Socialite** (`google_id`, avatar, dan penautan otomatis berdasarkan email). |
| 📊 | **Monitoring Token & Log AI** | Halaman `/logs` mencatat `prompt_tokens`, `response_tokens`, `total_tokens`, `execution_time_ms`, status eksekusi (`success`, `fallback`, `error`), dan estimasi penghematan token dari cache. |
| 🍲 | **Animator Tunggu AI Interaktif** | Setiap proses AI menampilkan animasi panci dapur interaktif (`partials/ai-wait.blade.php` + `public/js/ai-wait.js`) dengan progres fase nyata dan penunjuk waktu berjalan. |

---

## 🔄 Alur Kerja Sistem

```mermaid
flowchart LR
    A["📸 Kamera / Unggah Foto"] --> B["🤖 Gemini Vision AI"]
    B --> C{"📋 Bahan Terdeteksi"}
    C -->|"Simpan Semua ke Inventaris"| D["🗄️ MySQL + Queue Sync ke Supabase"]
    C -->|"Rekomendasikan Resep AI"| E["🍳 3 Ide Resep Sesuai Bahan"]
    E --> F["🖼️ Foto Hidangan Wikimedia Commons"]
    F --> G["📖 Kartu Ringkas & Modal Detail Resep"]
    D --> H["⏰ Pantau Kedaluwarsa (≤ 3 Hari)"]
    H --> I["⚡ Generator Resep & Penyelamat Bahan"]
```

---

## 🔧 Arsitektur & Standar Rekayasa (RPL)

Proyek ini dibangun mengikuti prinsip *clean architecture* agar mudah diuji dan dipelihara:

- 🧩 **Service Pattern (`app/Services/`)**: Seluruh integrasi API eksternal dan logika domain dipisahkan dari Controller ke dalam `GeminiService`, `SupabaseService`, `InventoryService`, `RecipeService`, dan `HidanganFotoService`.
- 📐 **Strict JSON Prompting**: Seluruh prompt ke Google Gemini API diarahkan menghasilkan respons JSON terstruktur agar aman diparsing ke komponen Blade & Alpine.js tanpa error parsing.
- ⚡ **Asynchronous Queue & Task Scheduler**:
  - `App\Jobs\SyncInventoryToSupabaseJob` menangani sinkronisasi inventaris ke cloud di antrean background (`supabase` queue).
  - `Schedule::command('resepify:check-expirations')->dailyAt('07:00')` memantau stok kulkas mendekati kedaluwarsa secara otomatis (`routes/console.php`).
- 🖼️ **Smart Open-Source Dish Photo Matching (`HidanganFotoService`)**: Mencocokkan judul resep & bahan ke Wikimedia Commons secara berjenjang (frasa Indonesia → terjemahan Inggris → kategori masakan → bahan utama) dengan penyaringan ketat terhadap foto non-hidangan/bahan mentah serta deduplikasi URL antar kartu rekomendasi.
- 🔒 **Credential Hygiene**: Data sensitif (`password`, `remember_token`, API key di `system_settings`, dan `SUPABASE_ACCESS_TOKEN`) dikecualikan dari sinkronisasi cloud di `SupabaseService`.

---

## 🧰 Teknologi yang Digunakan

| Layer | Teknologi | Fungsi Utama |
| :--- | :--- | :--- |
| 🔥 **Backend** | **Laravel 12** (`PHP ^8.2`) | MVC, Service Pattern, Queue Jobs, Console Commands & Scheduler |
| 🔐 **OAuth 2.0** | **Laravel Socialite** (`^5.33`) | Registrasi & Login dengan Akun Google (`google_id` & avatar) |
| 🗄️ **Database Lokal** | **MySQL 8.x** | Autentikasi, inventaris, cache resep L2, substitusi, pengaturan, & log AI |
| ☁️ **Cloud & Storage** | **Supabase** (PostgREST + Storage API) | Skema cloud 9 tabel berelasi (ERD), real-time sync, & object storage foto |
| 🧠 **Artificial Intelligence** | **Google Gemini API** (Text & Vision) | Deteksi bahan dari foto, rekomendasi resep, generator resep, nutrisi, & substitusi |
| 🖼️ **Foto Hidangan** | **Wikimedia Commons API** | Pengambilan foto hidangan open-source berlisensi bebas sesuai judul resep |
| 🎨 **Frontend** | **Blade**, CSS Custom (`resepify.css`), **Alpine.js**, **Lucide Icons**, **SweetAlert2** | Antarmuka ringan, responsif, modal interaktif, & progres AI realtime |
| 🧪 **Testing** | **PHPUnit 11** (`php artisan test`) | 86 test case mencakup alur pengguna, Vision AI, OAuth, cloud sync, & foto hidangan |

---

## 💾 Desain Basis Data & ERD

Skema database lokal (`database/migrations/`) dan cloud (`supabase/sql/setup.sql`) mencakup **9 tabel utama** yang saling berelasi:

```mermaid
erDiagram
    users ||--o{ kitchen_inventories : "memiliki stok"
    users ||--o{ ingredient_requests : "mengirim deteksi"
    users ||--o{ recipes_cache : "menyimpan resep"
    users ||--o{ recipes : "membuat resep"
    users ||--o{ recipe_substitutions : "meminta substitusi"
    users ||--o{ ai_logs : "mencatat hit AI"
    ingredients ||--o{ kitchen_inventories : "referensi master"
    ingredient_requests ||--o{ recipes : "menghasilkan"
    recipes_cache ||--o{ recipe_substitutions : "memiliki pengganti"

    users {
        bigint id PK
        string name
        string email UK
        string google_id UK
        string password "nullable untuk Google OAuth"
        json diet_preferences
        string cooking_skill
    }

    ingredients {
        bigint id PK
        string name UK
        string category
        string region_origin
        string default_unit
        int typical_shelf_life_days
        int calories_per_100g
    }

    kitchen_inventories {
        bigint id PK
        bigint user_id FK
        bigint ingredient_id FK
        string item_name
        decimal quantity
        string unit
        date expiration_date
        string status
        timestamp archived_at
        string supabase_id
    }

    recipes_cache {
        bigint id PK
        bigint user_id FK
        string title
        string cuisine_type
        string region
        string ingredient_hash
        json used_ingredients
        json instructions
        json nutrition_facts
        boolean is_favorite
    }

    recipe_substitutions {
        bigint id PK
        bigint user_id FK
        bigint recipe_id FK
        string original_ingredient
        string substitute_ingredient
        string ratio_adjustment
    }

    ai_logs {
        bigint id PK
        bigint user_id FK
        string action_type
        string model_used
        int total_tokens
        int execution_time_ms
        string status
    }

    system_settings {
        bigint id PK
        string key UK
        text value
        string description
    }
```

---

## 📁 Struktur Direktori Penting

```text
├── 📂 app/
│   ├── 📂 Console/Commands/
│   │   ├── CheckExpirationsCommand.php   # ⏰ Scheduler cek bahan kedaluwarsa & resep penyelamat
│   │   └── FetchRecipeImagesCommand.php  # 🖼️ Ambil foto hidangan katalog dari Wikimedia Commons
│   ├── 📂 Http/Controllers/
│   │   ├── AuthController.php            # 🔐 Login manual, registrasi, & Google OAuth Socialite
│   │   ├── DashboardController.php       # 📊 Ringkasan stok, bahan kedaluwarsa, & statistik AI
│   │   ├── InventoryController.php       # 🧊 CRUD inventaris, filter/arsip, cetak laporan, & sync
│   │   ├── VisionController.php          # 📸 Kamera/unggah foto, Gemini Vision, rekomendasi & simpan massal
│   │   ├── RecipeController.php          # 🍳 Generator resep AI, katalog Nusantara, & rescue
│   │   ├── SubstituteController.php      # 🔄 Rekomendasi bahan pengganti berbasis AI
│   │   ├── AiLogController.php           # 📈 Monitoring pemakaian token & latensi AI
│   │   └── SettingController.php         # ⚙️ Pengaturan Gemini, Supabase, ERD, & Login Google
│   ├── 📂 Jobs/
│   │   └── SyncInventoryToSupabaseJob.php
│   ├── 📂 Models/                        # 🧩 User, Ingredient, KitchenInventory, RecipeCache, dll.
│   └── 📂 Services/                      # 🧠 GeminiService, SupabaseService, RecipeService, HidanganFotoService, InventoryService
├── 📂 database/
│   ├── 📂 migrations/                    # 🗄️ Skema tabel MySQL + kolom arsip & google_id
│   └── 📂 seeders/                       # 🌱 Seeder akun demo, 83 bahan, & 13 dataset kuliner Nusantara
├── 📂 public/
│   ├── 📂 css/resepify.css               # 🎨 Stylesheet utama Resepify
│   ├── 📂 js/ai-wait.js                  # ⏳ Pengatur progres animasi tunggu AI realtime
│   └── 📂 images/                        # 🖼️ Latar auth, placeholder batik, & 4 sampel Deteksi Foto
├── 📂 resources/views/                   # 🖥️ Antarmuka Blade (auth, dashboard, inventory, vision, recipes, logs, settings)
├── 📂 routes/
│   ├── web.php                           # 🌐 Routing aplikasi & endpoint Google OAuth
│   └── console.php                       # 🗓️ Penjadwalan harian resepify:check-expirations
├── 📂 supabase/sql/
│   └── setup.sql                         # ☁️ Skrip DDL idempoten 9 tabel + FK ERD + RLS + Storage bucket
└── 📂 tests/Feature/                     # 🧪 7 suite Feature Test PHPUnit
```

---

## 🚀 Panduan Instalasi Cepat

### Prasyarat
- **PHP** `^8.2` (ekstensi `pdo_mysql`, `curl`, `openssl`, `mbstring`, `fileinfo`)
- **Composer**
- **MySQL** (misalnya melalui **Laragon** atau **XAMPP**)

### Langkah Menjalankan di Lokal

```bash
# 1. Clone repository
git clone https://github.com/Zavifay17/Resify.git
cd Resify

# 2. Pasang seluruh dependensi PHP
composer install

# 3. Salin file environment dan buat application key
cp .env.example .env
php artisan key:generate

# 4. Pastikan MySQL menyala dan database `resepify` tersedia, lalu jalankan migrasi & seeder
php artisan migrate --seed

# 5. Buat symbolic link storage (WAJIB agar foto unggahan & tangkapan kamera tampil)
php artisan storage:link

# 6. Jalankan server pengembangan lokal
php artisan serve
```

> [!IMPORTANT]
> - Pastikan layanan **MySQL** sudah aktif di Laragon/XAMPP sebelum mengakses aplikasi atau menjalankan migrasi.
> - Perintah `php artisan storage:link` **wajib** dijalankan; tanpanya foto hasil unggahan dan tangkapan kamera di **Deteksi Foto** tidak dapat dibuka melalui `public/storage`.

---

## 🔑 Konfigurasi API & Cloud

<details>
<summary><strong>🤖 1. Konfigurasi Google Gemini API</strong></summary>

1. Buat API Key di [Google AI Studio](https://aistudio.google.com/).
2. Masukkan ke `.env`:
   ```dotenv
   GEMINI_API_KEY=AIzaSy...
   GEMINI_MODEL=gemini-3.5-flash
   ```
   atau simpan langsung lewat menu **Pengaturan → Google Gemini API** lalu klik **Uji koneksi Gemini**.

</details>

<details>
<summary><strong>☁️ 2. Konfigurasi Supabase Cloud & Skema ERD (9 Tabel)</strong></summary>

1. Isi `SUPABASE_URL`, `SUPABASE_KEY`, `SUPABASE_SERVICE_KEY`, dan `SUPABASE_BUCKET=ingredients` pada `.env` atau halaman **Pengaturan → Supabase Cloud**.
2. Bangun skema 9 tabel beserta relasi ERD & Storage bucket dengan salah satu cara berikut:
   - **Manual lewat SQL Editor**: Klik **Salin Script SQL Setup** di halaman **Pengaturan** (berkas [`supabase/sql/setup.sql`](supabase/sql/setup.sql)), tempel ke **Supabase → SQL Editor**, klik **RUN**, lalu klik **Sinkronkan data cloud**.
   - **Otomatis dari aplikasi**: Tambahkan `SUPABASE_ACCESS_TOKEN` dari [supabase.com/dashboard/account/tokens](https://supabase.com/dashboard/account/tokens) ke `.env`, lalu klik **Bangun semua tabel otomatis**.
     ```dotenv
     SUPABASE_ACCESS_TOKEN=sbp_xxxxxxxx
     ```
     *(Token ini hanya dibaca dari `.env`, tidak pernah disimpan ke database atau dikirim ke cloud).*

</details>

<details>
<summary><strong>🔐 3. Konfigurasi Login & Daftar dengan Akun Google (OAuth 2.0)</strong></summary>

#### A. Buat Kredensial di Google Cloud Console
1. Buka [Google Cloud Console](https://console.cloud.google.com/) dan pilih project aplikasi Anda.
2. Buka **Google Auth Platform → Branding**: isi *App name* (`Resepify`), *User support email*, dan *Developer contact email* → **Save**.
3. Buka **Google Auth Platform → Audience**: pilih *User type* **External**. Selama status masih **Testing**, tambahkan email penguji pada bagian **Test users** agar tidak ditolak dengan `access_denied`.
4. Buka **Google Auth Platform → Clients → Create Clients** → pilih tipe **Web application**.
5. Isi **Authorized JavaScript origins**: `http://localhost:8000` (tambahkan `http://127.0.0.1:8000` bila perlu).
6. Isi **Authorized redirect URIs**: `http://localhost:8000/auth/google/callback` (harus sama persis dengan URI callback di halaman **Pengaturan**).
7. Salin **Client ID** (`*.apps.googleusercontent.com`) dan **Client Secret** (`GOCSPX-*`).

#### B. Masukkan Kredensial ke Aplikasi
- **Cara 1 (melalui UI):** Buka **Pengaturan → Login Google**, tempel *Client ID* dan *Client Secret*, lalu klik **Simpan konfigurasi API**.
- **Cara 2 (melalui `.env`):**
  ```dotenv
  GOOGLE_CLIENT_ID=xxxxxxxx.apps.googleusercontent.com
  GOOGLE_CLIENT_SECRET=GOCSPX-xxxxxxxx
  GOOGLE_REDIRECT_URI=http://localhost:8000/auth/google/callback
  ```
  Setelah mengubah `.env`, jalankan `php artisan config:clear`.

> [!TIP]
> Selama kredensial Google belum diisi, tombol **Daftar/Masuk dengan Google** otomatis disembunyikan agar halaman autentikasi tetap bersih tanpa error.

</details>

---

## 🧪 Pengujian Otomatis (Automated Testing)

Pastikan service MySQL lokal aktif, lalu jalankan seluruh rangkaian pengujian dan audit keamanan:

```bash
php artisan test
composer audit
```

**Ringkasan Cakupan Pengujian (86 Passed / 361 Assertions):**

| Suite Pengujian | Fokus Pengujian |
| :--- | :--- |
| 🧭 `AlurPenggunaanTest` | Akses 7 rute utama, CRUD inventaris, pengarsipan kedaluwarsa, generator resep, substitusi bahan, penyelamat bahan, laporan cetak, & tes koneksi API |
| ⏳ `AnimasiLoadingAiTest` | Komponen panci tunggu AI (`data-ai-wait`), progres realtime (`ai-wait.js`), & urutan langkah animasi |
| 🔐 `AutentikasiGoogleTest` | Registrasi/login manual & Google OAuth, penautan akun via email, validasi format Client ID/Secret, & pesan error OAuth |
| 📸 `DeteksiFotoTest` | Unggah foto, tangkapan kamera, sampel foto, rekomendasi 3 resep dari foto, keberagaman foto Wikimedia Commons, & modal detail resep |
| 🖼️ `FotoHidanganResepTest` | Pencocokan judul hidangan di Wikimedia Commons, penyaringan foto non-masakan/bahan mentah, & fallback placeholder |
| ☁️ `SupabaseSkemaCloudTest` | Manajemen skema cloud 9 tabel, urutan sinkronisasi induk–anak, perlindungan kolom rahasia, & ketahanan skema parsial |
| 🔑 `UjiKoneksiGeminiTest` | Validasi format Gemini API Key & fallback aman ke konfigurasi `.env` |
| ✅ `Unit\ExampleTest` & `Feature\ExampleTest` | Pengujian unit dasar & pengalihan rute beranda (`/`) |

---

## 🎨 Atribusi Aset Visual

- 🖼️ **Latar halaman Masuk & Daftar**: [`bahan-dapur-unsplash.jpg`](public/images/auth/bahan-dapur-unsplash.jpg) karya [Andre Benz (@trapnation)](https://unsplash.com/@trapnation) via Unsplash (lisensi bebas Unsplash).
- 📷 **Foto sampel halaman Deteksi Foto** (`public/images/samples/`):

| Berkas | Isi Foto | Sumber | Lisensi |
| :--- | :--- | :--- | :--- |
| `kulkas-sayur.jpg` | Sayur & buah di dalam kulkas | Wikimedia Commons — *Fruits and Vegetables in Refrigerator* (Alabama Extension) | `CC0` |
| `belanja-pasar.jpg` | Los pasar tradisional (timun, wortel, serai, rimpang) | Wikimedia Commons — *Pasar Rakyat Kedungmaling 075305* (Abdul Hanif Arromy) | `CC BY 4.0` |
| `bumbu-dapur.jpg` | Rempah & bumbu dapur Nusantara | Wikimedia Commons — *Ragam Rempah dan Bumbu Dapur* (M Joko Apriyo Putro) | `CC BY-SA 4.0` |
| `bumbu-sachet.jpg` | Bumbu instan sachet (merek fiktif "Racik Nusa") | Aset gambar sintetis (non-merek dagang nyata) | Bebas pakai |

---

<div align="center">

📄 Dirilis di bawah lisensi **[MIT](LICENSE)** · Dikembangkan dengan ❤️ menggunakan **Laravel 12**, **Supabase**, dan **Google Gemini AI**

</div>
