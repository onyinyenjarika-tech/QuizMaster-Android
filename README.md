# QuizMaster Android project

This is an Android Studio project that wraps the existing QuizMaster quiz game in a native Android WebView shell. The game runs locally on the phone and keeps its current scores on that device.

## Important status

This package is **Android source code, not an APK**. An Android SDK/build environment is required to compile and sign an installable APK. This workspace does not have the Android SDK or Gradle installed, so it cannot honestly provide a tested APK here.

## Build an APK using Android Studio

1. On a Windows, Mac, or Linux computer, install the current stable Android Studio from the official Android developer website.
2. Extract this ZIP file.
3. In Android Studio choose **Open**, then select the extracted `QuizMaster-Android-Project` folder.
4. Allow Android Studio to install the suggested Android SDK and sync the Gradle project.
5. Connect an Android phone with USB debugging enabled, or create an emulator.
6. Choose **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
7. When the build completes, choose **locate**. The debug APK is normally at `app/build/outputs/apk/debug/app-debug.apk`.
8. For sharing outside development, create a signed release APK using **Build > Generate Signed Bundle / APK**. Keep the signing key private and backed up.

## Current features

- Five categories and 50 questions
- Ten-second question timer
- Scoring and answer feedback
- Local high score and top-five leaderboard
- Offline gameplay

## Not yet included

Online multiplayer, accounts, cloud leaderboard, friend invites, ads, analytics, admin question updates, privacy policy hosting, and Play Store release signing are not implemented. The current leaderboard is local to each phone, not global. These features require additional development and service configuration.

## Google Play preparation

For Google Play, generate a signed Android App Bundle (AAB), not just a debug APK. Complete Play Console developer registration, store listing, screenshots, content rating, data safety declarations, privacy policy, and required testing before release. Review current Play Console requirements before submitting.
