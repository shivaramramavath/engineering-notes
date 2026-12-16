# Vending Machine (State Pattern) (Low-Level Design)

> Single-node vending machine controller using State, Strategy (change-making), and Chain of Responsibility (coin/note dispenser) with atomic dispense-and-change invariants.

| Metadata | Value |
| :--- | :--- |
| **Type** | Low-Level Design (LLD) |
| **Primary Sketch Language** | Java (interfaces, records, enums) |
| **Prerequisites** | [`08-solid-design-patterns`](../../08-solid-design-patterns/README.md) |
| **Time to Read** | 20 minutes |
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
1. **Inventory Management:** Slots identified by `slotCode` (e.g., `A1`, `B3`), each holding an `Item` (name, price in minor units/cents) and `quantity`.
2. **Payment Acceptance:** Accept `Coin` / `Note` denominations (or contactless `CardPayment` / digital wallet), accumulating `insertedBalance`.
3. **Selection & Validation:** User selects `slotCode`; validate slot exists, `quantity > 0`, and `insertedBalance >= item.priceCents()`.
4. **Atomic Dispense & Change:** Decrement slot quantity, dispense item, compute and dispense exact change from the internal `CashRegister`, or refund if exact change cannot be made.
5. **Cancel & Refund:** User can cancel at any time before `DISPENSING` to receive a full refund of `insertedBalance`.
6. **Maintenance Mode:** Operator can restock slots, refill change denominations, and collect cash.

### Non-Functional & Unexpected-Traffic Requirements
1. **No Invalid State Transitions:** Pressing "Dispense" while `IDLE` or inserting coins during `DISPENSING` must be rejected cleanly without corrupting balance or inventory.
2. **Integer Money Only:** Represent all currency in `long` minor units (cents) to avoid floating-point rounding bugs.
3. **10x / 100x Burst (Campus / Stadium Rush or Rapid Button Mashing):**
   - Repeated `selectItem` or `dispense` taps during `DISPENSING` are idempotent/rejected via state lock.
   - Hardware sensor timeouts (e.g., jammed coil) must roll back inventory/balance or transition to `OUT_OF_SERVICE` rather than hanging the state machine forever.

---

## 2. Class Diagram (Mermaid)

```mermaid
classDiagram
    class VendingMachine {
        -VendingState currentState
        -Inventory inventory
        -CashRegister cashRegister
        -long insertedCents
        -String selectedSlot
        +insertMoney(Denomination)
        +selectSlot(String slotCode)
        +dispense()
        +cancel()
    }
    class VendingState {
        <<interface>>
        +insertMoney(VendingMachine, Denomination)
        +selectSlot(VendingMachine, String)
        +dispense(VendingMachine)
        +cancel(VendingMachine)
    }
    class IdleState
    class HasMoneyState
    class DispensingState
    class MaintenanceState
    class Inventory {
        -Map~String, ItemSlot~ slots
        +reserve(String slotCode) Item
        +release(String slotCode)
    }
    class CashRegister {
        -Map~Denomination, Integer~ drawer
        -ChangeStrategy changeStrategy
        +canMakeChange(long amount) boolean
        +dispenseChange(long amount) Map
    }
    class ChangeStrategy {
        <<interface>>
        +computeChange(long amount, Map drawer) Map
    }

    VendingMachine --> VendingState : delegates to
    VendingMachine *-- Inventory
    VendingMachine *-- CashRegister
    CashRegister --> ChangeStrategy
    VendingState <|.. IdleState
    VendingState <|.. HasMoneyState
    VendingState <|.. DispensingState
    VendingState <|.. MaintenanceState
```

*Legend:* `VendingMachine` delegates every user action to its active `VendingState`; `Inventory` and `CashRegister` encapsulate slot stock and denomination counts.

---

## 3. Interfaces & Relationships (Java Sketches)

```java
public enum Denomination {
    PENNY(1), NICKEL(5), DIME(10), QUARTER(25), DOLLAR_1(100), DOLLAR_5(500);
    private final long cents;
    Denomination(long cents) { this.cents = cents; }
    public long cents() { return cents; }
}

public record Item(String sku, String name, long priceCents) {}

public interface VendingState {
    void insertMoney(VendingMachine vm, Denomination denom);
    void selectSlot(VendingMachine vm, String slotCode);
    void dispense(VendingMachine vm);
    void cancel(VendingMachine vm);
}

public interface ChangeStrategy {
    /** Returns denomination -> count, or empty if exact change is impossible. */
    Optional<Map<Denomination, Integer>> computeChange(
        long changeCents, Map<Denomination, Integer> availableDrawer);
}

public interface HardwareDispenser {
    boolean ejectItem(String slotCode); // false if motor/IR sensor detects jam
    void ejectChange(Map<Denomination, Integer> coins);
}
```

