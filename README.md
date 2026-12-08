# Kalender Falak v90

Proyek Android *Kalender Falak* siap build otomatis melalui **GitHub Actions** (tanpa perlu install Android Studio).

## Pembaruan Utama (v90)
- **Anti-Tabrakan Agenda (Deteksi & Blokir Jadwal Bentrok):**
  - Memeriksa bentrok jadwal secara *real-time* saat menambah atau mengedit agenda (termasuk memvalidasi jam selesai > jam mulai).
  - Otomatis memblokir penyimpanan jika jam agenda bertabrakan, menampilkan daftar agenda yang bentrok, dan menyediakan tombol 1-ketuk **Geser ke Jam Kosong** terdekat.
  - Memberi lencana **`⚠ Bentrok`** pada daftar agenda dan titik indikator merah pada kotak tanggal jika ditemukan agenda bentrok (misalnya hasil tarik dari Google Kalender).
- **Sinkronisasi Google Kalender Dipercepat + Jalur Instan 1–3 Detik (GAS 2 Arah):**
  - **Perbaikan Cara 1 (Android Calendar Provider):** Menambahkan izin `READ_SYNC_SETTINGS` & `WRITE_SYNC_SETTINGS`, prioritas kalender dengan `SYNC_EVENTS = 1`, serta memanggil `ContentResolver.requestSync` (`SYNC_EXTRAS_MANUAL` + `SYNC_EXTRAS_EXPEDITED`) seketika setelah simpan, edit, hapus, atau tarik agenda.
  - **Tambahan Cara 2 (Google Apps Script 2 Arah Instan 1–3 Detik):** Tersedia kolom URL Web App GAS + tombol **Salin Kode GAS** siap pakai di menu **Google Kalender** maupun **Pengaturan → 4. Kalender** agar agenda langsung masuk ke server Google dalam 1–3 detik (berjalan di APK Android maupun HTML PC).
- **Semua fitur v87–v89 dipertahankan utuh:** Kalender Hijriyah berbasis Ghurub & agenda Malam/Siang, isolasi panel kontrol per halaman, widget tunggal 3 gaya, dan audio bawaan Adzan Subuh.

## Cara Build APK di GitHub Actions
1. Hapus file `.zip` lama (jika ada) dan ekstrak/unggah seluruh isi **v90** ke repositori GitHub Anda.
2. Push ke branch `main` atau jalankan workflow **Build Kalender Falak APK** di tab **Actions**.
3. Unduh artefak **`Kalender-Falak-v90.apk`** setelah build selesai.
