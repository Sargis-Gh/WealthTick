# Skill: Firestore Patterns — PerSecond

## Data Model

All user data lives under `users/{uid}/`. No top-level collections other than `users`.

```
users/{uid}/
  profile                   (document, not subcollection)
  transactions/{txId}       (subcollection)
  goals/{goalId}            (subcollection)
  passive_sources/{sourceId}(subcollection)
  milestones/{milestoneId}  (subcollection)
```

### profile fields
```
salaryType:    "monthly" | "daily" | "hourly"
salaryAmount:  double   (in base currency, e.g. 500000 AMD)
currency:      "AMD" | "USD" | "EUR" | "RUB" | "GBP" | "GEL" | "TRY" | "AED"
country:       "AM" | "US" | "DE" | ...
createdAt:     Timestamp
isPro:         bool
```

### transactions/{txId} fields
```
type:      "income" | "expense"
amount:    double
currency:  String
category:  "food" | "salary" | "transport" | "health" | "entertainment" | "other"
note:      String (optional)
date:      Timestamp
```

### goals/{goalId} fields
```
name:          String
targetAmount:  double
savedAmount:   double
currency:      String
createdAt:     Timestamp
```

### passive_sources/{sourceId} fields
```
name:           String
monthlyAmount:  double
currency:       String
```

### milestones/{milestoneId} fields
```
type:       "per_second_1usd" | "per_minute_1usd" | "per_hour_1usd" | "per_day_100usd"
unlockedAt: Timestamp
```

---

## Security Rules

All rules follow the same pattern: authenticated + uid matches document path.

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
      match /milestones/{milestoneId} {
        allow read, write: if request.auth != null && request.auth.uid == userId;
      }
    }
  }
}
```

---

## Firestore Service Class Pattern

```dart
class FirestoreService {
  final FirebaseFirestore _db = FirebaseFirestore.instance;

  // Profile
  DocumentReference<Map<String, dynamic>> _profileRef(String uid) =>
      _db.collection('users').doc(uid);

  Future<void> createUserProfile(UserProfile profile) =>
      _profileRef(profile.uid).set(profile.toFirestore(), SetOptions(merge: true));

  Stream<UserProfile?> watchUserProfile(String uid) =>
      _profileRef(uid).snapshots().map(
        (doc) => doc.exists ? UserProfile.fromFirestore(doc) : null,
      );

  Future<void> updateUserProfile(String uid, Map<String, dynamic> data) =>
      _profileRef(uid).update(data);

  // Subcollection helper
  CollectionReference<Map<String, dynamic>> _sub(String uid, String name) =>
      _db.collection('users').doc(uid).collection(name);
}
```

---

## Query Patterns

### Real-time stream (most common)
```dart
Stream<List<Transaction>> watchTransactions(String uid) =>
    _sub(uid, 'transactions')
        .orderBy('date', descending: true)
        .snapshots()
        .map((s) => s.docs.map(Transaction.fromFirestore).toList());
```

### Filtered query
```dart
Stream<List<Transaction>> watchByType(String uid, String type) =>
    _sub(uid, 'transactions')
        .where('type', isEqualTo: type)
        .orderBy('date', descending: true)
        .snapshots()
        .map((s) => s.docs.map(Transaction.fromFirestore).toList());
```

### One-time fetch
```dart
Future<List<Goal>> fetchGoals(String uid) async {
  final snap = await _sub(uid, 'goals').get();
  return snap.docs.map(Goal.fromFirestore).toList();
}
```

---

## Pagination Pattern (transaction list)

```dart
class TransactionPage {
  final List<Transaction> items;
  final DocumentSnapshot? lastDoc;
  TransactionPage({required this.items, this.lastDoc});
}

Future<TransactionPage> fetchPage(String uid, {DocumentSnapshot? after, int limit = 20}) async {
  var query = _sub(uid, 'transactions')
      .orderBy('date', descending: true)
      .limit(limit);

  if (after != null) query = query.startAfterDocument(after);

  final snap = await query.get();
  return TransactionPage(
    items: snap.docs.map(Transaction.fromFirestore).toList(),
    lastDoc: snap.docs.isNotEmpty ? snap.docs.last : null,
  );
}
```

---

## Updating Nested / Partial Fields

```dart
// Update a single profile field
await _profileRef(uid).update({'isPro': true});

// Update savedAmount inside a goal
await _sub(uid, 'goals').doc(goalId).update({'savedAmount': newAmount});

// Increment with FieldValue
await _sub(uid, 'goals').doc(goalId).update({
  'savedAmount': FieldValue.increment(depositAmount),
});

// Server timestamp
await _sub(uid, 'milestones').doc(milestoneId).set({
  'type': milestoneType,
  'unlockedAt': FieldValue.serverTimestamp(),
});
```

---

## Model fromFirestore / toFirestore Convention

```dart
class Transaction {
  final String id;
  // ... fields

  factory Transaction.fromFirestore(DocumentSnapshot doc) {
    final data = doc.data() as Map<String, dynamic>;
    return Transaction(
      id: doc.id,
      type: data['type'] as String,
      amount: (data['amount'] as num).toDouble(),
      currency: data['currency'] as String,
      category: data['category'] as String,
      note: data['note'] as String? ?? '',
      date: (data['date'] as Timestamp).toDate(),
    );
  }

  Map<String, dynamic> toFirestore() => {
    'type': type,
    'amount': amount,
    'currency': currency,
    'category': category,
    'note': note,
    'date': Timestamp.fromDate(date),
  };
}
```

The `id` field comes from `doc.id` — never stored inside the document.
