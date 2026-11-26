# E-Lapor Polsek Prambanan — RESTful API Backend (`0231_API_ELaporPolsek`)

Backend RESTful API berbasis **Node.js (Express.js)** dan **Cloud Relational Database (MySQL)** untuk aplikasi mobile **E-Lapor Polsek Prambanan** (Polsek Prambanan, Resor Kota Klaten). Layanan ini menangani autentikasi multirole berbasis JWT, manajemen laporan insiden (CRUDS), validasi yurisdiksi batas Jateng–DIY, deteksi duplikasi spasial, anti-spam rate limiting, serta unggah bukti foto penanganan lapangan (TKP) oleh petugas.

- **Penyusun:** Rayvanza Davida Ramadhan (NIM: `20240140231` — Kelas E)
- **Mata Kuliah:** Pengembangan Aplikasi Mobile (PAM) 2026 — Prodi Teknologi Informasi UMY
- **Repositori Mobile (Android Jetpack Compose):** [`Daviddhan21/0231_ELaporPolsek`](https://github.com/Daviddhan21/0231_ELaporPolsek)

---

## 1. Fitur Utama & Logika Bisnis API

1. **Autentikasi Multirole & Role-Based Access Control (JWT):**
   - Registrasi dan login warga (`PELAPOR`) serta akses khusus petugas (`OFFICER` dengan verifikasi NRP & unit kerja).
   - Menggunakan pasangan **Access Token** dan **Refresh Token** JWT serta hashing kata sandi dengan `bcrypt`.
2. **Validasi Yurisdiksi Batas Jateng–DIY (`out_of_jurisdiction`):**
   - Memeriksa koordinat insiden terhadap batas administratif Kecamatan Prambanan, Klaten (termasuk batas Sungai Opak di sisi barat yang berbatasan dengan Sleman/DIY) serta radius maksimal 7 km dari titik pusat Polsek Prambanan (`-7.7547, 110.4912`).
3. **Deteksi Duplikasi Spasial & Anti-Spam Rate Limiting:**
   - Memeriksa potensi laporan ganda pada kategori yang sama dalam radius `< 150 meter` dan rentang `< 2 jam` (`HTTP 409 Conflict` dengan opsi konfirmasi *force submit*).
   - Membatasi maksimal 3 laporan berstatus `PENDING` secara bersamaan per akun warga (`HTTP 429 Too Many Requests`).
4. **Auto-Filter Peta Aktif & Perlindungan Privasi Pelapor:**
   - Endpoint peta aktif (`/api/reports/active-map`) hanya mengembalikan laporan berstatus `PENDING` dan `IN_PROGRESS`, sementara kasus berstatus `SOLVED`, `TRANSFERRED`, dan `REJECTED` tetap tersimpan permanen di riwayat.
   - Penyamaran identitas pelapor (`Pelapor #XXXX`) pada endpoint publik apabila `is_anonymous = true`.
5. **Tindak Lanjut Petugas, Upload Foto TKP & Audit Trail:**
   - Endpoint khusus role `OFFICER` untuk pembaruan status penanganan (`IN_PROGRESS`, `SOLVED`, `TRANSFERRED`, `REJECTED`), pencatatan tindakan kepolisian, serta unggah foto bukti TKP via `multipart/form-data`.

---

## 2. Daftar Endpoint REST API

| Method | Endpoint | Akses | Deskripsi |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/register` | Publik | Registrasi akun baru Pelapor (Warga) |
| `POST` | `/api/auth/login` | Publik | Login Pelapor (Email/NIK) atau Petugas (NRP) |
| `POST` | `/api/auth/refresh` | Publik | Pembaruan Access Token menggunakan Refresh Token |
| `GET` | `/api/categories` | Bearer JWT | Mengambil daftar kategori aduan insiden |
| `GET` | `/api/reports` | Bearer JWT | Mengambil daftar laporan (mendukung `search`, filter `category`, `status`) |
| `GET` | `/api/reports/active-map` | Bearer JWT | Mengambil marker insiden aktif (`PENDING` & `IN_PROGRESS`) untuk peta |
| `GET` | `/api/reports/:id` | Bearer JWT | Mengambil detail laporan lengkap beserta Timeline Audit Trail |
| `POST` | `/api/reports` | `PELAPOR` | Membuat laporan insiden baru (`multipart/form-data` + foto bukti) |
| `PUT` | `/api/reports/:id` | `PELAPOR` | Mengubah laporan milik sendiri (hanya saat status `PENDING`) |
| `DELETE` | `/api/reports/:id` | `PELAPOR` | Menghapus laporan milik sendiri (hanya saat status `PENDING`) |
| `POST` | `/api/reports/:id/respond` | `OFFICER` | Verifikasi kasus, pembaruan status, dan unggah foto TKP petugas |

---

## 3. Skema Basis Data Relasional (4 Entitas Utama)

1. **`users`**: `user_id` (PK), `nik`, `full_name`, `email`, `password_hash`, `phone_number`, `role` (`PELAPOR`/`OFFICER`), `badge_number`, `unit_name`, `created_at`
2. **`categories`**: `category_id` (PK), `category_name`, `icon_code`
3. **`reports`**: `report_id` (PK), `user_id` (FK), `category_id` (FK), `title`, `description`, `priority_level` (`LOW`/`MEDIUM`/`HIGH`/`CRITICAL`), `incident_location`, `latitude`, `longitude`, `image_url`, `status` (`PENDING`/`IN_PROGRESS`/`SOLVED`/`TRANSFERRED`/`REJECTED`), `is_anonymous`, `out_of_jurisdiction`, `created_at`, `updated_at`
4. **`report_responses`**: `response_id` (PK), `report_id` (FK), `officer_id` (FK), `action_taken`, `response_notes`, `proof_image_url`, `updated_status`, `created_at`

---

## 4. Cara Menjalankan Server Secara Lokal

1. **Install dependensi:**
   ```bash
   npm install
