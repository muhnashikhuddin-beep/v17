# Kalender Falak v91

Proyek Android *Kalender Falak* siap build otomatis melalui **GitHub Actions** (tanpa perlu install Android Studio).

## Pembaruan (v91)
- **Penyempurnaan Bahasa & Tampilan Normal:**
  - Menghapus banner notifikasi *Ba'da Ghurub* di atas kalender sehingga pergantian hari Hijriyah sejak Maghrib berjalan alami tanpa spanduk tambahan.
  - Merapikan seluruh kalimat antarmuka, label panel per halaman, notifikasi simpan/edit/hapus agenda, pencegahan jadwal bentrok, dan pengaturan Google Kalender agar ringkas dan nyaman dibaca.
- **Seluruh fitur v87–v90 tetap utuh:** Pergantian hari Hijriyah sejak Maghrib + agenda Malam/Siang, pencegahan jadwal bentrok, sinkronisasi Google Kalender 2 arah (Android Calendar Provider + Google Apps Script), isolasi panel kontrol per halaman, widget tunggal 3 gaya, dan audio Adzan Subuh bawaan.

## Cara Build APK di GitHub Actions
1. Hapus file `.zip` lama (jika ada) dan ekstrak/unggah seluruh isi **v91** ke repositori GitHub Anda.
2. Push ke branch `main` atau jalankan workflow **Build Kalender Falak APK** di tab **Actions**.
3. Unduh artefak **`Kalender-Falak-v91.apk`** setelah build selesai.
