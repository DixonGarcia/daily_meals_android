# DailyMeals Android

Android app for [DailyMeals](https://github.com/DixonGarcia/daily_meals), built as a **Trusted Web Activity (TWA)** with [Bubblewrap](https://github.com/GoogleChromeLabs/bubblewrap).

The app opens the live DailyMeals Rails site full-screen, using Chrome's engine (no browser UI). Calendar, shopping list, and AI chat stay in Rails. When the Rails app is deployed, the phones get the change without a new APK.

> Status: **foundation only** — no Android project generated yet. Work is tracked in the Flow project **Daily Meals** (epic `[EPIC] App Android (TWA)`).

## Architecture Decisions

| Topic | Decision |
|---|---|
| Goal | One-tap access on both household phones: no browser, mic permission granted once, no repeated logins. |
| Stack | TWA via Bubblewrap (Gradle project generated from the web manifest). No native UI code in the MVP. |
| Package id | `com.dixongarcia.dailymeals` |
| Domain verification | Rails serves `/.well-known/assetlinks.json` (from ENV `TWA_PACKAGE_NAME` + `TWA_SHA256_FINGERPRINTS`) on its own HTTPS (sub)domain. |
| Entry point | `start_url: /?source=app`, which opens the Day View. Rails renders an "app mode" bottom tab bar (Calendario / Compras / Chat IA + ⚙️) when running standalone. |
| Shortcuts | Long-press launcher shortcuts: Chat IA, Despensa (voz), Compras. |
| Auth | Shared owner password; rolling ~1-year owner cookie (handled in Rails). |
| Distribution | Signed APK sideloaded on both phones, built by GitHub Actions on `v*` tags and published to GitHub Releases. Play Store optional later. |
| Push notifications | Phase 2: Web Push through TWA notification delegation (defrost reminders, today's meals). |

## Signing Key Policy

- The upload/signing keystore is **never committed** (`*.jks`, `*.keystore` are gitignored).
- CI reads it from GitHub Actions secrets: `ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD`.
- An offline backup lives in the owner's password manager. If the key is lost, installed apps can't be updated in place, and `assetlinks.json` must be updated with the new fingerprint.

## Roadmap

1. Rails: app-mode navigation, rolling session cookie, `assetlinks.json` endpoint.
2. This repo: Bubblewrap bootstrap (icons, splash, keystore), then a signed APK release workflow.
3. QA on both phones.
4. Phase 2: Web Push notifications.
