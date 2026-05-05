# Phase 4 — Viral Features

**Duration:** 1–2 weeks  
**Branch:** `phase/4-viral`  
**Depends on:** Phase 3 complete ✓

---

## Goals

By the end of Phase 4, the app must:

- Generate a shareable "I earned $X today" card (Instagram Stories format)
- Show a "Compare yourself to billionaires" screen with real data
- Show country average salary comparison
- Have a Work Mode session timer
- Show "Money while you slept" morning notification

These are the features that make WealthTick go viral. Every one of them is designed to be screenshot-worthy and share-worthy.

---

## Claude Prompt to Use

> "Implement Phase 4 of WealthTick — the viral features. Build: (1) a shareable earn card that exports as an image in Instagram Stories 9:16 format, (2) a Compare screen showing the user's earn rate vs billionaires and country averages, (3) a Work Mode session timer, (4) a 'Money while you slept' morning push notification. Use Flutter's screenshot package for card export and share_plus for sharing."

---

## Feature 1 — Shareable Earn Card

### What it is

A beautifully designed card that says "I earned [amount] today" with the live ticker aesthetic. Exported as a PNG in 9:16 aspect ratio (1080×1920px) — perfect for Instagram Stories.

### Implementation

**`lib/features/share_card/share_card_screen.dart`**

Add `screenshot` and `share_plus` packages:
```yaml
screenshot: ^3.0.0
share_plus: ^10.0.0
```

The share card is a Flutter widget rendered off-screen using `ScreenshotController`, then saved as a PNG and passed to `Share.shareXFiles()`.

### Share card design

```
Background: dark gradient (#0F0F1A → #1A1A2E)

  [WealthTick logo — small, top center]

  "Today I earned"

  ╔══════════════════════╗
  ║  ֏ 47,293            ║   ← large, gold color
  ╚══════════════════════╝

  "That's ֏ 0.0058 every second"

  [date: May 5, 2025]

  ─────────────────────────
  "Track yours → WealthTick"
```

Design requirements:
- 1080×1920 pixel output
- Dark background with subtle grain texture (or solid dark)
- Gold/amber color for the main amount
- Clean, minimal — looks premium not cheap
- WealthTick branding at bottom (organic marketing)
- User can customize: choose from 3 card themes (dark gold, dark teal, dark purple)
- Amount can be: earned today / earned this week / earned this month

### Share flow

1. User taps "Share" button on ticker screen
2. `ShareCardScreen` opens as a modal
3. Shows preview of the card
4. Theme picker (3 options, horizontal scroll)
5. Time period picker (Today / This Week / This Month)
6. "Download" button — saves to photo library
7. "Share" button — opens system share sheet

### Save to gallery

```dart
// Use image_gallery_saver or photo_manager package
// Request permission first with permission_handler
await ImageGallerySaver.saveImage(pngBytes, name: "wealthtick_${date}.png");
```

---

## Feature 2 — Compare Screen

### What it is

A screen showing the user's earn rate alongside famous billionaires and the average person in their country. Highly motivating and shareable.

**`lib/features/compare/compare_screen.dart`**

### Billionaire data

Hardcode this data (it changes infrequently — update quarterly):

```dart
const List<BillionaireData> billionaires = [
  BillionaireData(
    name: 'Elon Musk',
    netWorth: 230000000000,        // $230B
    estimatedAnnualIncome: 11500000000,  // estimated
    emoji: '🚀',
  ),
  BillionaireData(
    name: 'Jeff Bezos',
    netWorth: 170000000000,
    estimatedAnnualIncome: 8500000000,
    emoji: '📦',
  ),
  BillionaireData(
    name: 'Bill Gates',
    netWorth: 130000000000,
    estimatedAnnualIncome: 6500000000,
    emoji: '💻',
  ),
  BillionaireData(
    name: 'Warren Buffett',
    netWorth: 130000000000,
    estimatedAnnualIncome: 6500000000,
    emoji: '📈',
  ),
  BillionaireData(
    name: 'Mark Zuckerberg',
    netWorth: 180000000000,
    estimatedAnnualIncome: 9000000000,
    emoji: '👓',
  ),
];
```

For each billionaire, calculate `perSecond = annualIncome / 365 / 24 / 3600`.

### Country average salary data

Hardcode averages for the top countries (update annually):

```dart
const Map<String, CountryData> countryAverages = {
  'AM': CountryData(country: 'Armenia', avgMonthlySalaryUSD: 450, flag: '🇦🇲'),
  'US': CountryData(country: 'United States', avgMonthlySalaryUSD: 5000, flag: '🇺🇸'),
  'RU': CountryData(country: 'Russia', avgMonthlySalaryUSD: 800, flag: '🇷🇺'),
  'DE': CountryData(country: 'Germany', avgMonthlySalaryUSD: 3800, flag: '🇩🇪'),
  'GB': CountryData(country: 'United Kingdom', avgMonthlySalaryUSD: 3500, flag: '🇬🇧'),
  'FR': CountryData(country: 'France', avgMonthlySalaryUSD: 3200, flag: '🇫🇷'),
  'TR': CountryData(country: 'Turkey', avgMonthlySalaryUSD: 600, flag: '🇹🇷'),
  'GE': CountryData(country: 'Georgia', avgMonthlySalaryUSD: 550, flag: '🇬🇪'),
  'AE': CountryData(country: 'UAE', avgMonthlySalaryUSD: 3000, flag: '🇦🇪'),
};
```

### Compare screen layout

