# ClusterGo

A Flutter ride-pooling coordination app for people who leave from the same place, such as students on one campus. Users post a ride intent (pickup, destination, time, seats) and find others heading the same way. The app does not book rides or handle payments.

## Features

- Email registration and login with Firebase Authentication
- Ride intents stored in Firebase Realtime Database and streamed live to every client
- Profile data in Cloud Firestore, plus a REST profile service
- Push and local notifications (Firebase Cloud Messaging)
- State management with Provider

## Structure

| Folder | Content |
|---|---|
| `lib/models` | Ride intent, user profile, preferences |
| `lib/providers` | Auth, profile and rides state |
| `lib/services` | Firebase, auth, REST API, notifications |
| `lib/screens`, `lib/widgets` | User interface |

More detail: [Phase 2](PHASE-2-FEATURES.md) and [Phase 3](PHASE-3-ENHANCEMENTS.md).

## Setup

Firebase configuration is not included, so the project will not build until you add your own:

1. `flutter pub get`
2. Create a Firebase project with Authentication (email/password), Realtime Database and Firestore, each protected by security rules.
3. Run `flutterfire configure` to create `lib/firebase_options.dart` and the platform files.
4. Optional: set your own mock profile ID in `lib/services/api_service.dart`.
5. `flutter run`

## Context

University team project, Mobile Application Development (SWAPD 402), Zewail City of Science and Technology.
