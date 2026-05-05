# Skill: Share Card Design — PerSecond

## Purpose
The share card is a shareable image (Instagram Stories format) showing the user's earn rate. It is generated in-app and exported as a PNG for sharing.

---

## Canvas Dimensions
- **Width:** 1080px
- **Height:** 1920px
- **Aspect ratio:** 9:16 (portrait, Instagram Stories / Reels / TikTok safe)
- **Safe zone padding:** 80px on all sides

In Flutter, use `RepaintBoundary` + `RenderRepaintBoundary.toImage(pixelRatio: 3.0)` on a widget sized 360×640 logical pixels (×3 = 1080×1920 physical).

---

## Layout Structure (top to bottom)

```
[80px top padding]
[App brand — top left]     "PerSecond" wordmark, 28sp, weight 600
                           Subtitle: "earning in real time", 14sp, weight 400

[~200px spacer]

[Hero section — centered]
  Label: "RIGHT NOW I EARN"     14sp, weight 600, letter-spacing 2px, uppercase
  [Hero number]                 96sp, weight 800, monospace-style
  [Per-unit label]              "PER SECOND"  18sp, weight 500, letter-spacing 1px
  [Divider line]                40% width, 1px, semi-transparent

  [Secondary row]
  "/ min"  →  [value]     22sp, weight 600
  "/ hr"   →  [value]     22sp, weight 600
  "/ day"  →  [value]     22sp, weight 600

[~auto spacer — flex]

[Currency + flag row]           user's currency code + country flag emoji, 16sp
[Salary type label]             "based on monthly salary of [amount]", 13sp, muted

[~60px bottom padding]
[Bottom brand bar]
  Left:  "persecond.app" or app icon  14sp
  Right: QR code placeholder or tagline "Watch YOUR money grow"
```

---

## Color Themes

Three selectable themes. The user picks one before sharing.

### Theme 1 — Dark Gold
```
background:   #0F0F1A  (backgroundDark)
hero number:  #FFB547  (amber)
labels:       #FFFFFF
muted text:   #9E9EBA
divider:      rgba(255,181,71,0.3)
accent line:  linear-gradient(90deg, #FFB547, transparent)
```

### Theme 2 — Dark Teal
```
background:   #0A1A18
hero number:  #00D4AA  (secondary)
labels:       #FFFFFF
muted text:   #7ABDB0
divider:      rgba(0,212,170,0.3)
accent line:  linear-gradient(90deg, #00D4AA, transparent)
```

### Theme 3 — Dark Purple
```
background:   #0D0A1F
hero number:  #6C47FF  (primary)
labels:       #FFFFFF
muted text:   #9E9EBA
divider:      rgba(108,71,255,0.3)
accent line:  linear-gradient(90deg, #6C47FF, transparent)
```

---

## Typography on the Card

| Element | Size | Weight | Style |
|---|---|---|---|
| App wordmark | 28sp | 600 | Inter |
| "RIGHT NOW I EARN" label | 14sp | 600 | Inter, UPPERCASE, tracking 2px |
| Hero earn number | 96sp | 800 | Inter, tabular figures |
| "PER SECOND" unit | 18sp | 500 | Inter, UPPERCASE, tracking 1px |
| Secondary values (min/hr/day) | 22sp | 600 | Inter |
| Secondary unit labels | 13sp | 400 | Inter |
| Currency / salary line | 13sp | 400 | Inter, muted color |
| Bottom tagline | 14sp | 400 | Inter |

Use `FontFeature.tabularFigures()` on the hero number so digits don't shift width as the ticker animates.

---

## Data Shown on the Card

| Field | Source |
|---|---|
| Per-second earn rate | `toPerSecond(salaryAmount, salaryType)` |
| Per-minute rate | perSecond × 60 |
| Per-hour rate | perSecond × 3600 |
| Per-day rate | perSecond × 86400 |
| Currency code | `userProfile.currency` |
| Salary basis label | "monthly salary of [formatted amount]" |
| Country/currency flag | derived from `userProfile.country` |

Format all monetary values with `intl.NumberFormat.currency(symbol: '', decimalDigits: 2)` for consistency.

---

## Branding Rules

- **App name on card:** always "PerSecond" (not "WealthTick" — that name is retired)
- Do not show the user's full name or photo on the card (privacy)
- The card must not show a salary amount that could be personally identifying — show the *rate* (per second/min/hr/day), not the raw salary input
- Include a subtle "persecond.app" attribution at the bottom

---

## Flutter Implementation Notes

```dart
// Capture widget as image
final boundary = _repaintKey.currentContext!
    .findRenderObject() as RenderRepaintBoundary;
final image = await boundary.toImage(pixelRatio: 3.0); // 360 × 640 → 1080 × 1920
final byteData = await image.toByteData(format: ImageByteFormat.png);
final bytes = byteData!.buffer.asUint8List();

// Share via share_plus
await Share.shareXFiles([
  XFile.fromData(bytes, mimeType: 'image/png', name: 'persecond_card.png'),
]);
```

Wrap the card widget in `RepaintBoundary(key: _repaintKey, child: ShareCardWidget(...))`.
Keep the `ShareCardWidget` off-screen or in an `Offstage` widget during capture if you don't want it visible before export.
