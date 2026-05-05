# Phase 5 — Gamification & Goals

**Duration:** 1 week  
**Branch:** `phase/5-gamification`  
**Depends on:** Phase 4 complete ✓

---

## Goals

By the end of Phase 5, the app must:

- Show milestone badges when users hit earn-rate achievements
- Have a Goals system with live countdowns ("afford a MacBook in 14 days")
- Have a Passive Income layer with a separate counter
- Show goal-based contextual hints on the ticker screen
- Celebration animations when milestones are unlocked

---

## Claude Prompt to Use

> "Implement Phase 5 of WealthTick — Gamification and Goals. Build: (1) a milestone badge system that fires celebration animations when users hit earn-rate thresholds, (2) a goals system where users set a target amount and see a live countdown of how long until they can afford it, (3) a passive income layer with separate sources and its own per-second counter. Use Lottie for celebration animations and Riverpod for state."

---

## Feature 1 — Milestone System

### Milestone definitions

```dart
enum MilestoneType {
  firstDollarPerDay,       // earning > $1/day
  firstDollarPerHour,      // earning > $1/hour
  firstDollarPerMinute,    // earning > $1/min
  firstDollarPerSecond,    // earning > $1/sec
  firstPassiveDollarPerDay,
  firstPassiveDollarPerHour,
  firstPassiveDollarPerMinute,
  transactionsCount10,     // logged 10 transactions
  transactionsCount50,
  transactionsCount100,
  streakDays7,             // 7-day login streak
  streakDays30,
  goalCompleted,           // first goal reached
}
```

### Milestone model

```dart
class Milestone {
  final MilestoneType type;
  final String title;
  final String description;
  final String emoji;
  final bool isUnlocked;
  final DateTime? unlockedAt;
}
```

### Milestone check logic

**`lib/features/milestones/milestone_service.dart`**

On every app launch and when salary changes:
- Compare current `perSecond` rate against milestone thresholds
- If a new milestone is met and not yet unlocked → fire unlock event
- Save to Firestore `users/{uid}/milestones/{milestoneType}`

On transaction count milestones: check after each transaction save.

### Celebration animation

When a milestone is unlocked, show a full-screen overlay:

1. `lottie` confetti animation plays (use a free Lottie confetti JSON)
2. Badge card animates in from bottom with `flutter_animate`
3. Badge shows: large emoji, title, description, "Unlocked!" timestamp
4. "Share" button to share the achievement
5. Auto-dismisses after 4 seconds or on tap

**`lib/features/milestones/milestone_celebration_overlay.dart`**

Use a `GlobalKey<NavigatorState>` to show the overlay from anywhere (even from a background service check). Display as a full-screen dialog with `showGeneralDialog`.

### Milestones screen

**`lib/features/milestones/milestones_screen.dart`**

Accessible from Settings or a dedicated tab. Shows all milestones as a grid:
- Unlocked: full color, emoji, title, unlock date
- Locked: grayed out, emoji with lock icon, title, hint ("Earn $1/min to unlock")
- Progress bar for count-based milestones (e.g. "8/10 transactions logged")

---

## Feature 2 — Goals System

### Goal model

**`lib/models/goal.dart`**

```dart
class Goal {
  final String id;
  final String name;
  final double targetAmount;
  final double savedAmount;      // manually updated by user
  final String currency;
  final String? emoji;
  final String? imageUrl;        // optional product image
  final DateTime createdAt;
  final DateTime? completedAt;
  final bool isCompleted;
}
```

### Goals screen

**`lib/features/goals/goals_screen.dart`**

```
━━━━━━━━━━━━━━━━━━━━━━━━
  My Goals          [+]
━━━━━━━━━━━━━━━━━━━━━━━━

  🎯 MacBook Pro
  ━━━━━━━━━━━━━━━━━━━━━
  ֏ 400,000 / ֏ 800,000
  ████████░░░░░░░  50%
  At your rate: 14 days 3 hours

  🏠 Apartment deposit
  ━━━━━━━━━━━━━━━━━━━━━
  ֏ 500,000 / ֏ 5,000,000
  ██░░░░░░░░░░░░░  10%
  At your rate: 189 days

  ✅ New iPhone — Completed!
     May 1, 2025

━━━━━━━━━━━━━━━━━━━━━━━━
```

### Goal countdown logic

```dart
Duration timeToGoal(Goal goal, double perSecond) {
  final remaining = goal.targetAmount - goal.savedAmount;
  if (remaining <= 0) return Duration.zero;
  final seconds = remaining / perSecond;
  return Duration(seconds: seconds.round());
}

String formatTimeToGoal(Duration duration) {
  if (duration.inDays > 365) return '${(duration.inDays / 365).floor()} years';
  if (duration.inDays > 30)  return '${duration.inDays} days';
  if (duration.inDays > 0)   return '${duration.inDays} days ${duration.inHours % 24} hours';
  if (duration.inHours > 0)  return '${duration.inHours} hours ${duration.inMinutes % 60} min';
  return '${duration.inMinutes} minutes';
}
```

### Add Goal sheet

**`lib/features/goals/add_goal_sheet.dart`**

