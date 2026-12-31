Johor OPM GitHub Actions APK Starter
====================================

What is inside:
- www/index.html                -> Mobile-friendly OPM tracker UI
- www/manifest.json             -> PWA manifest
- www/sw.js                     -> Service worker for PWA/offline caching
- capacitor.config.ts           -> App ID: com.ranhill.johoropm
- AndroidManifest.reference.xml -> Reference permissions (INTERNET + FINE/COARSE LOCATION)
- .github/workflows/build-apk.yml -> Cloud workflow that compiles app-debug.apk

How to build your APK in GitHub (no Android Studio needed):
1. Create a new GitHub repository (public or private with Actions enabled).
2. Upload all files/folders from this ZIP into the repository root.
3. Open the Actions tab -> select "Build Johor OPM Android APK" -> click "Run workflow".
4. Once green, open the run -> download the "Johor-OPM-debug-apk" artifact (app-debug.apk).
5. Transfer app-debug.apk to your Android phone and install it.

Note on release signing:
The included workflow builds a debug APK for quick team testing. For Play Store
or signed release distribution, generate a keystore locally and sign with apksigner/jarsigner.
