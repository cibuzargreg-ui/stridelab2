# StrideLab Native Android App (Screen-Off GPS)

This is the native Android project for **StrideLab** with a real Android Foreground Location Service (`LocationForegroundService.kt`) and `PARTIAL_WAKE_LOCK` so GPS keeps tracking accurately in your pocket with the screen locked.

## Easiest Way to Get the APK (GitHub Actions — No Android Studio Needed)

1. Unzip `stridelab-android.zip`.
2. Create a new GitHub repository (public or private) and upload all files/folders from `stridelab-android/` (including the `.github` folder).
3. Open the repository's **Actions** tab on GitHub—the **Build StrideLab Android APK** workflow will run automatically (~2 minutes).
4. Once it turns green, tap the workflow run and download **StrideLab-APK** at the bottom.
5. Unzip and tap `app-debug.apk` on your Android phone to install (allow "Install unknown apps" if prompted).
6. When opening StrideLab for the first time, allow **Location (Allow all the time / Precise)** and **Notifications** so the foreground GPS service stays active with the screen off.

## Alternative: Build Locally in Android Studio

1. Open the unzipped `stridelab-android` folder in **Android Studio**.
2. Wait for Gradle sync to complete.
3. Plug in your Android phone (with USB Debugging enabled) and click **Run**, or choose **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
