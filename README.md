# StreamHub - Android Video Streaming App

A modern Android video streaming application built with Kotlin and Jetpack Compose.

## Features

- Material 3 design with dark theme
- Home screen with video grid layout
- Continue Watching section
- Recommended videos section

## Tech Stack

- **Language**: Kotlin
- **UI Framework**: Jetpack Compose
- **Design System**: Material 3
- **Min SDK**: 29 (Android 10)
- **Target SDK**: 36 (Android 16)

## Building

```bash
./gradlew assembleDebug
```

The APK will be located at `app/build/outputs/apk/debug/app-debug.apk`

## Project Structure

```
app/
├── src/main/
│   ├── java/com/joshuagraham/streamhub/
│   │   ├── MainActivity.kt
│   │   └── ui/
│   │       ├── screen/
│   │       │   └── HomeScreen.kt
│   │       └── theme/
│   │           ├── Color.kt
│   │           ├── Theme.kt
│   │           └── Type.kt
│   └── res/
```

## License

Copyright 2025 Joshua Grahams
