# Vivo Y16 Turbo Boost (Android Native Kotlin)

Proyek Android Native Kotlin lengkap untuk mengoptimalkan performa **Vivo Y16 RAM 4 GB (Android 12 / Funtouch OS 12)** tanpa root.

## Struktur Proyek
- `settings.gradle.kts`, `build.gradle.kts`, `gradle.properties`
- `gradlew`, `gradlew.bat`, `gradle/wrapper/gradle-wrapper.properties`, `gradle/wrapper/gradle-wrapper.jar` (Gradle 8.4 resmi)
- `app/build.gradle.kts` (Java 17 & Kotlin JVM target 17, `minSdk 26`, `targetSdk 34`, `compileSdk 34`)
- `app/src/main/AndroidManifest.xml`
- `app/src/main/java/com/vivoy16/turboboost/`
  - `MainActivity.kt`
  - `BoostManager.kt`
  - `TemperatureMonitor.kt`
  - `StorageManager.kt`
  - `BatteryMonitor.kt`
  - `BackgroundService.kt`
  - `BootReceiver.kt`
  - `SettingsManager.kt`
- `app/src/main/res/values/{strings,colors,themes}.xml`
- `app/src/main/res/layout/activity_main.xml`
- `.github/workflows/android.yml`

## Cara Membangun APK di GitHub Actions
1. Ekstrak `VivoY16TurboBoost-Android-Kotlin.zip`.
2. Buat repositori GitHub baru dan unggah seluruh **isi** folder `VivoY16TurboBoost/` ke branch `main` (pastikan `.github/workflows/android.yml` berada di root repositori).
3. Buka tab **Actions** → workflow **Android Build (Vivo Y16 Turbo Boost)** akan berjalan otomatis.
4. Setelah selesai, unduh artifact **VivoY16TurboBoost-debug-apk**, ekstrak, dan pasang `app-debug.apk` di Vivo Y16 Anda.

## Pengaturan Izin Vivo Funtouch OS 12
- **Mulai Otomatis (Autostart)**: Pengaturan → Aplikasi → Izin → Mulai otomatis → aktifkan Vivo Y16 Turbo Boost.
- **Baterai**: Pengaturan → Aplikasi → Vivo Y16 Turbo Boost → Baterai → Tidak dibatasi.
- **Notifikasi**: Izinkan agar status layanan latar belakang & peringatan suhu baterai tampil.
