# NexaStream Capacitor (Android APK)

## Cara Build APK Langsung dari HP (Tanpa PC via GitHub Actions)
1. Buat repository baru di GitHub, lalu upload seluruh isi zip ini (termasuk folder `.github/workflows/build-apk.yml`).
2. Buka tab **Actions** di repository GitHub kamu, pilih **Build NexaStream APK** → **Run workflow**.
3. Setelah selesai (~2 menit), download artifact **NexaStream-Debug-APK**, ekstrak, lalu install `app-debug.apk` di HP.

## Cara Build dari PC/Laptop
```bash
npm install
npx cap add android
cp android-patches/AndroidManifest.xml android/app/src/main/AndroidManifest.xml
cp android-patches/MainActivity.java android/app/src/main/java/com/nexastream/app/MainActivity.java
npx cap sync android
cd android && ./gradlew assembleDebug
```
