# Phase 2 — Core Ticker

**Duration:** 1–2 weeks  
**Branch:** `phase/2-ticker`  
**Depends on:** Phase 1 complete ✓

---

## Goals

By the end of Phase 2, the app must:

- Show a live animated earn counter updating every 100ms
- Display earnings in per second, per minute, per hour, and per day
- Let users set their salary (monthly, daily, or hourly input)
- Support at least 8 currencies with live exchange rates
- Show earnings in the user's selected currency
- Persist salary and currency settings to Firestore
- Have a polished, full-screen ticker UI that feels satisfying to watch

---

## Claude Prompt to Use

> "Implement Phase 2 of WealthTick — the Core Ticker screen. The ticker shows live earnings per second, per minute, per hour, and per day, updating every 100ms. User sets a monthly, daily, or hourly salary. Support multi-currency with live exchange rates from Open Exchange Rates API. The ticker screen is the hero of the app — make the animation smooth and satisfying. Use Riverpod for state. Salary and currency are saved to Firestore."

---

## The Income Engine

This is the mathematical core of the entire app. All other features derive from it.

### Core calculation

**`lib/core/utils/income_calculator.dart`**

```dart
class IncomeCalculator {
  /// Convert any salary type to per-second earn rate
  static double toPerSecond(double amount, String salaryType) {
    switch (salaryType) {
      case 'monthly': return amount / 30 / 24 / 3600;
      case 'daily':   return amount / 24 / 3600;
      case 'hourly':  return amount / 3600;
      default: return 0.0;
    }
  }

  /// Seconds elapsed since midnight (local time)
  static double secondsElapsedToday() {
    final now = DateTime.now();
    return (now.hour * 3600 + now.minute * 60 + now.second).toDouble()
           + now.millisecond / 1000;
  }

  /// How much the user has earned today so far
  static double earnedToday(double perSecond) {
    return perSecond * secondsElapsedToday();
  }
}
```

### Derived display values

From `perSecond`, derive:
- `perMinute = perSecond × 60`
- `perHour = perSecond × 3600`
- `perDay = perSecond × 86400`
- `perMonth = perSecond × 86400 × 30`
- `earnedToday = perSecond × secondsElapsedToday()`

---

## Multi-Currency

### Supported currencies (Phase 2)

| Code | Name | Symbol |
|---|---|---|
| AMD | Armenian Dram | ֏ |
| USD | US Dollar | $ |
| EUR | Euro | € |
| RUB | Russian Ruble | ₽ |
| GBP | British Pound | £ |
| GEL | Georgian Lari | ₾ |
| TRY | Turkish Lira | ₺ |
| AED | UAE Dirham | د.إ |

### Exchange rate service

**`lib/services/currency/currency_service.dart`**