```
━━━━━━━━━━━━━━━━━━━━━━━━
  How do you compare?
━━━━━━━━━━━━━━━━━━━━━━━━

  YOUR EARN RATE
  ╔══════════════════════╗
  ║  ֏ 0.0058 / second   ║
  ╚══════════════════════╝

  ── vs Billionaires ──────

  🚀 Elon Musk
      $364.89 / second
      He earns in 1 sec what you earn in 63,000 sec

  📦 Jeff Bezos
      $269.57 / second
      ...

  ── vs Average ───────────

  🇦🇲 Average Armenian
      ֏ 0.0174 / second
      You earn [X]% of the average

━━━━━━━━━━━━━━━━━━━━━━━━
```

Requirements:
- Billionaire rows show name, emoji, $/sec, and a relatable comparison phrase
- Auto-detect user's country from device locale for the "average" comparison
- "Share" button on each billionaire row generates a share card with that comparison
- Pull-to-refresh (data is static but gesture feels satisfying)

### Relatable comparison phrases

For billionaires, generate dynamic text:
```dart
String generateComparison(double userPerSec, double billionairePerSec) {
  final ratio = billionairePerSec / userPerSec;
  if (ratio > 100000) return 'While you read this sentence, he earned \$${...}';
  if (ratio > 10000)  return 'He earns in 1 minute what takes you ${ratio/60:.0f} hours';
  if (ratio > 1000)   return 'He earns in 1 hour what takes you ${ratio/24:.0f} days';
  // etc.
}
```

---

## Feature 3 — Work Mode

### What it is

User taps "Start Work" — a session timer starts and shows exactly how much they've earned during this specific work session. Tapping "Stop" shows a summary. Motivates productive work and makes the relationship between time and money visceral.

**`lib/features/work_mode/work_mode_screen.dart`**

### Work Mode UI

```
━━━━━━━━━━━━━━━━━━━━━━━━
  Work Session
━━━━━━━━━━━━━━━━━━━━━━━━

  Session time
  02:34:17

  Earned this session
  ╔══════════════════════╗
  ║  ֏ 5,208.33          ║
  ╚══════════════════════╝

  ֏ 0.0058 / second

  [⏹ Stop Session]

━━━━━━━━━━━━━━━━━━━━━━━━
```

### End session summary modal

When "Stop" is tapped:
```
Session Complete! 🎉

Duration:    2h 34m 17s
Earned:      ֏ 5,208.33
Avg rate:    ֏ 0.0058/sec

[Share This Session]  [Done]
```

### Work Mode provider

```dart
class WorkModeState {
  final bool isRunning;
  final DateTime? startTime;
  final Duration elapsed;
  final double earned;
}

class WorkModeNotifier extends Notifier<WorkModeState> {
  Timer? _timer;

  void startSession() {
    state = WorkModeState(isRunning: true, startTime: DateTime.now(), ...);
    _timer = Timer.periodic(Duration(milliseconds: 100), _tick);
  }

  void stopSession() {
    _timer?.cancel();
    // Return final session summary
  }
}
```

Work Mode is accessible:
- From a button on the Ticker screen
- From the bottom navigation as a floating action / dedicated tab

---

## Feature 4 — "Money While You Slept" Notification

### What it is

A morning push notification at 8:00 AM (user-configurable) that says:

> "☀️ Good morning! While you slept (8 hours), you earned ֏ 14,976. Today's rate: ֏ 0.0058/sec"

This is the #1 daily engagement driver. People love seeing how much they "earned" overnight.

### Implementation

Add packages:
```yaml
flutter_local_notifications: ^17.0.0
flutter_timezone: ^2.0.0
```

**`lib/services/notifications/notification_service.dart`**

```dart
class NotificationService {
  // Schedule daily notification at 8:00 AM local time
  Future<void> scheduleMorningNotification({
    required double perSecondRate,
    required String currency,
    required TimeOfDay notificationTime,
  }) async {
    // Calculate sleep earnings:
    // Assume 8 hours sleep = 28,800 seconds
    // Earned while sleeping = perSecond × 28800
    final sleepEarnings = perSecondRate * 28800;

    await _flnPlugin.zonedSchedule(
      notificationId: 1,
      title: '☀️ Good morning!',
      body: 'While you slept, you earned ${format(sleepEarnings, currency)}',
      scheduledDate: _nextMorningTime(notificationTime),
      // repeat daily
    );
  }
}
```

**Settings UI for notifications:**

In Settings screen, add:
- Toggle: "Morning notification" on/off
- Time picker: "Notify me at [8:00 AM ▾]"
- Preview: "You'll see: 'While you slept, you earned ֏ 14,976'"

Request notification permission on first enable with explanation dialog.

---

## Acceptance Criteria

### Share Card
- [ ] Card renders correctly at 1080×1920
- [ ] 3 themes available (dark gold, dark teal, dark purple)
- [ ] Time period selector works (Today / Week / Month)
- [ ] Download to gallery works (iOS and Android)
- [ ] System share sheet opens correctly
- [ ] WealthTick branding visible on card

### Compare Screen
- [ ] All 5 billionaires shown with correct $/sec rates
- [ ] User's earn rate displayed at top
- [ ] Country average auto-detected from locale
- [ ] Relatable comparison phrase generates correctly
- [ ] Country shown matches user's detected country

### Work Mode
- [ ] Timer starts and updates every 100ms
- [ ] Session earned amount calculates correctly
- [ ] Stop shows summary modal
- [ ] Share from summary works
- [ ] Timer pauses when app goes to background

### Morning Notification
- [ ] Notification schedules correctly for next morning
- [ ] Amount calculation correct (perSecond × 28800)
- [ ] Reschedules itself daily after firing
- [ ] Notification taps open the app to ticker screen
- [ ] Toggle on/off works in settings
- [ ] Time picker saves and applies correctly

---

## Next Phase

Once all acceptance criteria pass → proceed to **PHASE_5.md** (Gamification).
