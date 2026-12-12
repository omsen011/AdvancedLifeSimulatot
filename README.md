# Advanced Life Simulator — Android project

An original, offline, ad-free life simulation game packaged as an Android WebView app.

## Open and build
1. Install Android Studio (Giraffe or newer).
2. Choose **Open** and select this `AdvancedLifeSimulatorAndroid` folder.
3. Allow Gradle sync and install the Android SDK Platform 35 if prompted.
4. Select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. Android Studio creates the debug APK at `app/build/outputs/apk/debug/app-debug.apk`.

## Features
- Offline gameplay; no ads, analytics, trackers, accounts, or in-app purchases.
- Save game automatically on the device using browser local storage.
- Indian rupee economy, career, education, relationships, property, vehicles, random events, ageing and life outcomes.
- Portrait orientation and Android back-button support.

Package: `com.om.lifesimulator`

## Build an APK using only an Android phone (GitHub Actions)

1. On your phone, open github.com in Chrome and sign in (create a free account if needed).
2. Create a new repository named `AdvancedLifeSimulator`. For the simplest setup, set it to **Public** and initialize it without a README, license, or .gitignore.
3. Open the new repository, choose **Add file → Upload files**, and upload the contents of this project ZIP (including the hidden `.github` folder and its workflow file). Commit the upload to the `main` branch.
4. Open the repository's **Actions** tab. Select **Build Android APK**. If prompted, enable workflows. The build should start automatically after the commit; otherwise choose **Run workflow → Run workflow**.
5. Wait for the workflow to finish with a green check. Open the successful run, scroll to **Artifacts**, and download `Life-Simulator-debug-APK`.
6. Extract the downloaded artifact ZIP and tap `app-debug.apk` to install. Android may ask you to allow Chrome or your file manager to install unknown apps.

The workflow builds a debug APK. It does not publish the app to Google Play. The app itself has no ad SDK or advertising code and does not request Internet permission.
