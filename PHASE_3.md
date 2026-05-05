# Phase 3 — Finance Tracker & Dashboard

**Duration:** 1–2 weeks  
**Branch:** `phase/3-tracker`  
**Depends on:** Phase 2 complete ✓

---

## Goals

By the end of Phase 3, the app must:

- Let users add income and expense transactions manually
- Show a list of transactions grouped by date
- Show a monthly summary (total income, total expenses, net)
- Display a chart comparing income vs expenses
- Show net worth trend over time
- All transaction data synced with Firestore in real time

---

## Claude Prompt to Use

> "Implement Phase 3 of WealthTick — the Finance Tracker and Dashboard. Users can add income and expense transactions with category, amount, currency, date, and note. Transactions are stored in Firestore and shown grouped by date. The Dashboard screen shows monthly income vs expense charts using fl_chart, and a net worth summary. Use Riverpod for state."

---

## Transaction Model

**`lib/models/transaction.dart`**

```dart
class WealthTransaction {
  final String id;
  final String uid;
  final String type;           // 'income' | 'expense'
  final double amount;
  final String currency;
  final String category;
  final String? note;
  final DateTime date;
  final DateTime createdAt;

  // fromFirestore, toFirestore, copyWith
}
```

### Income categories
`salary`, `freelance`, `investment`, `rental`, `gift`, `bonus`, `other_income`

### Expense categories
`food`, `transport`, `housing`, `utilities`, `entertainment`, `health`, `education`, `shopping`, `subscription`, `other_expense`

Each category has:
- A display name
- An icon (use Material Icons or custom icon map)
- A color (consistent per category)

---

## Tracker Screen

**`lib/features/tracker/tracker_screen.dart`**

### Layout

```
━━━━━━━━━━━━━━━━━━━━━━━━
  Transactions    [+ Add]
━━━━━━━━━━━━━━━━━━━━━━━━

  [ Income ] [ Expense ] [ All ]  ← filter chips

  ─── Today ───────────────────
  🍕 Food          -֏12,000
  💰 Salary        +֏500,000

  ─── Yesterday ───────────────
  🚌 Transport     -֏1,500
  🎮 Entertainment -֏8,000

  [Load more]
━━━━━━━━━━━━━━━━━━━━━━━━
```

Requirements:
- Grouped by date (Today, Yesterday, then date strings)
- Income shown in green with `+`
- Expenses shown in red with `-`
- Each row: category icon, category name, note (if any), amount, date time
- Swipe-to-delete with confirmation dialog
- Tap to edit transaction
- Filter chips: All / Income / Expense
- Infinite scroll with pagination (load 20 at a time from Firestore)

### Add/Edit Transaction Sheet

**`lib/features/tracker/add_transaction_sheet.dart`**

Full-screen bottom sheet (or modal sheet) with:
- Toggle: Income / Expense (tab at top, changes color theme)
- Amount input (large, numeric, currency symbol shown)
- Currency selector
- Category grid (2×4 grid of tappable category chips with icons)
- Date picker (defaults to today)
- Note text field (optional)
- "Save" button

Validation:
- Amount must be > 0
- Category must be selected
- Show inline error messages

On save: write to Firestore `users/{uid}/transactions/{uuid}`

---

## Tracker Providers

**`lib/features/tracker/tracker_provider.dart`**

```dart
// Stream of transactions for current user, ordered by date desc
final transactionsProvider = StreamProvider.family<List<WealthTransaction>, TransactionFilter>(...);

// Monthly summary
final monthlySummaryProvider = Provider.family<MonthlySummary, DateTime>(...);

// Transaction CRUD
final trackerNotifierProvider = AsyncNotifierProvider<TrackerNotifier, void>(...);
```

**MonthlySummary model:**
```dart
class MonthlySummary {
  final double totalIncome;
  final double totalExpenses;
  final double net;           // income - expenses
  final Map<String, double> expenseByCategory;
  final Map<String, double> incomeByCategory;
}
```

---

## Dashboard Screen

**`lib/features/dashboard/dashboard_screen.dart`**

### Layout