---

## 4. Design Patterns Used & Why

| Pattern | Where Applied | Why It Fits |
| :--- | :--- | :--- |
| **State** | `VendingState` (`Idle`, `HasMoney`, `Dispensing`, `Maintenance`) | Eliminates nested `if/else` state checks; each state enforces valid transitions and rejects invalid actions locally. |
| **Strategy** | `ChangeStrategy` (`GreedyChangeStrategy`, `DpChangeStrategy`) | Swaps greedy coin-making for bounded-knapsack DP when a drawer runs out of quarters/dimes. |
| **Chain of Responsibility** | Physical coin/note ejector pipeline | Each denomination dispenser (`Dollar5Dispenser -> QuarterDispenser -> DimeDispenser -> NickelDispenser`) handles its own count and passes remainder down. |
| **Singleton / Facade** | `VendingMachine` | Exposes a clean external API (`insertMoney`, `selectSlot`, `dispense`, `cancel`) hiding inventory, cash drawer, and hardware sensor coordination. |

---

## 5. Key Flows (Sequence Diagram)

```mermaid
sequenceDiagram
    actor User
    participant VM as VendingMachine
    participant State as HasMoneyState
    participant Inv as Inventory
    participant Cash as CashRegister
    participant HW as HardwareDispenser

    User->>VM: insertMoney(QUARTER x 4)
    VM->>State: insertMoney(vm, denom)
    User->>VM: selectSlot("A1")
    VM->>State: selectSlot(vm, "A1")
    State->>Inv: checkPriceAndStock("A1")
    State->>Cash: canMakeChange(balance - price)
    alt sufficient funds & change available
        State->>VM: setState(DispensingState)
        VM->>Inv: decrement("A1")
        VM->>HW: ejectItem("A1")
        VM->>Cash: dispenseChange(changeCents)
        VM->>VM: setState(IdleState)
    else insufficient change or out of stock
        State-->>User: reject & suggest cancel/other item
    end
```

---

## 6. Core Algorithms (Pseudocode / Java)

### Bounded-Drawer Change Calculation (Greedy with DP Fallback)
Greedy fails when the drawer has `{25c: 0, 10c: 3, 5c: 1}` and needs `30c` if it were `{20c: 1, 10c: 3}` (greedy picks `20c` first and might fail if `10c` is scarce, or with non-canonical coins). Bounded DP guarantees finding exact change if any combination exists:

```java
// dp[a] = true if amount `a` (in 5-cent units or 1-cent units) is reachable
public Optional<Map<Denomination, Integer>> computeChange(
        long targetCents, Map<Denomination, Integer> drawer) {
    if (targetCents == 0) return Optional.of(Map.of());
    int target = (int) targetCents;
    int[] parentAmount = new int[target + 1];
    Denomination[] parentCoin = new Denomination[target + 1];
    Arrays.fill(parentAmount, -1);
    parentAmount[0] = 0;

    for (var entry : drawer.entrySet()) {
        int val = (int) entry.getKey().cents();
        int count = entry.getValue();
        for (int c = 0; c < count; c++) {
            for (int a = target; a >= val; a--) {
                if (parentAmount[a] == -1 && parentAmount[a - val] != -1) {
                    parentAmount[a] = a - val;
                    parentCoin[a] = entry.getKey();
                }
            }
        }
    }
    if (parentAmount[target] == -1) return Optional.empty();
    // Reconstruct denomination counts by walking parentAmount[target] -> 0
    return Optional.of(reconstruct(target, parentAmount, parentCoin));
}
```
*Complexity:* $O(K \cdot \text{targetCents})$ where $K$ is total coins considered (or $O(D \cdot \text{targetCents} \cdot \log(\text{count}))$ using binary-splitting optimization). For a typical max change `< $20` (`2000` cents, or `400` units of 5 cents), this runs in `< 100 us`.

---

## 7. Extension Points

1. **Digital / Contactless Payments (`PaymentMethod` Strategy):** Add `CardPayment` / `QrPayment` that authorizes exact `item.priceCents()` so `changeCents == 0` and bypasses `CashRegister` change checks.
2. **Cart / Multi-Item Dispense:** Replace single `selectedSlot` with `List<String> cartSlots` and reserve all items before charging.
3. **Dynamic Pricing / Happy Hour:** Inject `PricingPolicy` into `Inventory.getPrice(slotCode)` for time-based discounts or combo deals.

