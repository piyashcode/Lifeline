# Lifeline

Lifeline is a Bengali wellness checklist and notes app. It is a static website, an installable Progressive Web App, and an offline Android app that share the same app screen and logo.

## Web and PWA

Serve this repository over HTTPS (GitHub Pages is supported) and open `Lifeline.html`. The service worker caches the app shell for offline use. On supported browsers, use **ইনস্টল** or the browser's install option to add Lifeline to the home screen.

## Android APK

The Android project is in `android/`. It bundles `Lifeline.html` and the logo into the app during the build, so the APK works without a network connection. Build it with JDK 17, Android SDK 35, and Gradle 8.9:

```sh
gradle -p android assembleDebug
```

The APK is written to `android/app/build/outputs/apk/debug/app-debug.apk`. The **Build Android APK** GitHub Actions workflow also builds it on demand and publishes the APK as a downloadable workflow artifact.
