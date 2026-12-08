# Velvet Cafe Grill Admin — Android app

A simple Android app that opens the Velvet Cafe Grill admin panel
(https://velvet-cafe-grill-v3.vercel.app/admin.html) in a WebView.

- App name: **Velvet Cafe Grill Admin**
- Package: `com.velvetcafe.admin`
- The admin panel itself stays on the website — admin updates need no new APK.
- The admin PIN is **not** stored in the app; the owner types PIN 1234 in the page.

## Features

- WebView with JavaScript + DOM storage enabled
- File upload works through the system file picker (for menu photos)
- Android back button goes back in WebView history; exits only at the top
- Velvet-themed icon (red V on black) + loading screen; offline error screen with retry

## Build (Codemagic cloud only — local Gradle builds do not work on this VM)

1. Push this repo to GitHub: `sheen6869/velvet-cafe-admin-app`
2. In Codemagic (signed in as sheen6869): Add application → pick the repo →
   workflow `velvet-admin-android-debug` → Start build
3. Download `app-arm64-v8a-debug.apk` from the build artifacts

## Install on the phone (any Android)

1. Copy `app-arm64-v8a-debug.apk` to the phone (or download the link on the phone)
2. Tap the APK file → allow "Install from this source" if asked
3. Open **Velvet Cafe Grill Admin** → enter the admin PIN on the login screen
