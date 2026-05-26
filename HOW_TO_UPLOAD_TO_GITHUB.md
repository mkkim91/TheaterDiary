# Upload this project to GitHub and try it on Android

## Option A: Easiest if you use Git locally

1. Unzip this project.
2. Create an empty GitHub repository. Do **not** add a README, license, or `.gitignore` there because this project already includes them.
3. In a terminal from this project folder, run:

```bash
git init
git add .
git commit -m "Initial Theater Ledger Android MVP"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
git push -u origin main
```

4. Open the repo on GitHub.
5. Go to **Actions**.
6. Open **Android CI**.
7. The workflow should build a debug APK and upload it as an artifact named `theater-ledger-debug-apk`.

## Option B: GitHub web upload

1. Create an empty GitHub repository.
2. Unzip this project locally.
3. In GitHub, choose **Add file > Upload files**.
4. Drag the **contents** of this folder into the upload page. Do not upload the zip as a single file.
5. Commit the upload.
6. Go to **Actions** and run/check **Android CI**.

## Try the APK on your phone

After the GitHub Action finishes:

1. Open the completed workflow run.
2. Download the artifact named `theater-ledger-debug-apk`.
3. Unzip the artifact.
4. Install it with Android Debug Bridge:

```bash
adb install -r app-debug.apk
```

Your phone must have Developer Options and USB debugging enabled.

## Try it in Android Studio

1. Open this folder in Android Studio.
2. Let Gradle sync.
3. Pick an emulator or connected Android phone.
4. Press **Run**.

## Command line build

This repo is intentionally wrapperless so it can be uploaded cleanly without generated wrapper binaries. GitHub Actions installs Gradle automatically. Locally, use either a system Gradle install or generate a wrapper:

```bash
gradle wrapper --gradle-version 9.5.1
```

Then:

```bash
./gradlew :app:testDebugUnitTest
./gradlew :app:assembleDebug
```