Use [Open Exchange Rates](https://openexchangerates.org) free tier (1,000 requests/month).  
Endpoint: `https://openexchangerates.org/api/latest.json?app_id=YOUR_APP_ID&base=USD`

Implementation requirements:
- Fetch rates on app start and cache in Hive for 1 hour
- Fallback to cached rates if offline
- Convert: `targetAmount = usdAmount × rates[targetCurrency]`
- Store `APP_ID` in a `.env` file, load with `flutter_dotenv`

**`lib/services/currency/exchange_rate_provider.dart`** (Riverpod)

```dart
// Provider that returns Map<String, double> of rates vs USD
final exchangeRatesProvider = FutureProvider<Map<String, double>>(...);

// Provider for user's selected currency
final selectedCurrencyProvider = StateNotifierProvider<CurrencyNotifier, String>(...);
```

### Currency formatter

**`lib/core/utils/currency_formatter.dart`**

```dart
String formatAmount(double amount, String currencyCode) {
  // AMD: ֏ 125,430 (no decimals for large amounts)
  // USD: $1,234.56
  // EUR: €1,234.56
  // Use intl package NumberFormat
}

String formatPerSecond(double perSecond, String currencyCode) {
  // Always show 4–6 decimal places for per-second
  // e.g. ֏ 0.0058/sec
}
```

---

## Salary Setup Screen

**`lib/features/settings/salary_setup_screen.dart`**

This screen appears on first login AND is accessible from Settings.

UI elements:
- Title: "How much do you earn?"
- Salary type selector: 3 chips — Monthly / Daily / Hourly
- Large number input field (numeric keyboard)
- Currency dropdown (from supported list above)
- Live preview: "That's [X] per second" updates as user types
- "Save & Continue" button
- "Skip for now" text button (allows anonymous explore)

On save:
- Update Firestore `users/{uid}/profile` with `salaryType`, `salaryAmount`, `currency`
- Navigate to ticker screen

---

## Ticker Screen

**`lib/features/ticker/ticker_screen.dart`**

This is the hero screen. Design it to feel like a premium live financial dashboard.

### Layout (top to bottom)

```
━━━━━━━━━━━━━━━━━━━━━━━━
  "WealthTick"     [⚙️]
━━━━━━━━━━━━━━━━━━━━━━━━

  Earned today
  ╔══════════════════════╗
  ║  ֏ 47,293.8412       ║  ← Big hero number, animates every 100ms
  ╚══════════════════════╝

  ┌──────────┐ ┌──────────┐
  │ /second  │ │ /minute  │
  │ ֏ 0.0058 │ │ ֏ 0.348  │
  └──────────┘ └──────────┘
  ┌──────────┐ ┌──────────┐
  │ /hour    │ │ /day     │
  │ ֏ 20.83  │ │ ֏ 500    │
  └──────────┘ └──────────┘

  [📤 Share]   [▶ Work Mode]

  Currency: [AMD ▾]

━━━━━━━━━━━━━━━━━━━━━━━━
```

### Animation requirements

**Hero number (earned today):**
- Uses `Timer.periodic(Duration(milliseconds: 100), ...)` to update
- The digits animate using `flutter_animate` or a custom `AnimatedFlipCounter`
- Smooth number rolling — not jumpy
- Color: amber/gold `#FFB547`
- Font size: 48–56px, bold, monospace or tabular figures (use `fontFeatures: [FontFeature.tabularFigures()]`)

**Secondary cards (per sec / min / hour / day):**
- Update every second (not 100ms — they change less visibly)
- Subtle pulse animation when value updates
- Cards use dark card background `#1A1A2E`

**Currency change:**
- When user changes currency, numbers animate out and in

### Ticker provider

**`lib/features/ticker/ticker_provider.dart`**

```dart
// State class
class TickerState {
  final double earnedToday;
  final double perSecond;
  final double perMinute;
  final double perHour;
  final double perDay;
  final String currency;
  final bool isRunning;
}

// Notifier
class TickerNotifier extends AsyncNotifier<TickerState> {
  Timer? _timer;

  void start() {
    _timer = Timer.periodic(const Duration(milliseconds: 100), (_) {
      _update();
    });
  }

  void _update() {
    // Recalculate earnedToday from perSecond × elapsed seconds
    // Update state
  }

  void stop() => _timer?.cancel();
}
```

Start the timer when the screen mounts, cancel when it unmounts (use `ref.onDispose`).

### Background ticker

When the app goes to background, the timer should pause. When it returns to foreground, resume. Use `WidgetsBindingObserver` with `didChangeAppLifecycleState`.

---

## Currency Selector Widget

**`lib/widgets/ticker/currency_selector.dart`**

A compact pill/chip at the bottom of the ticker screen. Tapping opens a bottom sheet with the list of supported currencies. Each row shows: flag emoji, currency code, currency name.

On selection:
- Update `selectedCurrencyProvider`
- Save to Firestore `users/{uid}/profile.currency`
- Trigger conversion of all displayed amounts

---

## Settings Screen — Salary Section

**`lib/features/settings/settings_screen.dart`**

Add a "My Salary" section:
- Shows current salary and type
- Tap to open `SalarySetupScreen` in edit mode
- Shows calculated per-second rate in current currency

---

## Riverpod Providers Summary (Phase 2)

| Provider | Type | Purpose |
|---|---|---|
| `userProfileProvider` | StreamProvider | Current user Firestore profile |
| `salaryProvider` | Provider | Derived: salary amount + type from profile |
| `perSecondRateProvider` | Provider | Calculated $/sec after currency conversion |
| `exchangeRatesProvider` | FutureProvider | Live exchange rates map |
| `selectedCurrencyProvider` | StateNotifierProvider | User's active display currency |
| `tickerProvider` | AsyncNotifierProvider | Live ticker state, updates every 100ms |

---

## Performance Requirements

- Ticker must not cause jank (missed frames). The `Timer.periodic` callback must only update state — no heavy computation inside the timer.
- Pre-compute `perSecond` once when salary changes. The timer only multiplies elapsed time × pre-computed rate.
- Use `const` constructors everywhere possible in the ticker UI tree.
- Profile with Flutter DevTools before Phase 2 is complete — target 60fps on mid-range devices.

---

## Edge Cases to Handle

| Scenario | Behavior |
|---|---|
| No salary set | Show "Set your salary to start" prompt on ticker screen |
| Salary = 0 | Show all zeros, no animation |
| Exchange rate fetch fails | Use cached rates; show subtle "rates may be outdated" banner |
| App opened at midnight | earnedToday resets to 0 |
| User changes salary mid-day | Recalculate from current time with new rate |
| Very large salary (billionaire mode) | Handle number formatting without overflow |

---

## Acceptance Criteria

- [ ] Ticker updates every 100ms without jank
- [ ] All 4 time units display correctly (sec / min / hour / day)
- [ ] Salary setup screen saves to Firestore correctly
- [ ] Monthly → per-second math is accurate (verify manually)
- [ ] Currency selector shows all 8 currencies
- [ ] Exchange rates load and convert correctly
- [ ] Offline mode uses cached rates
- [ ] Hero number uses tabular/monospace figures (no layout shift)
- [ ] Background/foreground lifecycle handled correctly
- [ ] 60fps verified in Flutter DevTools

---

## Next Phase

Once all acceptance criteria pass → proceed to **PHASE_3.md** (Finance Tracker).
