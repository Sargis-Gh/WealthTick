# Phase 6 — Monetization & Polish

**Duration:** 1–2 weeks  
**Branch:** `phase/6-monetization`  
**Depends on:** Phase 5 complete ✓

---

## Goals

By the end of Phase 6, the app must:

- Have Google AdMob banners and interstitials integrated
- Have a Pro subscription tier that removes ads and unlocks premium features
- Have 3 UI themes (default dark, light, AMOLED)
- Pass performance profiling (60fps everywhere)
- Pass accessibility review
- Be ready for App Store and Google Play submission

---

## Claude Prompt to Use

> "Implement Phase 6 of WealthTick — Monetization and Polish. Integrate Google AdMob with banner ads on the tracker screen and interstitials between major actions. Build a Pro subscription using in_app_purchase package with monthly and annual plans. Add 3 UI themes. Do a full performance and accessibility pass. Prepare the app for App Store and Play Store submission."

---

## Feature 1 — Google AdMob

### Setup

```yaml
google_mobile_ads: ^5.0.0
```

Register the app in AdMob console and get:
- Android App ID
- iOS App ID

Add to `AndroidManifest.xml`:
```xml
<meta-data
  android:name="com.google.android.gms.ads.APPLICATION_ID"
  android:value="ca-app-pub-XXXXXXXXXXXXXXXX~YYYYYYYYYY"/>
```

Add to `ios/Runner/Info.plist`:
```xml
<key>GADApplicationIdentifier</key>
<string>ca-app-pub-XXXXXXXXXXXXXXXX~YYYYYYYYYY</string>
```

### Ad placements

**Banner ad — Tracker screen only:**
- 320×50 banner at the bottom of the transaction list
- Does NOT show on the Ticker screen (hero screen must be clean)
- Wrapped in a `AdBannerWidget` that checks `isPro` before showing

**Interstitial ad — Between actions:**
- Show after the user adds their 3rd transaction in a session
- Show when the user taps "Share" for the 3rd time in a day
- Maximum 1 interstitial per 5 minutes (use `AdThrottleService`)
- Never interrupt Work Mode

### Ad service

**`lib/services/ads/ad_service.dart`**

```dart
class AdService {
  BannerAd? _bannerAd;
  InterstitialAd? _interstitialAd;

  Future<void> loadBannerAd() async { ... }
  Future<void> loadInterstitialAd() async { ... }
  void showInterstitialIfReady() { ... }
  void dispose() { ... }
}
```

### Ad provider

```dart
final adServiceProvider = Provider((ref) {
  final isPro = ref.watch(isProProvider);
  if (isPro) return null;   // No ads for Pro users
  return AdService();
});
```

### Ad banner widget

**`lib/widgets/common/ad_banner_widget.dart`**

```dart
class AdBannerWidget extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final isPro = ref.watch(isProProvider);
    if (isPro) return const SizedBox.shrink();
    // Show banner ad
  }
}
```

### Firebase Remote Config for ads

Use Remote Config to control ad frequency without app updates:
```
Keys:
  interstitial_min_interval_minutes: 5
  banner_enabled: true
  interstitial_enabled: true
```

---

## Feature 2 — Pro Subscription

### Plans

| Plan | Price | Billing |
|---|---|---|
| Pro Monthly | $2.99/month | Monthly |
| Pro Annual | $19.99/year | Annual (saves 44%) |

### Features unlocked by Pro

- Remove all ads
- 3 premium themes (AMOLED, Neon, Minimal White)
- Unlimited goals (free tier: max 3)
- Unlimited passive income sources (free tier: max 2)
- Export transactions as CSV
- Custom notification messages
- Priority support badge in settings

### Implementation

```yaml
in_app_purchase: ^3.2.0
```

**`lib/services/subscription/subscription_service.dart`**

