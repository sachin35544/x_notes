<p align="center">
  <img src="assets/readme/xnotes-hero.svg" width="100%" alt="X Notes by Sachin Kumawat — Flutter, Dart and SQLite" />
</p>

<p align="center"><strong>Notes, checklists and reminders. All in one place.</strong></p>

<p align="center">
  <strong>Android</strong> &nbsp;·&nbsp; <strong>Offline-first</strong> &nbsp;·&nbsp; <strong>v1.0.0</strong> &nbsp;·&nbsp;
  <a href="https://github.com/sachin35544/x_notes/releases"><img src="https://img.shields.io/github/downloads/sachin35544/x_notes/total?label=Release%20downloads&amp;style=flat-square&amp;color=d5a356" alt="GitHub release downloads" align="absmiddle" /></a>
</p>

<p align="center">
  <a href="https://github.com/sachin35544/x_notes/releases/latest/download/app-release.apk">
    <img src="assets/readme/download.svg" width="100%" alt="Download APK" />
  </a>
</p>

<p align="center">
  <a href="https://github.com/sachin35544/x_notes/releases">Releases</a> &nbsp;·&nbsp;
  <a href="#tech-stack">Tech stack</a> &nbsp;·&nbsp;
  <a href="#developer">Developer</a>
</p>

## About this app

**X Notes** is an Android note-taking app built with Flutter and SQLite. It helps users organize ideas, create checklists, attach images and schedule reminders. Notes are stored locally, so the core app works offline without accounts, a backend or cloud synchronization.

## Features

- **Note management** — create, edit, search, pin and delete notes.
- **Personal organization** — two-column masonry layout, custom colors and bulk actions.
- **Rich content** — bold, italic and underline formatting, interactive checklists and image attachments.
- **Reminders** — schedule local notifications with date and time selection, custom alert sound and a dedicated reminders screen.
- **Adaptive interface** — system light/dark theme, readable text contrast and zoomable image previews.

## Tech stack

| Area | Technology |
| :--- | :--- |
| Language | Dart |
| Framework | Flutter · Material Design |
| Local database | SQLite · sqflite |
| State management | StatefulWidget · setState |
| UI layout | flutter_staggered_grid_view |
| Notifications | flutter_local_notifications · timezone · flutter_timezone |
| Media | image_picker · InteractiveViewer |
| Android build | Gradle Kotlin DSL · Compile SDK 36 · Target SDK 35 |
| Dart SDK | ^3.8.1 |

## Engineering highlights

- Designed a typed note model and centralized SQLite helper for persistent CRUD operations and pinned-first sorting.
- Built custom formatting and checklist rendering, with checkbox changes saved directly to the database.
- Integrated timezone-aware reminder scheduling, Android exact alarms, notification permissions and boot receivers.
- Implemented bulk pinning, recoloring and deletion while preserving note metadata.
- Developed responsive masonry cards with adaptive text contrast and fullscreen image viewing.

## Architecture

```text
Flutter UI → Note model → DatabaseHelper → SQLite
    │
    └── NotificationService → Android local notifications
```

<details>
<summary><strong>Project structure</strong></summary>

```text
lib/
├── main.dart
├── model/
│   └── notes_model.dart
├── screen/
│   ├── splash_screen.dart
│   ├── home_screen.dart
│   ├── add_edit_screen.dart
│   ├── view_note_screen.dart
│   └── reminder_screen.dart
└── services/
    ├── database_helper.dart
    └── notification_service.dart
android/
assets/
```

</details>

## Installation

Download the Android APK from the button above when the GitHub release is published. Install it on your Android device and allow notification and alarm permissions if you want to use scheduled reminders.

## Developer

**Sachin Kumawat**

[Email](mailto:sachinkumawat.n@gmail.com) · [GitHub](https://github.com/sachin35544)
