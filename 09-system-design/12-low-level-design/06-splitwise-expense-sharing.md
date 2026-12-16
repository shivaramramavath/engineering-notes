# Splitwise Expense Sharing (Low-Level Design)

> Expense-sharing ledger supporting Equal, Exact, and Percentage splits, incremental balance sheets, and minimum-cash-flow debt simplification.

| Metadata | Value |
| :--- | :--- |
| **Type** | Low-Level Design (LLD) |
| **Primary Sketch Language** | Java (interfaces, records, enums) |
| **Prerequisites** | [`08-solid-design-patterns`](../../08-solid-design-patterns/README.md) |
| **Time to Read** | 25 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [Requirements (Functional & Non-Functional)](#1-requirements-functional--non-functional)
2. [Class Diagram (Mermaid)](#2-class-diagram-mermaid)
3. [Interfaces & Relationships (Java Sketches)](#3-interfaces--relationships-java-sketches)
4. [Design Patterns Used & Why](#4-design-patterns-used--why)
5. [Key Flows (Sequence Diagram)](#5-key-flows-sequence-diagram)
6. [Core Algorithms (Pseudocode / Java)](#6-core-algorithms-pseudocode--java)
7. [Extension Points](#7-extension-points)
8. [Concurrency & Thread-Safety Considerations](#8-concurrency--thread-safety-considerations)
9. [Test Cases](#9-test-cases)
10. [Interview Follow-Ups](#10-interview-follow-ups)

---

## 1. Requirements (Functional & Non-Functional)

### Functional Requirements
1. **Users & Groups:** Users can belong to multiple `Group`s (e.g., "Trip", "Apartment") or have 1:1 non-group expenses.
2. **Split Types:** Add an expense paid by one (or multiple) users and split via **EQUAL**, **EXACT** (explicit amounts), or **PERCENTAGE**.
3. **Balance Queries:** Query pairwise balances (`who owes whom`) and net balances for a user or group.
4. **Settle Up:** Record a settlement payment between two users, updating balances atomically.
5. **Simplify Debt:** Minimize the total number of transactions needed to settle all balances in a group.

### Non-Functional & Unexpected-Traffic Requirements
1. **Zero-Sum Ledger Invariant:** For every expense and group, `sum(netBalances) == 0` at all times. Use integer minor units (`long cents`) and deterministic remainder allocation (e.g., `$10.00 / 3` -> `334, 333, 333` cents).
2. **Auditability:** Expenses are immutable; edits/deletes append compensating entries or versioned revisions.
3. **10x / 100x Burst (Group Trip Settlement / End-of-Month Rent):**
   - **Concurrent Expense Additions:** Multiple friends logging receipts simultaneously in the same group must not cause lost updates on the balance sheet.
   - **Large Group Simplification:** Debt simplification is NP-hard in general (`N` users); bound exact search to small groups (`N <= 15`) and fall back to greedy `O(N log N)` matching for larger groups.

---

## 2. Class Diagram (Mermaid)

```mermaid
classDiagram
    class ExpenseService {
        -Map~String, Group~ groups
        -BalanceSheetRepository ledger
        +addExpense(ExpenseRequest) Expense
        +settleUp(String groupId, String from, String to, long cents)
        +simplifyGroupDebts(String groupId) List~Transaction~
    }
    class Expense {
        -String id
        -String groupId
        -String paidByUserId
        -long totalCents
        -List~Split~ splits
    }
    class Split {
        <<record>>
        +String userId
        +long amountCents
    }
    class SplitStrategy {
        <<interface>>
        +computeSplits(long totalCents, List~SplitInput~) List~Split~
    }
    class EqualSplitStrategy
    class ExactSplitStrategy
    class PercentSplitStrategy
    class DebtSimplifier {
        <<interface>>
        +simplify(Map~String, Long~ netBalances) List~Transaction~
    }

    ExpenseService --> SplitStrategy
    ExpenseService --> DebtSimplifier
    ExpenseService ..> Expense : creates
    Expense *-- Split
    SplitStrategy <|.. EqualSplitStrategy
    SplitStrategy <|.. ExactSplitStrategy
    SplitStrategy <|.. PercentSplitStrategy
```

*Legend:* `ExpenseService` validates and computes `Split`s via `SplitStrategy`, updates the ledger, and delegates group settlement optimization to `DebtSimplifier`.

---

## 3. Interfaces & Relationships (Java Sketches)

```java
public enum SplitType { EQUAL, EXACT, PERCENT }

public record SplitInput(String userId, long value) {} // value = 0 for EQUAL, cents for EXACT, basisPoints for PERCENT
public record Split(String userId, long amountCents) {}
public record Transaction(String fromUserId, String toUserId, long amountCents) {}

public interface SplitStrategy {
    List<Split> computeSplits(long totalCents, List<SplitInput> inputs);
}

public interface DebtSimplifier {
    List<Transaction> simplify(Map<String, Long> netBalances);
}

public record ExpenseRequest(
    String idempotencyKey, String groupId, String paidByUserId,
    long totalCents, SplitType splitType, List<SplitInput> participants
) {}
```

---

## 4. Design Patterns Used & Why

| Pattern | Where Applied | Why It Fits |
| :--- | :--- | :--- |
| **Strategy** | `SplitStrategy` (`Equal`, `Exact`, `Percent`) | Isolates validation and rounding rules per split type; adding `SHARES` (e.g., 2:1:1) requires zero changes to `ExpenseService`. |
| **Factory** | `SplitStrategyFactory.get(SplitType)` | Maps `SplitType` enum to its stateless strategy singleton. |
| **Command / Event Sourcing** | Immutable `Expense` + `Settlement` ledger entries | Enables undo, audit trails, and idempotent retries without mutating historical records. |
| **Strategy (Algorithm)** | `DebtSimplifier` (`GreedyHeapSimplifier`, `ExactMinTxSimplifier`) | Swaps greedy $O(N \log N)$ vs. exact backtracking based on group size. |

---

## 5. Key Flows (Sequence Diagram)

```mermaid
sequenceDiagram
    actor User
    participant Svc as ExpenseService
    participant Strat as SplitStrategy
    participant Group as GroupLedger
    participant Simp as DebtSimplifier

    User->>Svc: addExpense(req)
    Svc->>Strat: computeSplits(totalCents, participants)
    Strat-->>Svc: List~Split~ (sum == totalCents)
    Svc->>Group: lock(groupId)
    Svc->>Group: applyDeltas(paidBy, splits)
    Note over Group: net[paidBy] += total; net[u] -= split
    Group-->>Svc: unlock(groupId)
    Svc-->>User: Expense created

    User->>Svc: simplifyGroupDebts(groupId)
    Svc->>Group: snapshotNetBalances(groupId)
    Svc->>Simp: simplify(netBalances)
    Simp-->>User: List~Transaction~
```

---

## 6. Core Algorithms (Pseudocode / Java)

### Deterministic Equal Split (No Lost Pennies)
```java
public List<Split> computeSplits(long totalCents, List<SplitInput> inputs) {
    int n = inputs.size();
    long base = totalCents / n;
    long remainder = totalCents % n;
    List<Split> result = new ArrayList<>(n);
    for (int i = 0; i < n; i++) {
        long share = base + (i < remainder ? 1 : 0);
        result.add(new Split(inputs.get(i).userId(), share));
    }
    return result; // sum(share) == totalCents guaranteed
}
```

### Greedy Min-Cash-Flow Simplification (`O(N log N)`)
Compute `netBalance[u] = totalPaid - totalOwed` for each user. Ignore `0` balances. Use a max-heap of creditors (`net > 0`) and a max-heap of debtors (`|net|` where `net < 0`):
```java
while (!creditors.isEmpty() && !debtors.isEmpty()) {
    var cred = creditors.poll(); // largest positive balance
    var debt = debtors.poll();   // largest negative magnitude
    long settled = Math.min(cred.amount(), debt.amount());
    txs.add(new Transaction(debt.userId(), cred.userId(), settled));
    if (cred.amount() > settled) creditors.add(cred.minus(settled));
    if (debt.amount() > settled) debtors.add(debt.minus(settled));
}
```
*Note:* Guarantees at most $N - 1$ transactions in $O(N \log N)$ time. (Exact minimum transactions is NP-complete via subset-sum partitioning; greedy is optimal whenever no subset sums to zero.)

---

## 7. Extension Points

1. **Multi-Payer Expenses:** Replace `String paidByUserId` with `Map<String, Long> payers` (`sum(payers) == totalCents`) and apply `net[p] += paid` for each payer.
2. **Multi-Currency Support:** Store `originalCurrency` + `exchangeRateAtTime` on `Expense`, normalizing `netBalances` into the group's base currency.
3. **Share-Based Split (`SHARES`):** Add `ShareSplitStrategy` where `SplitInput.value` represents weights (e.g., 2 shares for a couple, 1 for a single).

---

## 8. Concurrency & Thread-Safety Considerations

- **Per-Group `ReentrantLock` (Fine-Grained Locking):** Lock only the target `groupId` when applying expense deltas to `netBalances`. Expenses in Group A never block Group B.
- **Deadlock Prevention for Cross-Group Queries:** Read-only balance snapshots copy `Map<String, Long>` under the single group lock; never acquire two group locks simultaneously.
- **Idempotency Key:** Deduplicate `addExpense` via `idempotencyKey` (e.g., client UUID) so mobile network retries never double-charge a group.
- **Behavior Under 10x / 100x Load & Unexpected Traffic:**
  - **Mobile Retry Storm (flaky hotel Wi-Fi):** `idempotencyKey` check returns the already-created `Expense` in $O(1)$.
  - **100-Person Event Simplification:** `DebtSimplifier` switches automatically from exact backtracking (`N <= 12`) to greedy $O(N \log N)$ when `N > 12`, preventing CPU spikes from exponential subset-sum search.

---

## 9. Test Cases

1. **Remainder Allocation:** Split `$10.00` (`1000` cents) equally among 3 users -> `[334, 333, 333]`, sum equals `1000`.
2. **Exact & Percent Validation:** `EXACT` splits summing to `999` for `1000` total throws `InvalidSplitException`; `PERCENT` not summing to `10000` basis points throws.
3. **Debt Simplification:** A pays `$30` for B; B pays `$30` for C -> net `{A: +30, B: 0, C: -30}` -> simplifies to 1 transaction: `C -> A: $30`.
4. **Concurrent Group Writes:** 20 threads add `$10` expenses in the same group -> `sum(netBalances) == 0` and total ledger volume equals `$200`.

---

## 10. Interview Follow-Ups

<details>
<summary>1. When does greedy min-cash-flow NOT produce the absolute minimum number of transactions?</summary>

Greedy produces at most $N-1$ transactions, which is optimal unless there are **zero-sum subgroups** (e.g., `{+5, -5, +10, -10}` where greedy might match `+10` with `-5` first if signs aren't paired, yielding 3 transactions instead of 2). For small groups (`N <= 12`), subset-sum backtracking finds the exact minimum.

</details>

<details>
<summary>2. How do you handle `simplify = false` vs `simplify = true` in Splitwise?</summary>

Maintain both a **pairwise directed graph** `balances[u][v]` (updated directly per expense for `simplify = false`) and a **group net-balance vector** `net[u]` (used by `DebtSimplifier` when `simplify = true`).

</details>

<details>
<summary>3. How do you edit or delete an expense safely?</summary>

Never mutate historical rows in place without locking. Apply the **inverse delta** of the old expense (`-oldSplits`) and apply the new splits inside the same group transaction/lock, preserving an audit log of revisions.

</details>

<details>
<summary>4. Why use `long` cents (or basis points) instead of `double` or `BigDecimal`?</summary>

`double` introduces binary floating-point drift (`0.1 + 0.2 != 0.3`). `long` cents (with `10000` basis points for percentages) gives exact integer arithmetic, zero object allocation, and explicit remainder control.

</details>

<details>
<summary>5. How would you scale this if a single mega-group has 10,000 expenses per day?</summary>

Compute `netBalances` incrementally (materialized view updated on write) rather than scanning 10,000 historical expenses on every `getBalances()` call, and run `simplifyGroupDebts` lazily or cached with a version counter.

</details>

---

**Navigation:** [Prev: 05 LRU and LFU Cache Implementation](./05-lru-and-lfu-cache-implementation.md) | [Module Index](./README.md) | [Next: 07 Chess / Tic-Tac-Toe Game Engine](./07-chess-or-tic-tac-toe-game-engine.md)
