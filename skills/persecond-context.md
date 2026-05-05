# Skill: PerSecond — Master Project Context

## App Identity
- **Name:** PerSecond (previously WealthTick in early docs)
- **Tagline:** "Watch your money grow in real time"
- **Package:** `com.yourcompany.persecond`
- **Flutter project folder:** `persecond/` inside the repo root

## Vision
Users set their salary. The app calculates their real-time earn rate and shows a live animated ticker — per second, per minute, per hour, per day. Designed for virality: every screen is screenshot-worthy and shareable.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Mobile framework | Flutter (iOS + Android) |
| State management | Riverpod (`flutter_riverpod` + `riverpod_annotation`) |
| Navigation | GoRouter (`ShellRoute` for persistent bottom nav) |
| Authentication | Firebase Auth — Google, Apple, Anonymous |
| Database | Cloud Firestore |
| Remote config | Firebase Remote Config |
| Analytics | Firebase Analytics |
| Ads | Google AdMob (Phase 4+) |
| Currency rates | Open Exchange Rates API (free tier) |
| Local storage | Hive (offline cache) |
| UI helpers | `flutter_animate`, `lottie`, `google_fonts` |
| Utils | `intl`, `uuid`, `shared_preferences` |

---

## Supported Currencies
AMD, USD, EUR, RUB, GBP, GEL, TRY, AED

---

## Color Palette

| Token | Hex | Usage |
|---|---|---|
| Primary | `#6C47FF` | Buttons, highlights, active states |
| Secondary / Income | `#00D4AA` | Income indicators, teal accents |
| Background Dark | `#0F0F1A` | App background |
| Card Dark | `#1A1A2E` | Card surfaces |
| Amber Accent | `#FFB547` | Milestones, goals, warm accents |
| Expense Red | `#FF4D6D` | Expense indicators |
| Background Light | `#FFFFFF` | Light theme background |

---

## App Screens

| Screen | Route | Purpose |
|---|---|---|
| Splash | `/splash` | 2-second logo fade, auth redirect |
| Auth | `/auth` | Google / Apple / Anonymous sign-in |
| Ticker | `/home` | Hero — live earn counter |
| Tracker | `/tracker` | Add/view income & expense transactions |
| Dashboard | `/dashboard` | Net worth snapshot, monthly chart |
| Compare | `/compare` | Earn rate vs billionaires & country averages |
| Goals | `/goals` | Savings goals with live countdown |
| Work Mode | `/work-mode` | Session timer — earn ticker for active sessions |
| Settings | `/settings` | Salary, currency, notifications, account |
| Share Card | `/share-card` | Generate shareable 9:16 earn card |
| Salary Setup | `/settings/salary-setup` | First-run salary configuration |

**Bottom nav tabs (persistent via ShellRoute):** Ticker · Tracker · Dashboard · Compare

---

## Feature Modules (under `lib/features/`)
`auth` · `ticker` · `tracker` · `dashboard` · `compare` · `goals` · `work_mode` · `share_card` · `milestones` · `settings`

---

## Income Engine (core math)

```dart
// Convert any salary type to a per-second earn rate
double toPerSecond(double amount, String type) {
  switch (type) {
    case 'monthly': return amount / 30 / 24 / 3600;
    case 'daily':   return amount / 24 / 3600;
    case 'hourly':  return amount / 3600;
    default: return 0;
  }
}

// Ticker updates every 100ms via Timer.periodic
// display value = elapsed seconds since session start × perSecond
```

---

## Firestore Data Model

```
users/
  {uid}/
    profile:
      salaryType:    "monthly" | "daily" | "hourly"
      salaryAmount:  500000          // in base currency units
      currency:      "AMD"
      country:       "AM"
      createdAt:     timestamp
      isPro:         false

    transactions/{txId}:
      type:      "income" | "expense"
      amount:    50000
      currency:  "AMD"
      category:  "food" | "salary" | "transport" | "health" | ...
      note:      "Lunch"
      date:      timestamp

    goals/{goalId}:
      name:          "MacBook Pro"
      targetAmount:  800000
      savedAmount:   120000
      currency:      "AMD"
      createdAt:     timestamp

    passive_sources/{sourceId}:
      name:           "Apartment rent"
      monthlyAmount:  150000
      currency:       "AMD"

    milestones/{milestoneId}:
      type:       "per_second_1usd" | "per_minute_1usd" | ...
      unlockedAt: timestamp
```

---

## Firestore Security Rules (template)

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
      match /transactions/{txId}  { allow read, write: if request.auth.uid == userId; }
      match /goals/{goalId}       { allow read, write: if request.auth.uid == userId; }
      match /passive_sources/{id} { allow read, write: if request.auth.uid == userId; }
      match /milestones/{id}      { allow read, write: if request.auth.uid == userId; }
    }
  }
}
```

---

## Project Folder Structure

```
persecond/lib/
  main.dart
  app.dart
  router.dart
  firebase_options.dart        # auto-generated, git-ignored
  core/
    constants/app_constants.dart
    theme/app_theme.dart · app_colors.dart
    utils/currency_formatter.dart · date_utils.dart
    extensions/num_extensions.dart · string_extensions.dart
  features/
    auth/         auth_screen.dart · auth_provider.dart · auth_service.dart
    ticker/
    tracker/
    dashboard/
    compare/
    goals/
    work_mode/
    share_card/
    milestones/
    settings/
  models/
    user_profile.dart · transaction.dart · goal.dart · passive_source.dart
  services/
    firebase/firestore_service.dart · auth_service.dart
    currency/currency_service.dart
    notifications/notification_service.dart
  widgets/
    common/   loading_overlay.dart · primary_button.dart · error_widget.dart
    ticker/
```

---

## Development Phases

| Phase | File | Focus |
|---|---|---|
| 1 | `PHASE_1.md` | Firebase, Auth, GoRouter, folder structure, theme |
| 2 | `PHASE_2.md` | Live ticker, salary setup, multi-currency |
| 3 | `PHASE_3.md` | Income/expense CRUD, dashboard charts |
| 4 | `PHASE_4.md` | Share card, billionaire compare, work mode |
| 5 | `PHASE_5.md` | Milestones, goals, passive income, push notifications |
| 6 | `PHASE_6.md` | AdMob, Pro subscription, themes, performance |
