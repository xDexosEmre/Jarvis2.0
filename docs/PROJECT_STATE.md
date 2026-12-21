# JARVIS 2.0 — Project State

## Imported baseline

- Source: `Jarvis-master` ZIP uploaded to this repository.
- Stack: Flutter/Dart application with native Android Kotlin integration.
- Dart source inventory: 78 files, approximately 28,779 lines.
- Existing core areas include AI provider integration, voice, observe-think-act automation, task history, skill memory, Telegram bridge, Android accessibility, and notification integration.

## Current change

- Telegram authorization is now fail-closed: no allow-list and no preconfigured owner means no chat can issue commands.
- Settings copy no longer advertises automatic pairing.
- See `SECURITY_BASELINE.md` for confirmed remaining risks.

## Build status

Not verified in this environment: Flutter/Dart SDK is unavailable. Do not mark the project buildable until `flutter pub get`, `flutter analyze`, `flutter test`, and an Android release build complete successfully.
