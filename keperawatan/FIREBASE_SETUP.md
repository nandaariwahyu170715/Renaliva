# Panduan Pembuatan & Menghubungkan Renaliva ke Firebase

**Renaliva** (*Pendamping Paliatif Ginjal*) menggunakan **sistem 1 akun saja (Akun Pasien)** — tidak ada akun terpisah untuk keluarga pendamping atau perawat. Data setiap pasien terisolasi aman berdasarkan `uid` melalui **Firebase Authentication** dan **Cloud Firestore**.

---

## 1. Buat Project Firebase Baru (Renaliva)
1. Buka [Firebase Console](https://console.firebase.google.com/) dan login dengan akun Google Anda.
2. Klik **Add project** (atau **Create a project**).
3. Beri nama project, misalnya **`Renaliva`** (Firebase akan membuat *Project ID* unik seperti `renaliva-12345`).
4. *(Opsional)* Aktifkan atau nonaktifkan Google Analytics sesuai kebutuhan, lalu klik **Create project**.
5. Setelah project siap, klik **Continue**.

## 2. Daftarkan Aplikasi Web & Ambil `firebaseConfig`
1. Di dashboard **Project Overview**, klik ikon **Web (`</>`)** (atau **Add app → Web**).
2. Beri nama panggilan aplikasi, misalnya **`renaliva-web`**.
3. *(Opsional)* Centang **Also set up Firebase Hosting for this app** jika berencana langsung deploy ke Hosting.
4. Klik **Register app**.
5. Salin objek `firebaseConfig` yang muncul, contohnya:
   ```js
   const firebaseConfig = {
     apiKey: "AIzaSy...",
     authDomain: "renaliva-xxxxx.firebaseapp.com",
     projectId: "renaliva-xxxxx",
     storageBucket: "renaliva-xxxxx.firebasestorage.app",
     messagingSenderId: "123456789012",
     appId: "1:123456789012:web:xxxxxxxxxxxx"
   };
   ```
6. Klik **Continue to console**. *(Anda juga bisa melihat ulang konfigurasi ini kapan saja di ikon roda gigi ⚙️ **Project settings → General → Your apps**.)*

## 3. Aktifkan Authentication (Akun Pasien)
1. Di menu kiri, buka **Build → Authentication → Get started**.
2. Pada tab **Sign-in method**, aktifkan **Email/Password** (centang *Enable*, lalu klik **Save**).
3. *(Opsional)* Aktifkan **Google** jika ingin tombol *Masuk dengan Google* berfungsi (pilih email dukungan project lalu **Save**).
4. Buka tab **Settings → Authorized domains**:
   - Pastikan `localhost` sudah terdaftar untuk pengujian lokal.
   - Jika memakai domain custom, tambahkan nama domain saja (tanpa `https://` dan tanpa nomor port).
   - Domain default Firebase Hosting (`renaliva-xxxxx.web.app` dan `renaliva-xxxxx.firebaseapp.com`) otomatis terdaftar.

## 4. Aktifkan Cloud Firestore Database (`renaliva`) & Security Rules
1. Di menu kiri, buka **Build → Firestore Database → Create database**.
2. Pada kolom **Database ID**, isi **`renaliva`** *(wajib huruf kecil — Firebase tidak mengizinkan huruf kapital seperti `Renaliva`)*.
3. Pilih lokasi server terdekat, misalnya **`asia-southeast2` (Jakarta)**, lalu klik **Next**.
4. Pilih **Start in production mode**, lalu klik **Create**.
   > **Catatan paket gratis (Spark):** Setiap project Firebase hanya mendapat **1 database Firestore gratis**. Jika project Anda sudah memiliki database `(default)` dan Anda ingin memakai yang gratis itu saja, ubah `FIRESTORE_DATABASE_ID` di HTML dan `"database"` di `firebase.json` menjadi `"(default)"`.
5. Terapkan aturan keamanan dari file [`firestore.rules`](./firestore.rules):
   - **Cara A — Melalui Firebase Console (paling mudah):**
     1. Pastikan database yang terpilih adalah **`renaliva`**, lalu buka tab **Rules**.
     2. Hapus seluruh isi editor, salin & tempel seluruh isi file [`firestore.rules`](./firestore.rules), lalu klik **Publish**.
   - **Cara B — Melalui Firebase CLI:**
     ```bash
     npx -y firebase-tools@latest login
     npx -y firebase-tools@latest use renaliva
     npx -y firebase-tools@latest deploy --only firestore:rules
     ```
     *(Jika Project ID yang dibuat Firebase berbeda, misalnya `renaliva-12345`, ganti `renaliva` di `.firebaserc` dan perintah `use` dengan Project ID tersebut.)*

## 5. Hubungkan `firebaseConfig` ke Website Renaliva
Ada **dua cara** untuk menghubungkan website ke project Firebase Renaliva:

### Cara A — Langsung lewat Antarmuka Aplikasi (Cepat untuk Uji Coba)
1. Jalankan website Renaliva lewat server lokal (lihat bagian 6) atau URL Hosting.
2. Klik tombol **Konfigurasi Firebase** di halaman Login atau di menu sidebar.
3. Tempelkan seluruh blok `firebaseConfig` (format objek JS maupun JSON didukung).
4. Klik **Simpan & Hubungkan**. Aplikasi akan memuat ulang otomatis dan status berubah menjadi **`Firebase Terhubung (<projectId>)`**.
   *(Konfigurasi ini tersimpan di `localStorage` browser dengan kunci `renaliva-firebase-config-v1`.)*

### Cara B — Tanam Permanen di File HTML (Disarankan Sebelum Deploy)
1. Buka file `Pendamping_Ginjal_Floating_Sidebar.html` dengan teks editor (misalnya VS Code).
2. Cari konstanta `DEFAULT_FIREBASE_CONFIG`.
3. Ganti semua nilai placeholder (`GANTI_...` / `renaliva-project-id`) dengan nilai asli dari Firebase Console Anda.
4. Simpan file. Sekarang siapa pun yang membuka website langsung terhubung ke Firebase Renaliva tanpa perlu menempel config secara manual.

> **Catatan Penting:** Firebase Authentication **tidak mendukung protokol `file://`** (klik dua kali file HTML langsung). Saat dibuka lewat `file://` atau belum diisi konfigurasi Firebase, Renaliva otomatis berjalan di **Mode Pratinjau Lokal** sehingga semua fitur tetap bisa dicoba secara offline.

## 6. Menjalankan Lokal & Deploy ke Firebase Hosting

### Uji Coba Lokal (dengan Firebase Aktif)
Jalankan salah satu perintah berikut di folder proyek:
- **Python:**
  ```bash
  python -m http.server 8080
  ```
  lalu buka `http://localhost:8080/Pendamping_Ginjal_Floating_Sidebar.html`.
- **VS Code:** klik kanan `Pendamping_Ginjal_Floating_Sidebar.html` → **Open with Live Server**.

### Deploy ke Internet (Firebase Hosting)
1. Pastikan file `.firebaserc` berisi Project ID Anda (saat ini diset ke `renaliva`; sesuaikan jika Firebase menambahkan angka di belakangnya, mis. `renaliva-xxxxx`):
   ```json
   {
     "projects": {
       "default": "renaliva"
     }
   }
   ```
   *(Atau jalankan `npx -y firebase-tools@latest use --add` lalu pilih project Renaliva Anda.)*
2. Deploy **Firestore Rules** dan **Website Hosting** sekaligus:
   ```bash
   npx -y firebase-tools@latest login
   npx -y firebase-tools@latest deploy --only firestore:rules,hosting
   ```
3. Setelah selesai, Firebase akan menampilkan URL online aplikasi Anda, misalnya:
   `https://renaliva-xxxxx.web.app`

## 7. Struktur Database Firestore & Penyimpanan Lokal

### Koleksi Cloud Firestore (dalam project Firebase Renaliva)
- `users/{uid}` — profil akun pasien (`uid`, `nama`, `email`, `peran: "pasien"`, `statusDialisis`, `usia`, `jenisKelamin`, `noRm`, `alamat`, `targetCairan`, `beratKering`, `nakesPinHash`, `nakesPinSalt`, `createdAt`, `updatedAt`). *PIN Nakes disimpan sebagai hash `SHA-256` bersalt, bukan teks biasa.*
- `users/{uid}/entries/{YYYY-MM-DD}` — catatan harian (skor ESAS, tanda bahaya, checklist, cairan, berat badan, tidur, keluhan lain, `savedAt`).
- `users/{uid}/visits/{visitId}` — jadwal & hasil visit (tanggal, jam, jenis, status, lokasi, petugas, persiapan, catatan, tanda vital: `td`/`nadi`/`rr`/`suhu`/`spo2`/`bbVisit`, `hasilVisit`, `tindakLanjut`).
- `users/{uid}/meta/kontak` — daftar kontak darurat & keluarga (`c1`–`c5`, `updatedAt`).

### Kunci Database Lokal (`localStorage` — Mode Pratinjau & Pengaturan)
- `renaliva-firebase-config-v1` — konfigurasi Firebase yang disimpan dari modal UI
- `renaliva-theme-v1` — preferensi tema terang/gelap
- `renaliva-local-users-v1` — akun lokal (hanya dipakai saat Mode Pratinjau Lokal)
- `renaliva-local-session-v1` — sesi aktif lokal
- `renaliva-entries-{uid}-v1` — catatan harian lokal
- `renaliva-visits-{uid}-v1` — jadwal & hasil visit lokal
- `renaliva-contacts-{uid}-v1` — daftar kontak lokal

## 8. Cara Penggunaan Singkat Aplikasi Renaliva
1. **Daftar Akun Pasien (bersama Nakes):** buka tab *Daftar*, isi identitas pasien dan buat **PIN Nakes** untuk mengunci pengeditan data visit.
2. **Catat Gejala Harian:** isi skor gejala ESAS (0–10), tanda bahaya, checklist harian, cairan, berat badan, dan tidur lalu simpan.
3. **Riwayat & Grafik:** pantau tren gejala 7 hari atau semua waktu, lalu cetak/unduh **Laporan PDF** (`Laporan_Renaliva_...`).
4. **Jadwal & Hasil Visit:** pasien dan keluarga bisa melihat jadwal/hasil visit serta mengunduh PDF tanpa PIN; penambahan, pengeditan, dan penghapusan visit memerlukan **PIN Nakes**.
5. **Kontak & Panduan:** simpan kontak darurat keluarga/nakes dan gunakan kartu komunikasi serta panduan gejala saat dibutuhkan.

## 9. Catatan Keamanan PIN Fitur Visit
- Pasien dan keluarga **tetap bisa melihat** jadwal, hasil visit, dan **mengunduh PDF laporan** tanpa PIN.
- Pengisian, edit, tandai selesai, dan hapus data visit **terkunci oleh PIN Nakes** agar hanya nakes yang mengisi.
- *Catatan:* karena aplikasi memakai 1 akun pasien (sesuai scope prototipe), penguncian PIN berjalan di sisi aplikasi (*UI lock*). Untuk perlindungan tingkat produksi rumah sakit penuh terhadap modifikasi langsung di browser, gunakan akun/role Firebase terpisah untuk nakes atau backend server/Cloud Functions.

## 10. Troubleshooting Umum
| Masalah | Penyebab & Solusi |
|---|---|
| Status masih **Mode Pratinjau Lokal** | Website dibuka lewat `file://`, atau `DEFAULT_FIREBASE_CONFIG` masih berisi placeholder `GANTI_...`. Jalankan via `http://localhost` / Hosting dan masukkan `firebaseConfig` asli. |
| `auth/unauthorized-domain` | Domain belum terdaftar di **Authentication → Settings → Authorized domains**. Tambahkan `localhost` atau domain Hosting Anda. |
| `auth/operation-not-allowed` | Metode login **Email/Password** atau **Google** belum diaktifkan di **Authentication → Sign-in method**. |
| `permission-denied` / gagal simpan ke Firestore | Rules di Firestore belum dipublish. Salin isi [`firestore.rules`](./firestore.rules) ke tab **Rules** lalu klik **Publish**. |
