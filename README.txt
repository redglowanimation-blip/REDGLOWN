BENG BONG SHIP - APK PROJECT

OPTION A (no Android Studio, free): build on GitHub
1. Create a free GitHub account and a new repository.
2. Upload ALL files of this folder (including the hidden .github folder).
3. Open the "Actions" tab -> "Build APK" -> "Run workflow".
4. When it finishes (about 5-10 min), open the run and download the artifact "BengBongShip-APK".
5. Unzip it, copy app-debug.apk to your phone and install it (allow "install unknown apps").

OPTION B (on your computer, needs Node.js 20 + Android Studio/JDK 17)
  npm install
  npx cap add android
  npx cap sync android
  cd android && ./gradlew assembleDebug
APK: android/app/build/outputs/apk/debug/app-debug.apk

For Google Play you need a signed AAB (./gradlew bundleRelease) and your own keystore.
