# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**WealthTick** ("persecond") — a Flutter app showing users how much money they earn per second, with a live animated ticker, finance tracker, billionaire comparisons, goals, and gamification. Built for virality: every screen is designed to be shareable.

The Flutter project lives in `persecond/`. The root-level `PHASE_1.md`–`PHASE_6.md` are implementation prompts for Claude — each phase builds on the previous and must not be skipped.

## Commands

All commands run from `persecond/`:

```bash
flutter pub get                    # install dependencies
flutter run                        # run on connected device/emulator
flutter run -d chrome              # run on web
flutter build apk                  # build Android APK
flutter build ios                  # build iOS
flutter analyze                    # lint (must pass before each phase ships)
flutter test                       # run all tests
flutter test test/path/to_test.dart  # run a single test
dart run build_runner build        # codegen (Riverpod annotations, Hive adapters)
dart run build_runner watch        # watch mode for codegen
flutterfire configure --project=wealthtick-prod  # regenerate firebase_options.dart
```

## Architecture

Feature-first structure under `lib/features/`. Each feature owns its screen, provider, and service files. Shared code lives in `lib/core/`, `lib/models/`, `lib/services/`, and `lib/widgets/`.

**State management:** Riverpod with code generation (`riverpod_annotation` + `build_runner`). Providers live in `*_provider.dart` files within each feature.

**Navigation:** GoRouter with a `ShellRoute` for the persistent bottom nav (4 tabs: Ticker, Tracker, Dashboard, Compare). Router redirect logic: unauthenticated → `/auth`; authenticated but no salary → `/settings/salary-setup`; otherwise → `/home`.

**Core income engine:** Every salary type is converted to a per-second rate. The ticker updates every 100ms via `Timer.periodic`. See `README.md` for the math.

**Firebase stack:** Auth (Google, Apple, Anonymous) + Cloud Firestore (user-scoped data) + Remote Config + Analytics. Firestore security rules enforce `request.auth.uid == userId` for all user documents.

**Local storage:** Hive for offline cache. Initialized in `main()` before `runApp`.

**Currency:** Open Exchange Rates API (free tier) for live rates. Supported: AMD, USD, EUR, RUB, GBP, and more.

## Naming Conventions

- Feature directories: `snake_case` under `lib/features/`
- Classes: `PascalCase`
- Variables/methods: `camelCase`
- Constants: `kConstantName`
- Firestore collections: `camelCase`
- Git branches: `phase/1-foundation`, `phase/2-ticker`, etc.

## Theme

Dark-first. Primary color `#6C47FF` (deep purple), accent `#00D4AA` (teal), background `#0F0F1A`. Font: Google Fonts `Inter`. Both light and dark `ThemeData` defined in `lib/core/theme/app_theme.dart`.

## Development Phases

Implement phases in order using the corresponding phase files. Each file contains exact dependency versions, folder structure, acceptance criteria, and common pitfalls.

| Phase | File | Focus |
|---|---|---|
| 1 | `PHASE_1.md` | Firebase, Auth, GoRouter, folder structure, theme |
| 2 | `PHASE_2.md` | Live ticker, salary setup, multi-currency |
| 3 | `PHASE_3.md` | Income/expense CRUD, dashboard charts |
| 4 | `PHASE_4.md` | Share card, billionaire compare, work mode |
| 5 | `PHASE_5.md` | Milestones, goals, passive income, push notifications |
| 6 | `PHASE_6.md` | AdMob, Pro subscription, themes, performance |

## Firestore Data Model

```
users/{uid}/
  profile            — salaryType, salaryAmount, currency, country, isPro
  transactions/{id}  — type, amount, currency, category, note, date
  goals/{id}         — name, targetAmount, savedAmount, currency
  passive_sources/{id} — name, monthlyAmount, currency
  milestones/{id}    — type, unlockedAt
```
