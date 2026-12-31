# Update Renaliva dari Keperawatan.rar (31 Desember 2026)

Arsip `Keperawatan.rar` dari Bos berisi source Renaliva versi paliatif ginjal:
`Pendamping_Ginjal_Floating_Sidebar.html` (890 KB), `FIREBASE_SETUP.md`,
`firestore.rules`, `firebase.json`, `.firebaserc` (project lama `renaliva-2f61a`, kini diganti project baru `renaliva-3ec3f`),
dan 2 logo PNG.

## Yang digabungkan ke `index.html` (revisi BPSS, unsur lama tidak dihapus)

- **Panduan Gejala (6):** 12 topik materi Keperawatan ditambahkan persis dari
  arsip (gatal, batas cairan/garam/haus, mengantuk berlebihan, nafsu makan
  menurun, sedih/depresi, cemas/gelisah, rasa tidak nyaman menyeluruh, kram
  otot/kaki gelisah, sulit tidur, perawatan mulut/bibir kering, perawatan
  akses cuci darah, perawatan kulit/luka tekan). Total panduan 18 topik.
- **Kartu komunikasi:** 22 kartu (Tubuh, Perasaan, Batin/keluarga/keputusan),
  ketuk kartu pesan tampil besar.
- **Spiritual & Emosional (7):** cara menemani bicara, empat pertanyaan
  spiritual FICA, meninggalkan kenangan.
- **Visit (8):** jenis visit dari arsip (Kontrol Dokter, Cuci Darah/
  Hemodialisis, Home Visit, Kontrol CAPD, Lab/Ambil Obat), tanda vital
  (TD, nadi, RR, suhu, SpO2, BB), checklist persiapan visit; tampil di kartu
  visit dan ikut PDF. Tetap terkunci PIN Akses Nakes 4–8 karakter.
- **Bantuan (9):** daftar tanda gawat darurat materi Keperawatan, kontak
  unit hemodialisis/CAPD, IGD/RS terdekat, pemuka agama/pendamping rohani
  (melengkapi nakes + keluarga utama).
- **Preferensi Perawatan:** keputusan tentang cuci darah, pertanyaan untuk
  dokter, merencanakan lebih awal.
- **Edukasi & Referensi:** 10 referensi dari arsip (ESAS, KDIGO, RPA, FICA,
  WHO, Kepmenkes 812/2007, dll). Periksa kembali sitasi sebelum makalah.
- **Biodata:** berat kering/target BB dan batas cairan harian (bila relevan),
  tampil di ringkasan biodata dan PDF visit.

## Yang belum diterapkan

- **Firebase project baru `renaliva-3ec3f` (31 Desember 2026).** Project
  lama `renaliva-2f61a` bukan milik akun Bos, jadi dibuat ulang: Auth
  Email/Password + Google aktif, domain `renaliva.vercel.app` terdaftar
  sebagai authorized domain, Firestore database default di
  `asia-southeast2` mode production. **Akun pasien dari project lama
  tidak ikut pindah — daftar ulang.** Rules Firestore project baru masih
  deny-all bawaan production, jadi profil `users/{uid}` bisa ditolak
  sampai rules per-uid (file `keperawatan/firestore.rules`) dipasang
  terpisah; login/daftar tetap jalan dan biodata tersimpan lokal per akun.
  Model data BPSS tetap di localStorage per akun, belum disinkronkan ke
  skema entries/visits/kontak arsip.
- Logo ginjal dari arsip disertakan di folder `keperawatan/`, belum dipasang
  sebagai logo aplikasi karena revisi sekarang paliatif umum.
- Grafik tren riwayat dan catatan harian cairan/BB/tidur versi arsip belum
  digabungkan; ESAS + riwayat revisi tetap dipakai.
- Materi klinis bertanda "materi Keperawatan" disalin dari arsip Bos, bukan
  karangan baru, dan tetap perlu ditinjau tenaga kesehatan sebelum klinis.

Login email/kata sandi dan Masuk dengan Google aktif lewat Firebase Auth
project `renaliva-3ec3f`. Data pengkajian `index.html` masih tersimpan di
localStorage per perangkat/akun.