Fields:
- Goal name (text input)
- Emoji picker (grid of common emojis)
- Target amount (numeric input)
- Currency selector
- Already saved amount (optional, defaults to 0)

On save: write to Firestore `users/{uid}/goals/{uuid}`

### Goal on Ticker screen

Add a small "Goal widget" below the secondary cards on the ticker screen:

```
┌─────────────────────────────────┐
│ 🎯 MacBook Pro                  │
│ ████████░░░░░░░  50%  14 days   │
│                     [see all →] │
└─────────────────────────────────┘
```

Shows the user's most recently active (non-completed) goal. Tapping opens Goals screen.

### Goal completion

When `savedAmount >= targetAmount`:
- Mark goal as `isCompleted: true` with `completedAt: now`
- Fire the `goalCompleted` milestone (if first time)
- Show a celebration animation

---

## Feature 3 — Passive Income Layer

### What passive income means in this app

Money that isn't your primary salary — rental income, dividends, freelance retainer, etc. It gets its own separate per-second counter displayed below the main salary counter on the ticker screen.

### Passive source model

**`lib/models/passive_source.dart`**

```dart
class PassiveSource {
  final String id;
  final String name;
  final String type;         // 'rent' | 'dividend' | 'freelance' | 'other'
  final double monthlyAmount;
  final String currency;
  final bool isActive;
  final DateTime createdAt;
}
```

### Passive income screen

**`lib/features/settings/passive_income_screen.dart`**

Accessible from Settings:
```
━━━━━━━━━━━━━━━━━━━━━━━━
  Passive Income    [+]
━━━━━━━━━━━━━━━━━━━━━━━━

  Total: ֏ 0.0020/sec

  🏠 Apartment rent
      ֏ 150,000/month
      ֏ 0.0058/sec    [Edit] [Delete]

  📈 Dividend income
      ֏ 50,000/month
      ֏ 0.0019/sec    [Edit] [Delete]

━━━━━━━━━━━━━━━━━━━━━━━━
```

### Passive counter on Ticker screen

Add a second, smaller counter below the main one:

```
  Earned today (salary)
  ֏ 47,293.84

  + ֏ 8,412.00  passive income
```

Passive counter:
- Smaller font (24px vs 48px for main)
- Teal color (vs amber for salary)
- Same 100ms update cycle
- Tapping it opens the Passive Income settings screen

### Combined total view

Option for users to toggle between:
- "Split view" (salary + passive separate, default)
- "Combined view" (total of both)

Store preference in `shared_preferences`.

### Milestone check for passive

When total passive perSecond crosses thresholds, fire passive income milestones:
- `firstPassiveDollarPerDay` → "Your money is working while you sleep!"
- `firstPassiveDollarPerHour` → "You've unlocked true passive income!"
- `firstPassiveDollarPerMinute` → "You're building a passive income machine!"

---

## Login Streak Tracking

**`lib/services/firebase/streak_service.dart`**

On every app open:
1. Check Firestore `users/{uid}/profile.lastOpenDate`
2. If yesterday → increment `streakCount`
3. If today → no change
4. If more than yesterday → reset streak to 1
5. Update `lastOpenDate = today`, `streakCount`

Show streak on Dashboard:
```
🔥 7-day streak! Keep going.
```

Fire milestone at 7 and 30 days.

---

## Riverpod Providers Summary (Phase 5)

| Provider | Type | Purpose |
|---|---|---|
| `milestonesProvider` | StreamProvider | All user milestones from Firestore |
| `unlockedMilestonesProvider` | Provider | Filtered: only unlocked |
| `pendingMilestoneProvider` | Provider | Any newly unlocked milestone to celebrate |
| `goalsProvider` | StreamProvider | All user goals |
| `activeGoalProvider` | Provider | Most recent incomplete goal |
| `passiveSourcesProvider` | StreamProvider | All passive income sources |
| `passivePerSecondProvider` | Provider | Total passive income per second |
| `streakProvider` | FutureProvider | Current login streak count |

---

## Acceptance Criteria

### Milestones
- [ ] Milestone unlocks when perSecond crosses threshold
- [ ] Celebration animation plays on first unlock
- [ ] Milestone saved to Firestore, doesn't replay on next launch
- [ ] Milestones screen shows all locked/unlocked correctly
- [ ] Progress bars accurate for count-based milestones

### Goals
- [ ] Add goal saves to Firestore correctly
- [ ] Time-to-goal countdown calculates correctly
- [ ] Goal appears on ticker screen (most active goal)
- [ ] Goal completion triggers celebration
- [ ] Completed goals shown in "Completed" section

### Passive Income
- [ ] Add passive source saves correctly
- [ ] Passive counter shows on ticker screen
- [ ] Passive total per-second updates when sources change
- [ ] Split / combined view toggle works
- [ ] Passive milestones fire correctly

### Streaks
- [ ] Streak increments on consecutive daily opens
- [ ] Streak resets if a day is missed
- [ ] Streak displays on Dashboard
- [ ] 7-day and 30-day milestone fires correctly

---

## Next Phase

Once all acceptance criteria pass → proceed to **PHASE_6.md** (Monetization & Polish).
