# RJA Net Aktivasi — Proyek Android WebView APK

Proyek ini dibuat untuk membungkus **https://rjanet.my.id/activation/** menjadi aplikasi Android (`.apk`).

## Cara 1: Build APK Otomatis di Cloud (Tanpa Android Studio)
1. Buat repositori baru di **GitHub**.
2. Ekstrak file ZIP ini dan upload semua isinya ke repositori tersebut.
3. Buka tab **Actions** pada repositori GitHub Anda.
4. Klik **Build Android APK** → **Run workflow** (atau otomatis berjalan saat push).
5. Setelah selesai (~2 menit), unduh file **`id.my.rjanet.activation-v1.0.0-debug-apk`** di bagian **Artifacts**, ekstrak, lalu instal file `.apk` di HP Android Anda.

## Cara 2: Build APK di PC dengan Android Studio
1. Ekstrak file ZIP ini.
2. Buka **Android Studio** → **Open** → pilih folder proyek ini.
3. Tunggu Gradle sync selesai.
4. Pilih menu **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. File APK siap pasang berada di `app/build/outputs/apk/debug/app-debug.apk`.

## Spesifikasi Konfigurasi
- **Target URL**: `https://rjanet.my.id/activation/`
- **Package Name**: `id.my.rjanet.activation`
- **Versi**: `1.0.0` (Code: 1)
- **Minimum Android**: Android 7.0 (API 24) — Target Android 15 (API 35)
