# Messenger UI

A Flutter interface exercise inspired by a messaging inbox. It focuses on widget composition, horizontal story/avatar lists, and vertically scrolling conversation previews.

## Highlights

- A **Chat** screen with avatar-based content.
- Horizontal contact/story previews.
- A conversation list built from local sample data.
- A lightweight `Person` model and shared UI helpers.

The content is static demonstration data. This project does not send messages, authenticate users, or connect to a chat backend.

## Run locally

The Dart constraint in [pubspec.yaml](pubspec.yaml) is `>=2.17.6 <3.0.0`. Use a compatible Flutter/Dart SDK, or migrate the project before using Dart 3.

```bash
git clone https://github.com/omarsaidkamel/Massanger_UI.git
cd Massanger_UI
flutter pub get
flutter devices
flutter run
```

Select an emulator or connected device. The layout also has Flutter platform scaffolding for other targets, but those builds have not been verified here.

## Explore the UI

1. Open the app to view the inbox layout.
2. Scroll the horizontal avatar strip.
3. Scroll the conversation previews.
4. Inspect [lib/main.dart](lib/main.dart) to change a sample person or adjust row spacing.

Some avatar imagery is loaded from remote URLs, so displaying it may need an internet connection. The sample data remains local.

## Project map

| Path | Purpose |
| --- | --- |
| `lib/main.dart` | Entry point, sample people, inbox, and widget helpers |
| `assets/images/` | Bundled image assets |
| `pubspec.yaml` | Dependencies and asset declarations |

## Development notes

Run `flutter analyze` after setting up the SDK. No automated test suite or captured app screenshots are included. Runtime layout and builds have not been verified as part of this documentation update.

