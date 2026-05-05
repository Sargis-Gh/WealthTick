# Phase 1 — Foundation & Authentication

**Duration:** 1–2 weeks  
**Branch:** `phase/1-foundation`  
**Depends on:** Nothing (starting point)

---

## Goals

By the end of Phase 1, the app must:

- Run on both iOS and Android
- Have a working Firebase project connected
- Support Google Sign-In, Apple Sign-In, and Anonymous (guest) login
- Show an onboarding/splash screen
- Route authenticated users to a placeholder home screen
- Route unauthenticated users to the auth screen
- Store basic user profile in Firestore on first login
- Have the full folder structure and theme set up

---

## Claude Prompt to Use

> "I am building a Flutter app called WealthTick. Set up the complete project foundation for Phase 1. The app needs Firebase Auth with Google Sign-In, Apple Sign-In, and Anonymous login. Use Riverpod for state management and GoRouter for navigation. Create the full folder structure, theme, splash screen, auth screen, and Firestore user profile creation on first login. See the data model and folder structure in the README."

---

## Step-by-Step Tasks

### 1.1 — Flutter project creation

```bash
flutter create wealthtick --org com.yourcompany --platforms ios,android
cd wealthtick
```

Remove default counter app content from `main.dart`.

### 1.2 — pubspec.yaml dependencies

Add all of these to `pubspec.yaml`:

```yaml
dependencies:
  flutter:
    sdk: flutter

  # Firebase
  firebase_core: ^3.0.0
  firebase_auth: ^5.0.0
  cloud_firestore: ^5.0.0
  firebase_analytics: ^11.0.0
  firebase_remote_config: ^5.0.0

  # Auth providers
  google_sign_in: ^6.2.0
  sign_in_with_apple: ^6.0.0

  # State management
  flutter_riverpod: ^2.5.0
  riverpod_annotation: ^2.3.0

  # Navigation
  go_router: ^14.0.0

  # Local storage / cache
  hive_flutter: ^1.1.0

  # UI
  flutter_animate: ^4.5.0
  lottie: ^3.1.0
  google_fonts: ^6.2.0

  # Utils
  intl: ^0.19.0
  uuid: ^4.4.0
  shared_preferences: ^2.2.0

dev_dependencies:
  flutter_test:
    sdk: flutter
  build_runner: ^2.4.0
  riverpod_generator: ^2.4.0
  flutter_lints: ^4.0.0
```

Run: `flutter pub get`

### 1.3 — Firebase setup

1. Create a new Firebase project at console.firebase.google.com
2. Name it `wealthtick-prod`
3. Install FlutterFire CLI:
   ```bash
   dart pub global activate flutterfire_cli
   flutterfire configure --project=wealthtick-prod
   ```
4. This generates `lib/firebase_options.dart` automatically
5. Enable in Firebase Console:
   - Authentication → Sign-in methods → Google ✓
   - Authentication → Sign-in methods → Apple ✓
   - Authentication → Sign-in methods → Anonymous ✓
   - Firestore Database → Create in production mode
6. Add SHA-1 and SHA-256 fingerprints to Android app in Firebase Console

### 1.4 — iOS setup (Apple Sign-In)

In `ios/Runner/Info.plist`, add:
```xml
<key>CFBundleURLTypes</key>
<array>
  <dict>
    <key>CFBundleURLSchemes</key>
    <array>
      <string>com.googleusercontent.apps.YOUR_CLIENT_ID</string>
    </array>
  </dict>
</array>
```

In Xcode: Signing & Capabilities → add **Sign In with Apple** capability.

### 1.5 — Folder structure

Create these empty directories and placeholder files:

```
lib/
  core/
    constants/
      app_constants.dart      # app name, version, colors
    theme/
      app_theme.dart          # light + dark ThemeData
      app_colors.dart         # color palette constants
    utils/
      currency_formatter.dart
      date_utils.dart
    extensions/
      num_extensions.dart
      string_extensions.dart
  features/
    auth/
      auth_screen.dart
      auth_provider.dart
      auth_service.dart
    ticker/                   # placeholder
    tracker/                  # placeholder
    dashboard/                # placeholder
    compare/                  # placeholder
    goals/                    # placeholder
    work_mode/                # placeholder
    share_card/               # placeholder
    milestones/               # placeholder
    settings/
      settings_screen.dart    # placeholder
  models/
    user_profile.dart
    transaction.dart          # placeholder
    goal.dart                 # placeholder
  services/
    firebase/
      firestore_service.dart
      auth_service.dart
    notifications/
      notification_service.dart  # placeholder
  widgets/
    common/
      loading_overlay.dart
      error_widget.dart
      primary_button.dart
    ticker/                   # placeholder
  main.dart
  app.dart
  router.dart
  firebase_options.dart       # auto-generated
```

### 1.6 — App theme

**`lib/core/theme/app_colors.dart`**

Define the WealthTick color palette:
- Primary: deep purple `#6C47FF`
- Secondary: teal `#00D4AA`
- Background dark: `#0F0F1A`
- Background light: `#FFFFFF`
- Card dark: `#1A1A2E`
- Amber accent: `#FFB547`
- Red (expense): `#FF4D6D`
- Green (income): `#00D4AA`

