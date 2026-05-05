# WealthTick — Project Introduction

> A Flutter app that shows you how much money you earn every second — and helps you track where it all goes.

---

## What is WealthTick?

WealthTick is a personal finance app inspired by those viral videos showing how fast billionaires earn money. But instead of watching *Elon's* counter tick up — you watch **your own**.

Users set their salary (monthly or daily), and the app calculates their real-time earn rate and displays it as a live animated ticker: per second, per minute, per hour, per day. Alongside the ticker, users get a simple finance tracker for income and expenses, gamified milestones, shareable earn cards, and a "compare yourself to billionaires" screen.

The app is built for virality — every screen is designed to be screenshot-worthy and shareable.

---

## Vision

**Short term:** A beautiful, satisfying app where people feel motivated by watching their own money counter tick up.

**Medium term:** A personal finance companion that helps people understand their money — how fast they earn it, where they spend it, and how close they are to their goals.

**Long term:** A platform with passive income tracking, team/family goals, and a Pro subscription tier.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Mobile framework | Flutter (iOS + Android) |
| Authentication | Firebase Auth (Google, Apple, Anonymous) |
| Database | Cloud Firestore |
| Remote configuration | Firebase Remote Config |
| Analytics | Firebase Analytics |
| Ads (Phase 4+) | Google AdMob |
| Currency rates | Open Exchange Rates API (free tier) |
| State management | Riverpod |
| Local storage | Hive (offline cache) |

---

## App Screens

| Screen | Purpose |
|---|---|
| **Ticker** | Hero screen — live earn counter in multiple time units |
| **Dashboard** | Net worth snapshot, monthly income vs expense chart |
| **Tracker** | Add/view income and expense transactions |
| **Compare** | Your earn rate vs billionaires and country averages |
| **Goals** | Set savings goals with live countdown |
| **Work Mode** | Session timer — see what you earned during a work session |
| **Settings** | Salary setup, currency, notifications, account |
| **Share Card** | Generate shareable Instagram-ready earn card |

---

## Key Features (all phases combined)

- Live animated earn ticker (per second / minute / hour / day)
- Multi-currency support with live exchange rates (AMD, USD, EUR, RUB, GBP, and more)
- Monthly or daily salary input — no bank connection needed
- Simple income & expense tracker with categories
- Billionaire comparison screen
- Country average salary comparison (auto-detected by locale)
- "Money while you slept" morning push notification
- Shareable earn card (Instagram Stories format, 9:16)
- Goals countdown ("afford a MacBook in 14 days")
- Work session mode — earn ticker for active work sessions
- Passive income layer (rent, dividends, freelance)
- Milestone badges (first $1/sec, first $1/min passive, etc.)
- Firebase Auth — Google Sign-In, Apple Sign-In, Anonymous guest mode
- Google AdMob integration (banner + interstitial)
- Pro subscription to remove ads and unlock themes

---

## Project File Structure (target)

```
wealthtick/
├── lib/
│   ├── main.dart
│   ├── app.dart
│   ├── core/
│   │   ├── constants/
│   │   ├── theme/
│   │   ├── utils/
│   │   └── extensions/
│   ├── features/
│   │   ├── auth/
│   │   ├── ticker/
│   │   ├── tracker/
│   │   ├── dashboard/
│   │   ├── compare/
│   │   ├── goals/
│   │   ├── work_mode/
│   │   ├── share_card/
│   │   ├── milestones/
│   │   └── settings/
│   ├── models/
│   ├── services/
│   │   ├── firebase/
│   │   ├── currency/
│   │   └── notifications/
│   └── widgets/
│       ├── common/
│       └── ticker/
├── android/
├── ios/
├── firebase.json
├── pubspec.yaml
└── README.md
```

---

## Firestore Data Model

```
users/
  {uid}/
    profile:
      salaryType: "monthly" | "daily" | "hourly"
      salaryAmount: 500000          // in base currency
      currency: "AMD"
      country: "AM"
      createdAt: timestamp
      isPro: false

    transactions/
      {txId}:
        type: "income" | "expense"
        amount: 50000
        currency: "AMD"
        category: "food" | "salary" | "transport" | ...
        note: "Lunch"
        date: timestamp

    goals/
      {goalId}:
        name: "MacBook Pro"
        targetAmount: 800000
        savedAmount: 120000
        currency: "AMD"
        createdAt: timestamp

    passive_sources/
      {sourceId}:
        name: "Apartment rent"
        monthlyAmount: 150000
        currency: "AMD"

    milestones/
      {milestoneId}:
        type: "per_second_1usd" | "per_minute_1usd" | ...
        unlockedAt: timestamp
```

---

## Income Engine (core math)

```dart
// Convert any salary type to per-second rate
double toPerSecond(double amount, String type) {
  switch (type) {
    case 'monthly': return amount / 30 / 24 / 3600;
    case 'daily':   return amount / 24 / 3600;
    case 'hourly':  return amount / 3600;
    default: return 0;
  }
}

// Ticker updates every 100ms via Timer.periodic
// elapsed seconds × perSecond = earned so far today
```

---

## Development Phases Overview

| Phase | Name | Duration (est.) | Goal |
|---|---|---|---|
| **Phase 1** | Foundation & Auth | 1–2 weeks | Project setup, Firebase, auth flow |
| **Phase 2** | Core Ticker | 1–2 weeks | Live earn counter, salary setup, multi-currency |
| **Phase 3** | Finance Tracker | 1–2 weeks | Income/expense CRUD, dashboard charts |
| **Phase 4** | Viral Features | 1–2 weeks | Share card, compare screen, work mode |
| **Phase 5** | Gamification | 1 week | Milestones, goals, passive income, notifications |
| **Phase 6** | Monetization & Polish | 1–2 weeks | AdMob, Pro tier, themes, performance |

---

## How to Use These Docs with Claude

Each phase file (`PHASE_1.md` → `PHASE_6.md`) is a self-contained implementation prompt for Claude. When starting a phase:

1. Open the phase file
2. Read the **Context** and **Goals** sections first
3. Paste the phase file content into Claude with: *"Implement this phase for the WealthTick Flutter app"*
4. Claude will generate all files, code, and configuration for that phase
5. Test and verify before moving to the next phase

Each phase builds on the previous one — do not skip phases.

---

## Naming Conventions

- Features: `snake_case` directories under `lib/features/`
- Classes: `PascalCase`
- Variables/methods: `camelCase`
- Constants: `SCREAMING_SNAKE_CASE` or `kConstantName`
- Firestore collections: `camelCase`
- Branch names: `phase/1-foundation`, `phase/2-ticker`, etc.

---

## Contact & Ownership

This document is the single source of truth for WealthTick development. Update it as the project evolves.
