# Yalla Carrom AI — Android prototype

A manual, floating carrom aiming guide for Android. It draws an adjustable direction line over other apps. It does **not** inspect game contents, automate taps, alter Yalla Ludo, or bypass anti-cheat systems. No anti-ban guarantee is possible.

## Requirements
- Android Studio with Android SDK
- JDK 17
- Android 6.0+ (minSdk 23); intended to run on Android 11

## Build locally
1. Open this folder in Android Studio.
2. Allow Gradle sync and install the requested Android SDK components.
3. Select **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
4. The debug APK is created at `app/build/outputs/apk/debug/app-debug.apk`.

## Build with GitHub Actions
1. Create an empty GitHub repository.
2. Upload the contents of this folder to the repository's `main` branch.
3. Open **Actions → Build Android APK → Run workflow** (or push to `main`).
4. Download the `YallaCarromAI-debug-apk` artifact from the completed workflow run. Extract it to get `app-debug.apk`.

## First launch
Open the app and tap **Enable floating guide**. Android will ask for permission to display over other apps. Grant it, return to the app, and enable the guide. Use the angle buttons to adjust the guide; use LINE to hide/show it; × closes it.

This is a prototype, not a verified competitive-game assistant. The overlay line is a manually adjusted guide and is not calibrated to the game board.
