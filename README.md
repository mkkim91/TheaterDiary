# Theater Ledger

**Theater Ledger** is an Android-only, offline-first theater diary. It is inspired by the personal logging use case of theater diary apps, but it is not a social network and does not use accounts, cloud sync, scraping, or copyrighted poster/program databases.

The MVP answers one core question:

> Was that seat and ticket price actually worth it for me?

## What it does now

- Logs performances you attended
- Tracks show title, venue, date, seat, ticket price, and purchase method
- Stores overall rating, seat rating, value rating, tags, and review notes
- Shows basic stats:
  - total shows logged
  - total spend
  - average ticket price
  - average rating
  - average value rating
  - favorite purchase method
  - best value show
- Stores everything locally in a Room/SQLite database
- Seeds a few sample entries on first launch so the UI is not empty

## What it intentionally does not do yet

- No accounts
- No social feed
- No network calls
- No Mezzanine branding, UI copying, or database cloning
- No poster/program art distribution
- No Broadway database scraping

## Tech stack

- Kotlin
- Jetpack Compose
- Material 3
- Room local database
- ViewModel + StateFlow
- JUnit unit tests
- Instrumented Room database test
- GitHub Actions CI that builds a debug APK artifact

## Project structure

```text
.
├── .github/workflows/
│   ├── android-ci.yml
│   └── android-instrumented-tests.yml
├── app/
│   ├── build.gradle.kts
│   └── src/
│       ├── main/
│       ├── test/
│       └── androidTest/
├── docs/
├── gradle/libs.versions.toml
├── HOW_TO_UPLOAD_TO_GITHUB.md
├── settings.gradle.kts
└── build.gradle.kts
```

## Run in Android Studio

1. Install Android Studio.
2. Open this project folder.
3. Let Gradle sync.
4. Make sure the Gradle JDK is JDK 17 or newer.
5. Select an emulator or Android phone.
6. Press **Run**.

## Build from terminal

This repo does not include a Gradle wrapper JAR. GitHub Actions installs Gradle automatically. Locally, either use a system Gradle install or generate a wrapper:

```bash
gradle wrapper --gradle-version 9.5.1
```

Then build:

```bash
./gradlew :app:assembleDebug
```

If you are using system Gradle without a wrapper:

```bash
gradle :app:assembleDebug
```

The APK will be created at:

```text
app/build/outputs/apk/debug/app-debug.apk
```

## Run tests

Local unit tests:

```bash
./gradlew :app:testDebugUnitTest
```

or:

```bash
gradle :app:testDebugUnitTest
```

Instrumented Android test on a connected emulator/device:

```bash
./gradlew :app:connectedDebugAndroidTest
```

or:

```bash
gradle :app:connectedDebugAndroidTest
```

## GitHub CI

The included workflow `.github/workflows/android-ci.yml` runs on push and pull requests. It:

1. Sets up JDK 17
2. Sets up the Android SDK
3. Installs Gradle 9.5.1
4. Runs local unit tests
5. Builds a debug APK
6. Uploads the APK as a GitHub Actions artifact

A second workflow, `.github/workflows/android-instrumented-tests.yml`, can be run manually from the GitHub Actions tab. It boots an emulator and runs the Room database instrumented test.

## Install the debug APK manually

After building locally:

```bash
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

After building on GitHub Actions:

1. Download the `theater-ledger-debug-apk` artifact.
2. Unzip it.
3. Install `app-debug.apk` with `adb install -r app-debug.apk`.

## Next feature backlog

1. Add edit flow for existing logs.
2. Add CSV export/import.
3. Add photo attachments for tickets, programs, and seat views.
4. Add charts for rating vs. price.
5. Add filters: Broadway, Off-Broadway, rush, lottery, full price, regret, rewatch-worthy.
6. Add yearly recap: total shows, total spend, best seats, best value, biggest regret.
7. Add optional encrypted backup file export.

## Product principle

This is not trying to become a full public theater database. The differentiator is private, offline, brutally honest personal value tracking: what you saw, where you sat, what you paid, and whether it was worth it.