**`lib/core/theme/app_theme.dart`**

Create both `lightTheme` and `darkTheme` using `ThemeData`. Default to dark theme for the ticker screen aesthetic.

Use Google Fonts `Inter` as the base font.

### 1.7 — User profile model

**`lib/models/user_profile.dart`**

```dart
class UserProfile {
  final String uid;
  final String? email;
  final String? displayName;
  final String? photoUrl;
  final String salaryType;      // 'monthly' | 'daily' | 'hourly'
  final double salaryAmount;
  final String currency;        // 'AMD' | 'USD' | 'EUR' etc.
  final String country;         // 'AM' | 'US' etc.
  final bool isPro;
  final DateTime createdAt;

  // fromFirestore, toFirestore, copyWith methods
}
```

### 1.8 — Firestore service

**`lib/services/firebase/firestore_service.dart`**

Implement:
- `createUserProfile(UserProfile profile)` — called on first login
- `getUserProfile(String uid)` → `Stream<UserProfile>`
- `updateUserProfile(String uid, Map<String, dynamic> data)`

### 1.9 — Auth flow

**`lib/features/auth/auth_service.dart`**

Implement:
- `signInWithGoogle()` → creates Firestore profile if new user
- `signInWithApple()` → creates Firestore profile if new user
- `signInAnonymously()` → creates guest profile
- `signOut()`
- `currentUser` → `User?`
- `authStateChanges` → `Stream<User?>`

**`lib/features/auth/auth_provider.dart`**

Riverpod providers:
- `authServiceProvider`
- `authStateProvider` — stream of `User?`
- `currentUserProfileProvider` — stream of `UserProfile?`

**`lib/features/auth/auth_screen.dart`**

UI requirements:
- Full-screen dark background
- App logo / name "WealthTick" centered
- Tagline: "Watch your money grow in real time"
- "Continue with Google" button (with Google logo)
- "Continue with Apple" button (with Apple logo, iOS only)
- "Try without account" text button → anonymous login
- Loading state during sign-in
- Error snackbar on failure

### 1.10 — Splash screen

**`lib/features/auth/splash_screen.dart`**

- Show logo + app name for 2 seconds
- Check auth state
- Route to auth screen or home screen

Use `flutter_animate` for a smooth fade-in animation on the logo.

### 1.11 — Router

**`lib/router.dart`**

Use GoRouter with `redirect` based on auth state:

```dart
// Routes:
// /splash       → SplashScreen
// /auth         → AuthScreen
// /home         → HomeScreen (ticker tab)
// /tracker      → TrackerScreen
// /dashboard    → DashboardScreen
// /compare      → CompareScreen
// /settings     → SettingsScreen

// Redirect logic:
// - If not authenticated → /auth
// - If authenticated but no salary set → /settings/salary-setup
// - Otherwise → /home
```

### 1.12 — Main app shell

**`lib/app.dart`**

- `ProviderScope` wrapping the whole app
- `MaterialApp.router` with `routerConfig`
- Apply `AppTheme.darkTheme` as default

**`lib/main.dart`**

```dart
void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await Firebase.initializeApp(options: DefaultFirebaseOptions.currentPlatform);
  await Hive.initFlutter();
  runApp(const ProviderScope(child: WealthTickApp()));
}
```

### 1.13 — Bottom navigation shell

**`lib/features/home/home_shell.dart`**

Persistent bottom nav with 4 tabs:
- Ticker (home icon or chart icon)
- Tracker (wallet icon)
- Dashboard (pie chart icon)
- Compare (trophy icon)

Use GoRouter's `ShellRoute` so the bottom nav persists across tab switches.

---

## Firestore Security Rules

Deploy these rules before testing:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;

      match /transactions/{txId} {
        allow read, write: if request.auth != null && request.auth.uid == userId;
      }
      match /goals/{goalId} {
        allow read, write: if request.auth != null && request.auth.uid == userId;
      }
      match /passive_sources/{sourceId} {
        allow read, write: if request.auth != null && request.auth.uid == userId;
      }
    }
  }
}
```

---

## Acceptance Criteria

Before moving to Phase 2, verify all of these:

- [ ] App builds on iOS and Android without errors
- [ ] Splash screen shows and fades in correctly
- [ ] Google Sign-In works on Android
- [ ] Apple Sign-In works on iOS
- [ ] Anonymous login works on both platforms
- [ ] New user profile is created in Firestore on first sign-in
- [ ] Returning user loads existing profile
- [ ] Auth state persists across app restarts
- [ ] Bottom navigation shows 4 tabs
- [ ] GoRouter redirects unauthenticated users to /auth
- [ ] Dark theme applies correctly app-wide
- [ ] No lint errors (`flutter analyze`)

---

## Common Issues

**Google Sign-In fails on Android:**  
Make sure SHA-1 and SHA-256 are added to the Firebase Android app. Get them with:  
`cd android && ./gradlew signingReport`

**Apple Sign-In only shows on iOS:**  
Wrap the Apple button with `if (Platform.isIOS)` or use the `defaultTargetPlatform` check.

**Firestore permission denied:**  
Check that security rules are deployed and auth UID matches the document path.

---

## Next Phase

Once all acceptance criteria pass → proceed to **PHASE_2.md** (Core Ticker).