```dart
class SubscriptionService {
  // Product IDs (must match App Store Connect + Play Console)
  static const kMonthlyProductId = 'com.yourcompany.wealthtick.pro_monthly';
  static const kAnnualProductId  = 'com.yourcompany.wealthtick.pro_annual';

  Stream<List<PurchaseDetails>> get purchaseStream => InAppPurchase.instance.purchaseStream;

  Future<List<ProductDetails>> fetchProducts() async { ... }
  Future<void> buyMonthly() async { ... }
  Future<void> buyAnnual() async { ... }
  Future<void> restorePurchases() async { ... }

  // Verify receipt with Firebase backend (Cloud Function)
  Future<bool> verifyReceipt(PurchaseDetails purchase) async { ... }
}
```

### Paywall screen

**`lib/features/settings/paywall_screen.dart`**

```
━━━━━━━━━━━━━━━━━━━━━━━━
  WealthTick Pro ✨
━━━━━━━━━━━━━━━━━━━━━━━━

  ✓ Remove all ads
  ✓ Premium themes
  ✓ Unlimited goals
  ✓ Unlimited passive sources
  ✓ Export to CSV
  ✓ Custom notifications

  ╔══════════════════════╗
  ║  Annual  $19.99/yr   ║  ← highlighted (best value)
  ║  Save 44% vs monthly ║
  ╚══════════════════════╝
  ┌──────────────────────┐
  │  Monthly  $2.99/mo   │
  └──────────────────────┘

  [Start Pro]
  Restore previous purchase

━━━━━━━━━━━━━━━━━━━━━━━━
```

### Pro status verification

Store `isPro: true` in Firestore after successful purchase verification. Also cache locally in `shared_preferences` so it survives without internet.

Check Pro status on every app launch by validating with Firebase.

### Firebase Cloud Function for receipt verification

Create a simple Cloud Function that:
1. Receives the purchase receipt
2. Verifies with Apple/Google servers
3. Updates Firestore `users/{uid}/profile.isPro = true`
4. Returns success/failure

```javascript
// functions/src/verifyPurchase.ts
exports.verifyPurchase = functions.https.onCall(async (data, context) => {
  // Verify with store API
  // Update Firestore
});
```

---

## Feature 3 — Themes

### Theme system

**`lib/core/theme/app_theme.dart`** — extend to support 3 themes:

| Theme | Description | Background | Accent |
|---|---|---|---|
| Dark (default) | Deep dark, gold accent | `#0F0F1A` | `#FFB547` |
| AMOLED | True black for OLED screens | `#000000` | `#FFB547` |
| Light | Clean white, purple accent | `#FFFFFF` | `#6C47FF` |

**Premium themes** (Pro only):
| Theme | Description | Background | Accent |
|---|---|---|---|
| Neon | Dark with neon green accents | `#0A0A0A` | `#00FF88` |
| Minimal | Ultra-minimal light | `#F5F5F5` | `#333333` |

### Theme provider

```dart
enum AppTheme { dark, amoled, light, neon, minimal }

final themeProvider = StateNotifierProvider<ThemeNotifier, AppTheme>((ref) {
  return ThemeNotifier();
});
```

Save selected theme to `shared_preferences`.

### Theme selector in settings

A horizontal scroll row of 3 (or 5 for Pro) theme preview cards. Tap to apply immediately.

---

## Feature 4 — CSV Export (Pro)

**`lib/features/tracker/export_service.dart`**

```dart
class ExportService {
  Future<void> exportTransactionsAsCsv({
    required List<WealthTransaction> transactions,
    required String currency,
  }) async {
    // Generate CSV string
    // Save to temp file
    // Share with share_plus
  }
}
```

CSV format:
```
Date,Type,Category,Amount,Currency,Note
2025-05-01,income,salary,500000,AMD,Monthly salary
2025-05-02,expense,food,12000,AMD,Lunch
```

In Tracker screen: "Export CSV" option in the top-right menu (Pro users only, shown grayed with lock icon for free users).

---

## Performance Pass

### Targets

| Metric | Target |
|---|---|
| App launch time (cold) | < 2 seconds |
| Ticker screen render | 60fps sustained |
| Firestore query (transactions) | < 500ms |
| Share card generation | < 1 second |

### Checklist

