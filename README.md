# GYMRAD

A beginner-friendly Android internet radio starter app using Kotlin, Jetpack Compose and Android Media3.

## Before building
1. Open `app/src/main/java/com/gymrad/app/RadioStation.kt`.
2. Replace each `https://YOUR-STREAM-URL-HERE/...` with your own direct, authorized HTTP(S) audio stream URL.
3. Keep stream URLs confidential if your provider requires it.

## Build using GitHub Actions (Chromebook-friendly)
1. Create a GitHub repository named `GYMRAD`.
2. Upload all files in this project to the repository root.
3. Open the repository's **Actions** tab.
4. Select **Build GYMRAD APK** and choose **Run workflow** (or push to `main`).
5. Open the completed workflow run.
6. Download the `GYMRAD-debug-apk` artifact.
7. Extract it and install `app-debug.apk` on your Android phone.

## Notes
- The three starter stations are placeholders until you enter real stream URLs.
- This is a debug APK for testing, not a Play Store release.
- The app needs an internet connection.
- Background playback uses Android Media3's MediaSessionService.
- Notification permission behavior varies by Android version. Android may ask for notification permission on first use.
- Some radio hosts use formats or redirects that may need extra configuration.
- For reliable 24/7 operation, your stream host must itself stay online and provide a continuous stream.
