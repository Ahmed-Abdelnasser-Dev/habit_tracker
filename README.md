# Habit Tracker

A habit tracking app built as the capstone project for the **IBM Flutter specialization on Coursera**.

> The documented submission, with screenshots, user stories, and evidence, is in [IBM-Flutter-Project-Capstone](https://github.com/Ahmed-Abdelnasser-Dev/IBM-Flutter-Project-Capstone). This repo holds the app's source code.

## Features

- Login and registration screens, including a country picker
- Habit list with daily tracking
- Add habit screen
- Local persistence with `shared_preferences`
- Habit reminders with local notifications
- API integration over `http`
- Toast feedback for user actions

## Project Structure

```
lib/
├── main.dart
├── core/
│   └── country_list.dart
└── features/
    ├── auth/
    │   ├── login/
    │   └── register/
    └── habit_tracker/
        ├── habit_tracker_screen.dart
        └── add_habit_screen.dart
```

## Packages

| Package | Used for |
|---|---|
| shared_preferences | Saving habits and user data on the device |
| flutter_local_notifications | Habit reminders |
| http | API calls |
| fluttertoast | Toast messages |

## Getting Started

```bash
git clone https://github.com/Ahmed-Abdelnasser-Dev/habit_tracker.git
cd habit_tracker
flutter pub get
flutter run
```