---

## 8. Concurrency & Thread-Safety Considerations

- **Single `ReentrantLock` on `VendingMachine`:** A physical vending machine serves one transaction at a time. Acquiring `machineLock.lock()` (with `tryLock(100ms)` for UI responsiveness) serializes `insertMoney`, `selectSlot`, `dispense`, and `cancel`.
- **Two-Phase Dispense & Rollback Invariant:**
  1. Reserve item stock + reserve change coins *in memory* before calling `HardwareDispenser.ejectItem()`.
  2. If `ejectItem()` returns `false` (motor jam / IR beam not broken), **roll back** the stock decrement, mark the slot `JAMMED`, and refund `insertedCents` so the user is never charged for an undelivered item.
- **Behavior Under 10x / 100x Load & Unexpected Traffic:**
  - **Button-Mash Storm:** If 50 rapid `dispense()` events fire from a sticky keypad or touch-screen bounce, `tryLock` + `DispensingState` drops duplicate events immediately in $O(1)$ without queuing unbounded threads.
  - **Networked Telemetry / Cashless Timeout:** If a card reader hangs during a stadium rush, enforce a strict `2s` authorization timeout and transition back to `IdleState` rather than holding `machineLock` indefinitely.

---

## 9. Test Cases

1. **Happy Path (Exact & With Change):** Insert `$1.00`, select `A1` (`$0.75`), dispense -> `A1` quantity decrements by 1, `$0.25` change ejected, state returns to `IDLE`.
2. **Insufficient Funds:** Insert `$0.25`, select `A1` (`$0.75`) -> rejected, state stays `HAS_MONEY`, balance remains `$0.25`.
3. **Exact Change Impossible:** Drawer has only `$1.00` bills; user inserts `$1.00` for `$0.75` item -> rejected before dispensing, user can `cancel()` for full `$1.00` refund.
4. **Hardware Jam Rollback:** `HardwareDispenser.ejectItem()` returns `false` -> stock is restored, slot marked `OUT_OF_ORDER`, full refund issued.
5. **Concurrent Cancel & Dispense:** Two threads call `cancel()` and `dispense()` simultaneously -> exactly one succeeds; the other sees `IdleState` and is a no-op.

---

## 10. Interview Follow-Ups

<details>
<summary>1. Why use State pattern instead of an enum + switch statement?</summary>

An `enum` + `switch` works for 3 states, but as you add `OutOfChangeState`, `CardAuthorizingState`, and `MaintenanceState`, every method (`insertMoney`, `selectSlot`, `dispense`, `cancel`, `restock`) duplicates the same `switch`. The State pattern localizes all behavior for a given state into one class (Single Responsibility & Open/Closed).

</details>

<details>
<summary>2. What if the coin acceptor counts a coin, but the user unplugs or cancels mid-dispense?</summary>

Once `DispensingState` begins hardware ejection, `cancel()` is a **no-op** (physical motor is already turning). If power is lost mid-dispense, persist a lightweight write-ahead transaction log (`PENDING_DISPENSE(slot, amount)`) to non-volatile flash before energizing the motor so recovery on reboot can reconcile stock and refund.

</details>

<details>
<summary>3. Why is bounded DP better than greedy for change-making in a vending machine?</summary>

Even with canonical US coins (`25, 10, 5, 1`), **finite drawer counts** break greedy. Example: drawer has `{25c: 1, 10c: 3, 5c: 0}` and needs `30c`. Greedy picks `25c` and fails on the remaining `5c`, whereas DP finds `10c x 3`.

</details>

<details>
<summary>4. How do you prevent the cash drawer from running out of small change?</summary>

Add a `LowChangeObserver` that emits an alert when any denomination drops below a threshold, and optionally enable an **"Exact Change Only"** mode in `HasMoneyState` when `canMakeChange` cannot cover common item prices.

</details>

<details>
<summary>5. How would you extend this to a fleet of 10,000 smart vending machines?</summary>

Keep the `VendingMachine` state machine local on the edge device (must work offline), and publish `InventoryUpdated` and `TransactionCompleted` events asynchronously via an outbox queue to a cloud inventory service.

</details>

---

**Navigation:** [Prev: 02 Elevator Control System](./02-elevator-control-system.md) | [Module Index](./README.md) | [Next: 04 In-Process Rate Limiter](./04-rate-limiter-in-process.md)
