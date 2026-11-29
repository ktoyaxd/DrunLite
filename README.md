# DrunLite — Android (Kotlin + Jetpack Compose)

Native Android client for DrunLite. The application is written in Kotlin and Jetpack Compose and connects to the existing PocketBase backend.

## Build locally

Requirements:
- Android Studio with Android SDK 35
- JDK 17
- Gradle 8.9 or compatible

From the repository root:

```bash
gradle :app:assembleDebug
```

The debug APK is created at:

`app/build/outputs/apk/debug/app-debug.apk`

You can also open the repository root in Android Studio, sync Gradle, and run the `app` configuration.

## GitHub Actions

The workflow in `.github/workflows/build-apk.yml` builds the debug APK for pushes, pull requests, and manual runs. Open the repository's **Actions** tab, select **Build DrunLite APK**, and download the APK from the run's Artifacts section.

## Project layout

- `app/src/main/java/com/drun/lite/` — application entry point and Compose UI.
- `data/` — local cache and notification helpers.
- `model/` — data models.
- `network/` — PocketBase API client, authentication and realtime support.
- `ui/screens/` — login, chats/messages, profile, settings, data and hat screens.
- `ui/components/` — reusable UI components such as the image cropper.
- `ui/theme/` — Compose theme and colors.
- `util/` — shared utilities.
- `app/src/main/res/` — app icon, images, sound and Android resources.

## Backend and configuration

The app uses the DrunLite PocketBase API through the native client. Keep backend URLs, authentication behavior and collection rules consistent with the deployed service. Never commit real user credentials, access tokens, or private backend secrets.

## Notes

The repository's existing native application is the canonical Android implementation. This repository's Compose screens and data/network layers should be extended rather than replaced with an earlier prototype. The original web client remains the behavioral reference when matching UI and feature parity.