- [ ] Run `flutter analyze` — zero warnings
- [ ] Run `flutter test` — all tests pass
- [ ] Profile with Flutter DevTools on a real mid-range Android device
- [ ] Check for `setState` calls inside build methods
- [ ] Verify `const` constructors on all static widgets
- [ ] Check for unnecessary `StreamBuilder` rebuilds
- [ ] Verify ticker Timer.periodic doesn't cause layout rebuilds for static elements
- [ ] Image caching for any user avatars or goal images
- [ ] Lazy-load transaction list (paginate, don't load all at once)

---

## Accessibility Pass

- [ ] All interactive elements have semantic labels
- [ ] Minimum tap target size 44×44px everywhere
- [ ] Color contrast ratio ≥ 4.5:1 for all text
- [ ] App works with system font size set to "Largest"
- [ ] Screen reader (TalkBack/VoiceOver) can navigate all screens
- [ ] No information conveyed by color alone
- [ ] Reduce motion: disable non-essential animations when system "reduce motion" is on

---

## App Store / Play Store Preparation

### App Store (iOS)

- [ ] App icon: 1024×1024px PNG (no alpha)
- [ ] Screenshots: 6.9" (1320×2868), 6.5" (1242×2688), 12.9" iPad (2048×2732)
- [ ] App description written (see below)
- [ ] Keywords list (max 100 chars): `finance,money,salary,tracker,budget,wealth,income`
- [ ] Privacy policy URL hosted
- [ ] App Store Connect: fill in age rating, encryption declaration
- [ ] In-App Purchase products created in App Store Connect

### Google Play

- [ ] App icon: 512×512px PNG
- [ ] Feature graphic: 1024×500px
- [ ] Screenshots: phone (16:9 or 9:16), tablet
- [ ] Short description (80 chars): "Watch your salary tick up in real time"
- [ ] Full description written
- [ ] Content rating questionnaire completed
- [ ] In-App Products created in Play Console
- [ ] Target API level ≥ 34 (Android 14)

### App Store description template

```
Watch your money grow — second by second.

WealthTick turns your salary into a live ticker that shows exactly how much you're earning right now. Per second. Per minute. Per hour.

FEATURES:
• Live earn counter that updates 10× per second
• See your rate in AMD, USD, EUR, and 5 more currencies
• Compare yourself to billionaires
• Track income and expenses
• Set goals and see how long until you can afford them
• Morning notification: "You earned X while you slept"
• Work mode: see what you earned during a work session
• Beautiful shareable cards for Instagram Stories

No bank connection required. Just set your salary and watch it grow.
```

---

## Final QA Checklist

Go through every screen on both iOS and Android:

- [ ] Ticker screen: counter updates smoothly, no jank
- [ ] Salary setup: saves correctly, calculates per-second accurately
- [ ] Auth: Google, Apple, Anonymous all work
- [ ] Tracker: add income, add expense, edit, delete — all sync
- [ ] Dashboard: charts render correctly with real data
- [ ] Compare: billionaire data shows, country detected correctly
- [ ] Work Mode: starts, runs, stops, share works
- [ ] Goals: add, progress updates, complete, celebrate
- [ ] Passive income: add sources, shows on ticker
- [ ] Milestones: unlock animation plays once
- [ ] Share card: generates, downloads, shares
- [ ] Morning notification: schedules, fires, opens app
- [ ] Ads: show on free tier, hidden on Pro
- [ ] Pro purchase: completes, unlocks features, persists
- [ ] Themes: all 3 (or 5) switch correctly
- [ ] Settings: all toggles and pickers save
- [ ] Sign out: clears state, shows auth screen
- [ ] Sign back in: restores all data from Firestore

---

## Launch Checklist

- [ ] All Phase 1–6 acceptance criteria met
- [ ] Crash rate < 0.1% (verify with Firebase Crashlytics)
- [ ] AdMob ads approved and serving
- [ ] In-app purchases approved by App Store and Play Store review
- [ ] Privacy policy and terms of service URLs live
- [ ] App submitted for review
- [ ] Marketing: share cards ready for Instagram launch post

---

## Congratulations

If you reach the end of Phase 6 with all checkboxes ticked, WealthTick is ready to launch. 🚀

The foundation is built for growth — Phase 7 could include family/team goals, widget support (iOS/Android home screen widget showing live ticker), Apple Watch app, and deeper analytics.