```
━━━━━━━━━━━━━━━━━━━━━━━━
  Dashboard
━━━━━━━━━━━━━━━━━━━━━━━━

  ┌─────────────────────┐
  │ Net Worth           │
  │ ֏ 2,450,000         │
  │ [sparkline chart]   │
  └─────────────────────┘

  ← May 2025 →           ← month selector

  ┌──────────┐ ┌──────────┐
  │ Income   │ │ Expenses │
  │ ֏500,000 │ │ ֏185,000 │
  └──────────┘ └──────────┘

  ┌─────────────────────┐
  │ Income vs Expenses  │
  │  [Bar chart]        │
  └─────────────────────┘

  ┌─────────────────────┐
  │ Spending by category│
  │  [Donut chart]      │
  └─────────────────────┘

━━━━━━━━━━━━━━━━━━━━━━━━
```

### Charts — use `fl_chart` package

**Income vs Expenses bar chart:**
- X axis: last 6 months
- Two bars per month: income (teal) and expenses (red)
- Y axis: currency amounts
- Tap a bar to see exact value

**Spending by category donut chart:**
- Segments colored by category color
- Center label: total expenses for month
- Legend below chart: category name + percentage
- Tap segment to highlight and show amount

**Net worth sparkline:**
- Line chart showing net worth over last 30 days
- Calculate: sum all income - sum all expenses up to each day
- Fill area under the line with gradient
- Show current value prominently

### Month selector

Arrow buttons to navigate months. "This Month" pill to jump back to current.

---

## Firestore Queries

Transactions are queried with these Firestore indexes (add to `firestore.indexes.json`):

```json
{
  "indexes": [
    {
      "collectionGroup": "transactions",
      "queryScope": "COLLECTION",
      "fields": [
        { "fieldPath": "uid", "order": "ASCENDING" },
        { "fieldPath": "date", "order": "DESCENDING" }
      ]
    },
    {
      "collectionGroup": "transactions",
      "queryScope": "COLLECTION",
      "fields": [
        { "fieldPath": "uid", "order": "ASCENDING" },
        { "fieldPath": "type", "order": "ASCENDING" },
        { "fieldPath": "date", "order": "DESCENDING" }
      ]
    }
  ]
}
```

Deploy with: `firebase deploy --only firestore:indexes`

---

## Net Worth Calculation

Net worth = sum of all income transactions − sum of all expense transactions, across all time.

This is calculated client-side from the full transaction list. For performance, also store a running `netWorth` value in the user profile document and update it with each transaction add/edit/delete.

```dart
// On every transaction save/delete, also update:
await firestoreService.updateUserProfile(uid, {
  'netWorth': newNetWorth,
  'lastCalculatedAt': FieldValue.serverTimestamp(),
});
```

---

## Offline Support

Firestore SDK handles offline caching automatically. Enable persistence:

```dart
// In main.dart, after Firebase.initializeApp:
FirebaseFirestore.instance.settings = const Settings(
  persistenceEnabled: true,
  cacheSizeBytes: Settings.CACHE_SIZE_UNLIMITED,
);
```

Show a subtle offline indicator banner when `Connectivity` package detects no internet.

---

## Empty States

Design proper empty states for:

- **No transactions yet:** Illustration + "Add your first transaction" + CTA button
- **No transactions in selected month:** "Nothing recorded for [Month]" + "Add transaction" button
- **All filtered out:** "No [income/expenses] recorded this month"

---

## Acceptance Criteria

- [ ] Add income transaction — saves to Firestore, appears in list immediately
- [ ] Add expense transaction — saves to Firestore, appears in list
- [ ] Transactions grouped by date correctly
- [ ] Swipe-to-delete works with confirmation
- [ ] Edit transaction updates Firestore and refreshes list
- [ ] Filter chips (All/Income/Expense) work correctly
- [ ] Monthly income/expense totals are accurate
- [ ] Bar chart shows last 6 months correctly
- [ ] Donut chart shows spending by category
- [ ] Month navigation works (forward and back)
- [ ] Net worth calculation updates after each transaction
- [ ] Offline: previously loaded transactions visible without internet
- [ ] Empty states display for all empty scenarios
- [ ] No hardcoded amounts — all use selected currency + exchange rates

---

## Next Phase

Once all acceptance criteria pass → proceed to **PHASE_4.md** (Viral Features).
