# JARVIS 2.0 — Security Baseline

This document records source-verified findings from the imported `Jarvis-master` snapshot.

## Fixed in this baseline

- Telegram remote control no longer trusts the first chat that messages the bot.
- An empty Telegram allow-list now authorizes nobody; a previously configured owner ID remains accepted.
- Telegram settings UI now explains that an explicit trusted Chat ID is required.

## Confirmed risks still requiring implementation

1. **Secrets at rest:** `SettingsService` stores the AI API key (`ai_api_key`) and Telegram bot token (`telegram_token`) in `SharedPreferences`. These should move to platform-backed secure storage, with a migration that removes old plaintext entries only after a successful secure write.
2. **Cleartext network policy:** `AndroidManifest.xml` sets `android:usesCleartextTraffic="true"`. The project also contains local HTTP integrations (for example Ollama and smart-home endpoints), so this must be replaced with a narrowly scoped network security policy rather than blindly disabled.
3. **Broad Android privileges:** the manifest requests sensitive capabilities including accessibility, notification access, SMS, contacts, camera, all-files access, package visibility, and overlay. Each capability needs a feature-level justification, explicit onboarding, and runtime checks.
4. **LLM output boundary:** `TaskStep.tryParse` parses model-generated JSON and `TaskExecutor` drives device automation. Parsing must be followed by strict schema, parameter, target, and risk validation before any action is dispatched.
5. **Sensitive automation:** sending messages, changing account/device settings, file operations, and other externally visible actions need confirmation gates and an auditable action log.

## Verification limitations

- This environment does not have the Flutter or Dart SDK installed, so Flutter tests, analyzer, and APK builds were not run.
- No obvious API-key or Telegram-token pattern was found in the extracted source scan. This is not a substitute for a full secret scanner or repository-history scan.
