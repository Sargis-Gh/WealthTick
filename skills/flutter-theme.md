# Skill: Flutter Design System — PerSecond

## Font

**Google Fonts: Inter** — used for all text in the app.

```dart
import 'package:google_fonts/google_fonts.dart';

// Apply globally in ThemeData:
textTheme: GoogleFonts.interTextTheme(ThemeData.dark().textTheme),
```

---

## Color Constants (`lib/core/theme/app_colors.dart`)

```dart
class AppColors {
  // Brand
  static const Color primary       = Color(0xFF6C47FF); // deep purple
  static const Color secondary     = Color(0xFF00D4AA); // teal

  // Backgrounds
  static const Color backgroundDark  = Color(0xFF0F0F1A);
  static const Color backgroundLight = Color(0xFFFFFFFF);
  static const Color cardDark        = Color(0xFF1A1A2E);

  // Semantic
  static const Color amber       = Color(0xFFFFB547); // milestones, goals
  static const Color incomeGreen = Color(0xFF00D4AA); // same as secondary
  static const Color expenseRed  = Color(0xFFFF4D6D);

  // Text (dark theme)
  static const Color textPrimary   = Color(0xFFFFFFFF);
  static const Color textSecondary = Color(0xFF9E9EBA);
  static const Color textDisabled  = Color(0xFF5A5A7A);
}
```

---

## Typography Scale

Use `Theme.of(context).textTheme.*` — do not hardcode sizes in widgets.

| Token | Size | Weight | Usage |
|---|---|---|---|
| `displayLarge` | 72sp | 700 | Hero ticker number |
| `displayMedium` | 48sp | 700 | Secondary ticker values |
| `headlineLarge` | 32sp | 600 | Screen titles |
| `headlineMedium` | 24sp | 600 | Card headers |
| `titleLarge` | 20sp | 600 | List item titles |
| `titleMedium` | 16sp | 500 | Subtitle, tab labels |
| `bodyLarge` | 16sp | 400 | Body text |
| `bodyMedium` | 14sp | 400 | Secondary body, hints |
| `labelLarge` | 14sp | 600 | Button labels |
| `labelSmall` | 11sp | 400 | Captions, badges |

Define in `AppTheme` via `TextTheme`:

```dart
textTheme: GoogleFonts.interTextTheme().copyWith(
  displayLarge:   GoogleFonts.inter(fontSize: 72, fontWeight: FontWeight.w700),
  displayMedium:  GoogleFonts.inter(fontSize: 48, fontWeight: FontWeight.w700),
  headlineLarge:  GoogleFonts.inter(fontSize: 32, fontWeight: FontWeight.w600),
  headlineMedium: GoogleFonts.inter(fontSize: 24, fontWeight: FontWeight.w600),
  titleLarge:     GoogleFonts.inter(fontSize: 20, fontWeight: FontWeight.w600),
  titleMedium:    GoogleFonts.inter(fontSize: 16, fontWeight: FontWeight.w500),
  bodyLarge:      GoogleFonts.inter(fontSize: 16, fontWeight: FontWeight.w400),
  bodyMedium:     GoogleFonts.inter(fontSize: 14, fontWeight: FontWeight.w400),
  labelLarge:     GoogleFonts.inter(fontSize: 14, fontWeight: FontWeight.w600),
  labelSmall:     GoogleFonts.inter(fontSize: 11, fontWeight: FontWeight.w400),
),
```

---

## Spacing System

Use multiples of 4dp. Prefer named constants over raw numbers.

```dart
class AppSpacing {
  static const double xs  =  4.0;
  static const double sm  =  8.0;
  static const double md  = 16.0;
  static const double lg  = 24.0;
  static const double xl  = 32.0;
  static const double xxl = 48.0;
}
```

---

## Border Radius

```dart
class AppRadius {
  static const double sm  =  8.0;   // chips, tags
  static const double md  = 12.0;   // cards
  static const double lg  = 16.0;   // bottom sheets, modals
  static const double xl  = 24.0;   // buttons, hero cards
  static const double full = 999.0; // pills / circular
}
```

---

## Card Style

```dart
Card(
  color: AppColors.cardDark,
  shape: RoundedRectangleBorder(
    borderRadius: BorderRadius.circular(AppRadius.md),
  ),
  elevation: 0,
  child: Padding(
    padding: const EdgeInsets.all(AppSpacing.md),
    child: ...,
  ),
)
```

Cards use zero elevation with a solid `cardDark` background — no shadows in the dark theme.

---

## Primary Button Style

```dart
ElevatedButton(
  style: ElevatedButton.styleFrom(
    backgroundColor: AppColors.primary,
    foregroundColor: Colors.white,
    minimumSize: const Size.fromHeight(52),
    shape: RoundedRectangleBorder(
      borderRadius: BorderRadius.circular(AppRadius.xl),
    ),
    textStyle: GoogleFonts.inter(fontSize: 16, fontWeight: FontWeight.w600),
  ),
  onPressed: onPressed,
  child: Text(label),
)
```

---

## Light vs Dark Theme

App defaults to **dark theme**. Light theme is defined but not set as default.

```dart
// lib/core/theme/app_theme.dart
class AppTheme {
  static ThemeData get darkTheme => ThemeData(
    brightness: Brightness.dark,
    scaffoldBackgroundColor: AppColors.backgroundDark,
    colorScheme: const ColorScheme.dark(
      primary: AppColors.primary,
      secondary: AppColors.secondary,
      surface: AppColors.cardDark,
    ),
    // textTheme, cardTheme, elevatedButtonTheme, appBarTheme, etc.
  );

  static ThemeData get lightTheme => ThemeData(
    brightness: Brightness.light,
    scaffoldBackgroundColor: AppColors.backgroundLight,
    colorScheme: const ColorScheme.light(
      primary: AppColors.primary,
      secondary: AppColors.secondary,
    ),
  );
}
```

In `app.dart`:

```dart
MaterialApp.router(
  theme: AppTheme.lightTheme,
  darkTheme: AppTheme.darkTheme,
  themeMode: ThemeMode.dark, // default dark
  ...
)
```

---

## Gradient (Ticker hero background)

```dart
Container(
  decoration: const BoxDecoration(
    gradient: LinearGradient(
      begin: Alignment.topCenter,
      end: Alignment.bottomCenter,
      colors: [Color(0xFF1A0F3C), AppColors.backgroundDark],
    ),
  ),
)
```
