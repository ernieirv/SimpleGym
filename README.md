<h1 align="center">SimpleGym</h1>
<p align="center">A personal workout diary for Android</p>
<p align="center">
  <img alt="Java 11" src="https://img.shields.io/badge/Java-11-E76F00?style=flat-square&amp;logo=openjdk&amp;logoColor=white">
  <img alt="Android 8.0+" src="https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=flat-square&amp;logo=android&amp;logoColor=white">
  <img alt="Room 2.8.4" src="https://img.shields.io/badge/Room-2.8.4-4285F4?style=flat-square">
  <img alt="Gradle 9.4.1" src="https://img.shields.io/badge/Gradle-9.4.1-02303A?style=flat-square&amp;logo=gradle&amp;logoColor=white">
</p>

## Overview

SimpleGym is a native Android application for recording workouts by date. A monthly calendar provides access to each day's training notes and highlights dates with saved entries. The diary is stored locally in a Room database.

## Features

- Monthly calendar with previous/next month navigation and swipe gestures.
- Create, view, edit and delete date-specific workout notes.
- Visual highlighting of days with saved workouts.
- Local persistence through Room (SQLite).
- Database operations performed on a background executor, with results delivered to the main thread.

## Architecture

```mermaid
flowchart TD
    A["MainActivity / CalendarHelper"] --> B["TrainingActivity"]
    A --> C["TrainingRepository"]
    B --> C
    C --> D["TrainingDAO"]
    D --> E["Room / SQLite"]
```

| Component | Responsibility |
| --- | --- |
| `MainActivity` | Calendar navigation and refreshing saved dates |
| `CalendarHelper` | Building calendar cells and opening a selected date |
| `TrainingActivity` | Editing and saving workout notes |
| `TrainingRepository` | Asynchronous data access and callbacks |
| `TrainingDAO` | Database queries and CRUD operations |
| `Training` / `AppDatabase` | Room entity and database configuration |

## Getting started

**Requirements:** Android Studio, Android SDK 36 (minor API level 1), JDK 21 for the Gradle toolchain, and a device or emulator running Android 8.0 (API 26) or later.

```bash
git clone https://github.com/ernieirv/SimpleGym.git
cd SimpleGym
```

1. Open the project in Android Studio.
2. Sync Gradle and install the SDK components requested by the IDE.
3. Select an emulator or connected Android device and run the `app` configuration.

To build a debug APK from a terminal with the Android SDK configured:

```bash
./gradlew assembleDebug
```

On Windows use `gradlew.bat assembleDebug`. The app uses XML layouts and AndroidX components; the source is compiled with Java 11 compatibility.

## Source layout

```
app/src/main/
├── java/com/example/simplegym/   # Activities, calendar, repository, Room
├── res/layout/                  # Calendar and note editor layouts
└── res/drawable/                # Calendar cells and UI styling
```
