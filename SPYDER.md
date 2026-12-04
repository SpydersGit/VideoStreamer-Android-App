# StreamHub Android App - Spyder Notes

Android video streaming application scaffolded for Spyder.

## Build Configuration

- **Android Gradle Plugin**: 8.8.0
- **Kotlin**: 2.5.0
- **Compose BOM**: 2025.10.0
- **Gradle**: 8.8
- **compileSdk/targetSdk**: 36
- **minSdk**: 29

## Windows desktop app lives in a separate repo: https://github.com/SpydersGit/VideoStreamer-MS-WindowsDesktop-App

## Phase 1 Complete

Material Icons dependency fixed by using `Icons.Default.*` explicit references in HomeScreen.kt (Search, Person, PlayArrow). Both `assembleDebug` and `testDebugUnitTest` build successfully.
