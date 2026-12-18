# Skyline Hook – Android App Bundle (.aab)

Game files are in `www/` (three.js is bundled, so the app works offline).
App ID: `com.skylinehook.game` (change it in `capacitor.config.json` before publishing).

## Option A – build in the cloud (no Android Studio needed)
1. Create a free GitHub repo and upload everything in this folder (keep the `.github` folder).
2. Open the repo's **Actions** tab, choose **Build Android AAB**, click **Run workflow**.
3. When it finishes, download **skyline-hook-aab** from the run page. It contains `skyline-hook.aab`.

Without secrets the .aab is signed with a throwaway TEST key. For the Play Store, make your own key once:

    keytool -genkey -v -keystore release.jks -alias skyline -keyalg RSA -keysize 2048 -validity 10000
    base64 -w0 release.jks     # copy the output

Then add repo secrets `KEYSTORE_BASE64` (that output), `KEYSTORE_PASSWORD` and `KEY_ALIAS` (`skyline`),
and run the workflow again. Keep release.jks safe: you need the same key for every future update.

## Option B – build on your computer
Needs Node 20+, JDK 21 and Android Studio (or the Android SDK).

    npm install
    npx cap add android
    npx cap sync android
    cd android && ./gradlew bundleRelease

The unsigned bundle is at `android/app/build/outputs/bundle/release/app-release.aab`
(or open `android/` in Android Studio > Build > Generate Signed Bundle).
