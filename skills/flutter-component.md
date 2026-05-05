# Skill: Flutter Component Generation — PerSecond

## File & Class Naming Rules

| Thing | Convention | Example |
|---|---|---|
| Feature directory | `snake_case` | `lib/features/work_mode/` |
| Screen file | `<feature>_screen.dart` | `work_mode_screen.dart` |
| Provider file | `<feature>_provider.dart` | `work_mode_provider.dart` |
| Service file | `<feature>_service.dart` | `work_mode_service.dart` |
| Model file | `<model>.dart` | `transaction.dart` |
| Widget file | `<widget>_widget.dart` | `earn_ticker_widget.dart` |
| Class name | `PascalCase` | `WorkModeScreen`, `WorkModeNotifier` |
| Variables / methods | `camelCase` | `perSecondRate`, `calculateEarnings()` |
| Constants | `kConstantName` | `kPrimaryColor`, `kTickerInterval` |
| Riverpod provider var | `camelCase` + `Provider` | `workModeProvider`, `authStateProvider` |

---

## Feature File Pattern

Every feature follows the same three-file structure:

```
lib/features/<feature>/
  <feature>_screen.dart     # UI only — reads providers, no business logic
  <feature>_provider.dart   # Riverpod state — calls service, exposes state
  <feature>_service.dart    # Business logic / Firestore calls
```

---

## Riverpod Provider Template (AsyncNotifier)

```dart
// <feature>_provider.dart
import 'package:riverpod_annotation/riverpod_annotation.dart';
import '<feature>_service.dart';

part '<feature>_provider.g.dart';

@riverpod
class FeatureNameNotifier extends _$FeatureNameNotifier {
  @override
  Future<FeatureState> build() async {
    // initial load
    return ref.watch(featureServiceProvider).fetchInitialData();
  }

  Future<void> someAction(String param) async {
    state = const AsyncLoading();
    state = await AsyncValue.guard(
      () => ref.read(featureServiceProvider).doSomething(param),
    );
  }
}

// Simple read-only provider
@riverpod
FeatureService featureService(Ref ref) => FeatureService();
```

Run `dart run build_runner build` after adding or changing `@riverpod` annotations.

---

## Screen Template

```dart
// <feature>_screen.dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import '../../core/theme/app_colors.dart';
import '<feature>_provider.dart';

class FeatureNameScreen extends ConsumerWidget {
  const FeatureNameScreen({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final state = ref.watch(featureNameNotifierProvider);

    return Scaffold(
      backgroundColor: AppColors.backgroundDark,
      appBar: AppBar(
        backgroundColor: AppColors.cardDark,
        title: const Text('Screen Title'),
      ),
      body: state.when(
        data: (data) => _buildContent(context, ref, data),
        loading: () => const Center(child: CircularProgressIndicator()),
        error: (e, _) => Center(child: Text('Error: $e')),
      ),
    );
  }

  Widget _buildContent(BuildContext context, WidgetRef ref, FeatureState data) {
    return const SizedBox.shrink(); // replace with actual UI
  }
}
```

---

## Service Template (Firestore)

```dart
// <feature>_service.dart
import 'package:cloud_firestore/cloud_firestore.dart';
import '../../models/<model>.dart';

class FeatureService {
  final _db = FirebaseFirestore.instance;

  CollectionReference<Map<String, dynamic>> _collection(String uid) =>
      _db.collection('users').doc(uid).collection('<collectionName>');

  Stream<List<Model>> watchItems(String uid) =>
      _collection(uid)
          .orderBy('date', descending: true)
          .snapshots()
          .map((s) => s.docs.map((d) => Model.fromFirestore(d)).toList());

  Future<void> addItem(String uid, Model item) =>
      _collection(uid).doc(item.id).set(item.toFirestore());

  Future<void> deleteItem(String uid, String itemId) =>
      _collection(uid).doc(itemId).delete();
}
```

---

## Import Path Conventions

```dart
// Core
import 'package:persecond/core/theme/app_colors.dart';
import 'package:persecond/core/theme/app_theme.dart';
import 'package:persecond/core/constants/app_constants.dart';

// Models
import 'package:persecond/models/user_profile.dart';
import 'package:persecond/models/transaction.dart';

// Services
import 'package:persecond/services/firebase/firestore_service.dart';

// Cross-feature (avoid — prefer passing via provider)
import 'package:persecond/features/auth/auth_provider.dart';
```

Use relative imports only within the same feature folder. Use package imports everywhere else.

---

## Theme & Colors Usage

```dart
// Colors
AppColors.primary          // #6C47FF
AppColors.secondary        // #00D4AA  (also income green)
AppColors.backgroundDark   // #0F0F1A
AppColors.cardDark         // #1A1A2E
AppColors.amber            // #FFB547
AppColors.expenseRed       // #FF4D6D
AppColors.backgroundLight  // #FFFFFF

// Theme
Theme.of(context).textTheme.headlineLarge   // hero numbers
Theme.of(context).textTheme.bodyMedium      // body copy
Theme.of(context).colorScheme.primary       // primary color via theme
```

---

## GoRouter Route Registration

Add new routes in `lib/router.dart`. For tab screens, nest under the `ShellRoute`:

```dart
GoRoute(
  path: '/feature-name',
  builder: (context, state) => const FeatureNameScreen(),
),
```

For routes that should not show the bottom nav (e.g., modals, onboarding), add them outside the `ShellRoute`.

---

## Codegen Reminder

After modifying any file with `@riverpod` annotation:
```bash
dart run build_runner build --delete-conflicting-outputs
```
