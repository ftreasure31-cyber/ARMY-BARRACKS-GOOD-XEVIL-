# Army Barracks: Human vs Robot (APK build)

## Get the APK
1. Create a new GitHub repository (any name) and upload ALL files in this folder
   (keep the `.github/workflows/build.yml` path exactly as it is).
2. Open the repo's **Actions** tab. The "Build Android APK" workflow starts by itself
   after the upload. You can also click it and press **Run workflow**.
3. When it turns green (about 5-8 minutes), open the run and download
   **army-barracks-apk** from the **Artifacts** section.
4. Unzip it, copy `app-debug.apk` to your phone and install it
   (allow "install unknown apps" when asked).

## Updating the game
Replace `www/index.html` with the new version and commit. A new APK builds automatically.

## Icon
The app icon comes from `resources/android/res` (made from `resources/icon.png`). Replace those PNGs to change it.
