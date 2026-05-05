# How to Use PerSecond Skills in a Claude Session

Each skill file is a context document you paste (or reference) at the start of a Claude session to give Claude instant, project-specific knowledge. You don't need to re-explain the architecture, naming rules, or design system — just invoke the relevant skill.

---

## Skills Index

| File | What it does | Example prompt |
|---|---|---|
| `persecond-context.md` | Full project overview — app name, tech stack, all screens, income engine math, Firestore model, folder structure, color palette, currencies, and phase map. Use this as the base context for any session. | "Read skills/persecond-context.md, then implement the Goals screen." |
| `flutter-component.md` | Code generation rules — file naming, class naming, Riverpod `AsyncNotifier` template, screen template, service template, import conventions, and GoRouter integration. Use when building any new feature or widget. | "Read skills/flutter-component.md, then scaffold the WorkMode feature (screen + provider + service)." |
| `firestore-patterns.md` | Firestore reference — full data model, security rules style, stream/query/pagination patterns, `fromFirestore`/`toFirestore` conventions, and partial-update examples. Use when writing any Firestore service. | "Read skills/firestore-patterns.md, then write the TransactionService for Phase 3." |
| `flutter-theme.md` | Design system — all color constants, Inter font setup, full typography scale, spacing and radius values, card style, button style, light/dark theme setup, and hero gradient. Use when building UI or defining theme files. | "Read skills/flutter-theme.md, then create app_colors.dart and app_theme.dart." |
| `phase-review.md` | Phase acceptance checklist — step-by-step review process, output format, and the full acceptance criteria for all 6 phases. Use before marking a phase complete and moving to the next one. | "Read skills/phase-review.md and PHASE_2.md, then review the current state of the ticker implementation and report what passes and what is missing." |
| `share-card-design.md` | Share card spec — 1080×1920 canvas, layout rules, font sizes, 3 color themes (dark gold / dark teal / dark purple), what data appears, branding rules, and Flutter capture code. Use when building Phase 4's share card feature. | "Read skills/share-card-design.md, then implement the ShareCardWidget with all three color themes." |

---

## Recommended Session Start (any phase)

Paste this at the top of your Claude message:

```
Read the following skill files before starting:
- skills/persecond-context.md   (project overview)
- skills/flutter-component.md  (code style rules)

Then: [your actual task here]
```

For UI work, also add `skills/flutter-theme.md`.
For Firestore work, also add `skills/firestore-patterns.md`.
For phase completion, use `skills/phase-review.md`.
For the share card, use `skills/share-card-design.md`.

---

## Tips

- Skills are static documents — they do not update automatically as the codebase evolves. If you significantly change the architecture (e.g., add a new currency, rename a feature folder), update the relevant skill file too.
- You can combine multiple skills in one session — paste them in order, most general first (`persecond-context.md` → feature-specific skill).
- Skills work best when paired with the relevant `PHASE_N.md` file for implementation tasks.
