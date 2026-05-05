# Skill: Phase Review Checklist — PerSecond

## How to Use

When invoked, read the current phase file (e.g. `PHASE_1.md`) in full, then work through every item in the **Acceptance Criteria** section. For each criterion, check the actual code and report one of three statuses:

- ✅ **PASS** — criterion is fully met
- ⚠️ **PARTIAL** — partially implemented, note what is missing
- ❌ **FAIL** — not implemented or broken, with a specific fix suggestion

Then produce a summary section and a prioritized fix list.

---

## Review Process (step by step)

### Step 1 — Read the phase file
Open the relevant `PHASE_N.md` from the repo root. Note the **Goals**, **Step-by-Step Tasks**, and **Acceptance Criteria** sections.

### Step 2 — Check folder structure
Verify that every file and directory listed in the phase's folder structure task exists in `persecond/lib/`.

### Step 3 — Check each acceptance criterion
For each bullet in the **Acceptance Criteria** section:
1. Identify what file(s) or behavior it requires.
2. Read the relevant source file(s).
3. Assign PASS / PARTIAL / FAIL.

### Step 4 — Run static checks (report required commands)
- `flutter analyze` — must report zero errors and zero warnings
- `flutter test` — must pass if test files exist for this phase

### Step 5 — Common Issues check
Cross-reference the **Common Issues** section of the phase file and verify those specific pitfalls are not present.

---

## Output Format

```
## Phase N Review — [Phase Name]

### Acceptance Criteria

| # | Criterion | Status | Notes |
|---|---|---|---|
| 1 | App builds on iOS and Android | ✅ PASS | |
| 2 | Splash screen fades in correctly | ⚠️ PARTIAL | Animation present but duration is 0ms |
| 3 | Google Sign-In works on Android | ❌ FAIL | SHA-1 not added to Firebase Console |
...

### Summary
- Total: X criteria
- ✅ Pass: N
- ⚠️ Partial: N
- ❌ Fail: N

### Prioritized Fix List
1. [CRITICAL] <what to fix and exactly where>
2. [HIGH] ...
3. [LOW] ...

### Next Step
[ ] Ready to proceed to Phase N+1  /  [x] Fix the N items above first.
```

---

## Phase-Specific Criteria Reference

### Phase 1 — Foundation & Auth
- App builds on iOS and Android without errors
- Splash screen shows and fades in correctly
- Google Sign-In works on Android
- Apple Sign-In works on iOS
- Anonymous login works on both platforms
- New user profile is created in Firestore on first sign-in
- Returning user loads existing profile
- Auth state persists across app restarts
- Bottom navigation shows 4 tabs
- GoRouter redirects unauthenticated users to `/auth`
- Dark theme applies correctly app-wide
- No lint errors (`flutter analyze`)

### Phase 2 — Core Ticker
- Ticker increments every 100ms correctly
- Per-second rate derived from salary is mathematically correct
- Monthly / daily / hourly salary types all compute correctly
- Currency selector shows all 8 supported currencies
- Live exchange rate is fetched and applied
- Ticker resets correctly at midnight
- Salary setup screen validates inputs
- Profile is updated in Firestore on salary save
- Ticker persists across app restarts (reads saved salary)

### Phase 3 — Finance Tracker
- Add income transaction: amount, category, note, date saved to Firestore
- Add expense transaction: same fields
- Transaction list streams in real time
- Monthly total income and expense computed correctly
- Dashboard chart shows current month data
- Delete transaction removes it from Firestore and list
- Categories display correct icons/colors

### Phase 4 — Viral Features
- Share card generates at 1080×1920 resolution
- Share card shows correct earn rate number
- Share card has 3 color themes (dark gold, dark teal, dark purple)
- Billionaire comparison data loads and displays
- Country average salary shown and auto-detected by locale
- Work mode timer starts, pauses, and stops correctly
- Work mode shows accumulated earnings for the session

### Phase 5 — Gamification
- Goals can be created with name, target amount, currency
- Goal progress updates when transactions are added
- Passive income sources are saved and summed
- Total passive income per second is added to ticker
- Milestones are checked after each salary update
- Milestone unlock triggers animation/notification
- "Money while you slept" push notification fires at configured time

### Phase 6 — Monetization & Polish
- AdMob banner shows on non-Pro accounts
- Interstitial ad triggers at correct interval
- Pro upgrade flow completes and sets `isPro: true` in Firestore
- Pro users see no ads
- Pro users have access to locked themes
- App loads in under 2 seconds on mid-range device
- No memory leaks in ticker `Timer.periodic`
- All lint warnings resolved
