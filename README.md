# Downly 2.0 — Glass UI Edition

A lightweight Android starter app built with Kotlin and Jetpack Compose.

## What's new in V2
- iOS-inspired glassmorphism visual language: translucent surfaces, soft gradients, rounded cards and restrained accent glows.
- Dark / Light appearance toggle.
- Bottom navigation: Home, Downloads, Library.
- Share-to-app and open-link intents.
- Clipboard paste, Video / Audio mode, quality selector UI.
- Session download activity list.
- Android system document picker for media already accessible on the device.
- Direct HTTP(S) media-file download into `Downloads/Downly`.
- GitHub Actions workflow to produce debug and release APK artifacts.

## Compatibility
- Minimum Android: 8.0 (API 26).
- Kotlin + Jetpack Compose.
- JDK 17, Android Gradle Plugin 8.7.3.

## Important limitations
The downloader implementation currently supports direct media-file URLs (server response MIME type `video/*`, `audio/*`, or `application/octet-stream`). Social post URLs from Instagram, TikTok, YouTube, Facebook, X, Pinterest, Reddit, Vimeo, etc. are not automatically extracted by this starter. Each platform needs a compatible integration that is permitted by that platform's terms and technical access rules. The quality selector is currently a UI control only; actual selectable resolutions require a provider that reports available streams. No DRM, login wall, private-content or access-control bypass is included.

WhatsApp Status support is via Android's system picker for media the user has already saved or is otherwise authorized to access. Android's scoped-storage protections mean the app does not crawl WhatsApp's private folders.

## Build locally
Open the folder in Android Studio with JDK 17 and let Gradle sync. Then run:
```bash
gradle assembleDebug assembleRelease
```
The first build can also be performed by the GitHub Actions workflow.

## GitHub Actions
1. Push this folder to a GitHub repository on `main` or `master`.
2. Open Actions and run **Build Downly APK** (or push a commit).
3. Download the `Downly-APK` artifact from the completed run.
4. The release APK in this starter is unsigned. Configure signing secrets before distributing it as a production release.

## Output
`app/build/outputs/apk/debug/app-debug.apk`
`app/build/outputs/apk/release/app-release-unsigned.apk`
