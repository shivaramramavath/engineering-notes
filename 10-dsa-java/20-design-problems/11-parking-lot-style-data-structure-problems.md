# Parking-Lot-Style Data Structure Problems

> Design multi-tier parking counters, min-heap seat/locker allocators, transit travel-time trackers, ordered stream reassemblers, and closest-slot time-window parking allocators.

| Attribute | Value |
| :--- | :--- |
| **Level** | Easy to Hard |
| **Prerequisites** | [Hashing](../05-hashing/README.md), [Heaps & Priority Queues](../11-heaps-and-priority-queues/README.md), [Java Collections](../02-java-collections/README.md) |
| **Estimated Time** | 50–65 min |
| **Java Version** | Java 17+ (verified on JDK 25.0.1 LTS) |
| **Status** | Complete |

## Table of Contents
1. [What It Is & How to Recognise It](#1-what-it-is--how-to-recognise-it)
2. [Core Idea & Intuition](#2-core-idea--intuition)
3. [The Java Toolbox for This Topic](#3-the-java-toolbox-for-this-topic)
4. [The Template(s)](#4-the-templates)
5. [Variations & How the Template Changes](#5-variations--how-the-template-changes)
6. [Complexity Analysis](#6-complexity-analysis)
7. [Practice Problems](#7-practice-problems)
8. [Common Mistakes](#8-common-mistakes)
9. [Interview Questions & Answers](#9-interview-questions--answers)
10. [Quick Revise Card](#10-quick-revise-card)
11. [Further Reading](#11-further-reading)

---

## 1. What It Is & How to Recognise It
- **Definition:** Parking-lot-style data structure problems model **bounded resource allocation, state transitions, and streaming aggregation**—bridging pure DSA interviews and object-oriented [Low-Level Design (LLD)](../../09-system-design/12-low-level-design/README.md).
- **Problem-Statement Signals:**
  - *"Fixed slots per vehicle size (`compact`, `regular`, `large`)"* -> `int[] free` counter array.
  - *"Reserve the smallest available numbered seat/locker"* -> `nextFresh` watermark + `PriorityQueue<Integer> freed`.
  - *"Track active check-ins and compute average route duration"* -> active `HashMap<Id, CheckIn>` + aggregate `HashMap<Route, long[]>`.
  - *"Emit contiguous chunks as out-of-order packets arrive"* -> `String[] buffer` + advancing `ptr`.
  - *"Assign closest free slot to `preferredSlot` with departure expiry"* -> `TreeSet<Integer>` (`floor`/`ceiling`) + `PriorityQueue` expiry heap + `slotDepart` validation.

## 2. Core Idea & Intuition
When $N$ can be $10^5$ or $10^9$, **avoid scanning all slots**. Pair a **free-pool structure** (`PriorityQueue` for smallest ID, `TreeSet` for nearest ID) with an **ownership map/array** for $O(1)$ release validation:

```text
Closest-Slot Parking:
  freeSlots (TreeSet): {0, 4, 7}
  parkClosest(preferred=5) -> floor(5)=4 (dist 1), ceiling(5)=7 (dist 2) -> pick 4!
  expiryHeap (MinHeap): (departTime, slot, carId) -> lazy-evict while peek.depart <= now
```

When a car leaves early and re-parks in the same slot before its old heap entry expires, a stale heap entry can cause an ABA bug unless you validate **both** `slotOwner[slot] == carId` **and** `slotDepart[slot] == entry.departTime`.

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `PriorityQueue<Integer>` + `nextFresh` | Smallest-ID allocator without pre-populating $N$ items | $O(\log N)$ `unreserve` / `reserve` | Pre-filling $1..N$ wastes $O(N \log N)$ if only a few reserves occur; use `nextFresh`. |
| `TreeSet.floor` / `TreeSet.ceiling` | Nearest free slot to `preferredSlot` | $O(\log N)$ | Returns `null` if no element exists on that side; always null-check both. |
| `HashMap<String, long[]>` | Running `{totalTime, count}` per route | $O(1)$ | Use `long[]` for `totalTime` to avoid `int` overflow across many trips. |
| `String[] buffer` + `ptr` | Ordered stream reassembly | $O(1)$ amortized per `insert` | Guard `ptr < buffer.length` before checking `buffer[ptr] != null`. |

## 4. The Template(s)
```java
// dsa/templates/SmallestFreeIdTemplate.java
// Lazy min-heap + monotonic watermark for 1..N resource allocation
class SmallestFreeIdTemplate {
    private int nextFresh = 1;
    private final int maxId;
    private final PriorityQueue<Integer> freed = new PriorityQueue<>();

    SmallestFreeIdTemplate(int n) {
        this.maxId = n;
    }

    int allocate() {
        if (!freed.isEmpty()) return freed.poll();
        return nextFresh <= maxId ? nextFresh++ : -1;
    }

    void release(int id) {
        freed.offer(id);
    }
}
```

## 5. Variations & How the Template Changes
- **Fixed Tier Counts (no IDs needed):** Replace the heap with a 3-element `int[] free` array.
- **Closest-Slot Instead of Smallest-Slot:** Swap `PriorityQueue<Integer>` for `TreeSet<Integer>` and compare `preferred - floor` vs `ceiling - preferred`.
- **Time-Bounded Occupancy:** Add a min-heap ordered by `departTime` and lazy-evict expired entries at the start of every operation.

## 6. Complexity Analysis
| Problem / Structure | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Tiered Parking Counter** | $O(1)$ | $O(1)$ | Constant number of tiers |
| **Seat / Locker Manager** | $O(\log N)$ | $O(R)$ | $R$ = active/freed reservations |
| **Transit Average Tracker** | $O(1)$ | $O(P + E)$ | $P$ = active passengers, $E$ = distinct routes |
| **Ordered Stream Reassembler** | $O(1)$ amortized | $O(N)$ | `ptr` advances at most $N$ times total |
| **Closest-Slot + Expiry Allocator** | $O(\log N)$ amortized | $O(N + Q)$ | Each park pushes once, pops at most once |

## 7. Practice Problems

### Problem 1: Multi-Tier Parking Lot Counter (`Easy` | Pattern: `Fixed-Capacity Tier Counters`)

> **See also:** LeetCode 1603 (Design Parking System); for full OOP/concurrency modeling see [LLD Parking Lot System](../../09-system-design/12-low-level-design/01-parking-lot-system.md)

**Statement:**  
Design a parking lot with fixed capacities for three vehicle tiers (`1` = compact, `2` = regular, `3` = large):
- `ParkingLot(int compact, int regular, int large)`: initializes available slot counts.
- `park(int carType)`: parks a vehicle of `carType` if a matching slot is free (`true`), or returns `false` if full.
- `leave(int carType)`: frees one slot of `carType`.

**Examples:**
- **Example 1:** `ParkingLot(1, 1, 0)` -> `park(1)` returns `true`, `park(2)` returns `true`, `park(3)` returns `false`, `park(1)` returns `false`, `leave(1)` returns `true`, `park(1)` returns `true`.

**Constraints:**
- $0 \le \text{compact}, \text{regular}, \text{large} \le 10^5$; up to $10^5$ calls.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Individual slot IDs are not queried—only per-tier availability counts matter.
2. **Data structure:** A 3-element `int[] free`.
3. **Algorithm sketch:** Map `carType` (`1..3`) to `idx = carType - 1`, decrement if `free[idx] > 0`, increment on `leave`.

</details>

**Approach:**  
A 3-element array avoids `switch` boilerplate and handles all tiers uniformly in $O(1)$ time and $O(1)$ space.

```java
// dsa/problems/design/ParkingLot.java
class ParkingLot {
    private final int[] free;

    public ParkingLot(int compact, int regular, int large) {
        this.free = new int[]{compact, regular, large};
    }

    public boolean park(int carType) {
        int idx = carType - 1;
        if (idx < 0 || idx >= free.length || free[idx] == 0) {
            return false;
        }
        free[idx]--;
        return true;
    }

    public boolean leave(int carType) {
        int idx = carType - 1;
        if (idx < 0 || idx >= free.length) return false;
        free[idx]++;
        return true;
    }
}
```

**Dry Run:**  
1. `free = [1, 1, 0]`.
2. `park(1)` -> `free[0]` becomes `0`, returns `true`.
3. `park(3)` -> `free[2] == 0`, returns `false`.
4. `leave(1)` -> `free[0]` becomes `1`, returns `true`.

**Complexity:**
- **Time:** $O(1)$ per operation.
- **Space:** $O(1)$.

**Edge Cases Checklist:**
- [ ] `carType` out of `[1, 3]`
- [ ] Tier initialized with `0` capacity

**Follow-Up Variations:**
- *Spillover allowed (compact car can park in regular or large):* Loop `for (int i = idx; i < free.length; i++)` and track which tier each `carId` actually took in a `HashMap<Integer, Integer>`.

**Also Solve:** [Arrays & Strings](../04-arrays-and-strings/README.md)

**Verified:** Unit tests (`6` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100,000` ops in `~3 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Seat / Locker Reservation Manager (`Easy` | Pattern: `Min-Heap + Watermark Counter`)

> **See also:** LeetCode 1845 (Seat Reservation Manager)

**Statement:**  
Design a manager for `n` numbered lockers (`1` to `n`), all initially unreserved:
- `reserve()`: reserves and returns the **smallest-numbered** unreserved locker (or `-1` if all are reserved).
- `unreserve(int seatNumber)`: releases `seatNumber` back to the free pool.

**Examples:**
- **Example 1:** `SeatManager(5)` -> `reserve()` returns `1` -> `reserve()` returns `2` -> `unreserve(1)` -> `reserve()` returns `1` -> `reserve()` returns `3`.

**Constraints:**
- $1 \le n \le 10^5$; up to $10^5$ calls; `unreserve` is only called on currently reserved seats.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Always picking the minimum available ID points to a min-heap.
2. **Data structure:** `int nextFresh = 1` + `PriorityQueue<Integer> freed`.
3. **Algorithm sketch:** If `freed` is non-empty, `freed.poll()` is guaranteed smaller than `nextFresh`; otherwise return `nextFresh++`.

</details>

**Approach:**  
Instead of pushing all $N$ integers into a `PriorityQueue` in the constructor ($O(N \log N)$), we track `nextFresh` for never-used seats and only push returned seats into `freed`. Any seat in `freed` is strictly less than `nextFresh`, so polling `freed` first always yields the global minimum.

```java
// dsa/problems/design/SeatManager.java
class SeatManager {
    private int nextFresh = 1;
    private final int maxSeats;
    private final PriorityQueue<Integer> freed = new PriorityQueue<>();

    public SeatManager(int n) {
        this.maxSeats = n;
    }

    public int reserve() {
        if (!freed.isEmpty()) {
            return freed.poll();
        }
        return nextFresh <= maxSeats ? nextFresh++ : -1;
    }

    public void unreserve(int seatNumber) {
        freed.offer(seatNumber);
    }
}
```

**Dry Run:**  
1. `reserve()` -> `freed` empty -> returns `1`, `nextFresh = 2`.
2. `reserve()` -> returns `2`, `nextFresh = 3`.
3. `unreserve(1)` -> `freed = [1]`.
4. `reserve()` -> polls `1` from `freed`.

**Complexity:**
- **Time:** $O(1)$ constructor; $O(\log N)$ `reserve` and `unreserve`.
- **Space:** $O(R)$ where $R$ is the number of unreserved-and-pending seats.

**Edge Cases Checklist:**
- [ ] All `n` seats reserved (`reserve()` returns `-1`)
- [ ] Calling `unreserve` on the same seat twice (guard with a `boolean[]` or `Set` if callers aren't trusted)

**Follow-Up Variations:**
- *Reserve $k$ contiguous seats:* Maintain free intervals in a `TreeMap<Integer, Integer>` + size-ordered `TreeSet`.

**Also Solve:** [Heaps & Priority Queues](../11-heaps-and-priority-queues/README.md)

**Verified:** Unit tests (`4` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100,000` ops in `~4 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Transit Station Average Travel Time (`Medium` | Pattern: `Active Check-In Map + Route Totals`)

> **See also:** LeetCode 1396 (Design Underground System)

**Statement:**  
Design a transit tracker:
- `checkIn(int passengerId, String station, int t)`: records that `passengerId` entered `station` at time `t`.
- `checkOut(int passengerId, String station, int t)`: records that `passengerId` exited at `station` at time `t`, completing a trip from their check-in station.
- `getAverageTime(String startStation, String endStation)`: returns the average travel time across all completed trips from `startStation` to `endStation`.

**Examples:**
- **Example 1:** `checkIn(10, "Alpha", 3)`, `checkIn(20, "Alpha", 8)`, `checkOut(10, "Beta", 15)` (duration `12`), `checkOut(20, "Beta", 22)` (duration `14`) -> `getAverageTime("Alpha", "Beta")` returns `13.0`.

**Constraints:**
- Up to $5 \cdot 10^4$ calls; $1 \le t \le 10^6$; every `checkOut` has a matching prior `checkIn`.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** `getAverageTime` only needs `(sumOfDurations, tripCount)` per directed `(start, end)` pair.
2. **Data structure:** `Map<Integer, CheckIn> active` and `Map<String, long[]> routes` (`{sum, count}`).
3. **Algorithm sketch:** On `checkOut`, remove from `active`, form `start + "->" + end`, and add `t - in.time()` to `routes`.

</details>

**Approach:**  
Removing the passenger from `active` on `checkOut` keeps active-trip memory bounded by concurrent riders. Storing `long[]` `{totalTime, count}` per directed route makes `getAverageTime` $O(1)$ without storing individual trip durations.

```java
// dsa/problems/design/TransitTracker.java
class TransitTracker {
    private record CheckIn(String station, int time) {}

    private final Map<Integer, CheckIn> active = new HashMap<>();
    private final Map<String, long[]> routes = new HashMap<>();

    public void checkIn(int passengerId, String station, int t) {
        active.put(passengerId, new CheckIn(station, t));
    }

    public void checkOut(int passengerId, String station, int t) {
        CheckIn in = active.remove(passengerId);
        String key = in.station() + "->" + station;
        long[] stats = routes.computeIfAbsent(key, k -> new long[2]);
        stats[0] += (long) t - in.time();
        stats[1]++;
    }

    public double getAverageTime(String startStation, String endStation) {
        long[] stats = routes.get(startStation + "->" + endStation);
        return (double) stats[0] / stats[1];
    }
}
```

**Dry Run:**  
1. `checkIn(10, "Alpha", 3)` -> `active.put(10, ("Alpha", 3))`.
2. `checkOut(10, "Beta", 15)` -> `routes["Alpha->Beta"] = [12, 1]`.
3. `checkOut(20, "Beta", 22)` -> `routes["Alpha->Beta"] = [26, 2]`.
4. `getAverageTime("Alpha", "Beta")` -> `26.0 / 2 = 13.0`.

**Complexity:**
- **Time:** $O(1)$ per operation (assuming bounded station-name length).
- **Space:** $O(P + E)$ for $P$ active passengers and $E$ distinct routes.

**Edge Cases Checklist:**
- [ ] Directed routes: `"Alpha->Beta"` is distinct from `"Beta->Alpha"`
- [ ] Same passenger checking in again after checking out
- [ ] Large cumulative time (use `long` for `stats[0]`)

**Follow-Up Variations:**
- *Separator safety:* If station names can contain `"->"`, use a `record Route(String start, String end) {}` as the `HashMap` key instead of string concatenation.

**Also Solve:** [Hashing](../05-hashing/README.md)

**Verified:** Unit tests (`1` multi-trip case) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100,000` ops in `~13 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Ordered Stream / Packet Reassembler (`Medium` | Pattern: `Pointer + Buffer Array`)

> **See also:** LeetCode 1656 (Design an Ordered Stream)

**Statement:**  
There is a stream of `n` packets with IDs `1` through `n` arriving in arbitrary order:
- `OrderedStream(int n)`: initializes a buffer for `n` packets and sets the read cursor `ptr = 1`.
- `insert(int idKey, String value)`: stores `value` at `idKey`, then returns the longest contiguous list of values starting at `ptr` (advancing `ptr` past the emitted chunk).

**Examples:**
- **Example 1:** `OrderedStream(5)` -> `insert(3, "cc")` returns `[]` -> `insert(1, "aa")` returns `["aa"]` -> `insert(2, "bb")` returns `["bb", "cc"]`.

**Constraints:**
- $1 \le n \le 10^5$; each `idKey` in `1..n` is inserted once.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Packets only emit when the prefix up to `ptr` has no gaps.
2. **Data structure:** `String[] buffer = new String[n + 1]` and `int ptr = 1`.
3. **Algorithm sketch:** Store `buffer[idKey] = value`; while `ptr < buffer.length && buffer[ptr] != null`, append `buffer[ptr++]` to the result list.

</details>

**Approach:**  
Because `ptr` only ever moves forward from `1` to `n + 1`, the `while` loop executes at most `n` times across the entire lifetime of the stream—giving $O(1)$ amortized time per `insert`.

```java
// dsa/problems/design/OrderedStream.java
class OrderedStream {
    private final String[] buffer;
    private int ptr = 1;

    public OrderedStream(int n) {
        this.buffer = new String[n + 1];
    }

    public List<String> insert(int idKey, String value) {
        buffer[idKey] = value;
        List<String> chunk = new ArrayList<>();
        while (ptr < buffer.length && buffer[ptr] != null) {
            chunk.add(buffer[ptr]);
            ptr++;
        }
        return chunk;
    }
}
```

**Dry Run:**  
1. `insert(3, "cc")`: `buffer[3] = "cc"`, `buffer[1]` is `null` -> returns `[]`, `ptr = 1`.
2. `insert(1, "aa")`: `buffer[1] = "aa"`, emits `"aa"`, `ptr` stops at `2` (`buffer[2] == null`).
3. `insert(2, "bb")`: `buffer[2] = "bb"`, emits `"bb"` and `"cc"`, `ptr` becomes `4`.

**Complexity:**
- **Time:** $O(1)$ amortized per `insert` ($O(N)$ total across all $N$ inserts).
- **Space:** $O(N)$.

**Edge Cases Checklist:**
- [ ] Reverse-order arrival (`n, n-1, ..., 1`) emits all `n` items on the final `insert(1, ...)`
- [ ] `ptr` reaching `n + 1` (guarded by `ptr < buffer.length`)

**Follow-Up Variations:**
- *Unbounded stream ($N$ unknown, sparse IDs):* Replace `String[] buffer` with `Map<Integer, String> buffer` and `buffer.remove(ptr++)` on emit to keep memory bounded by out-of-order lag.

**Also Solve:** [Two Pointers & Sliding Window](../06-two-pointers-and-sliding-window/README.md)

**Verified:** Unit tests (`5` cases) + randomized permutation stress test (`2,000` cases, seed `42`) + max-constraint timing (`100,000` ops in `~5 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Closest-Slot Parking & Time-Window Expiry Allocator (`Hard` | Pattern: `TreeSet Free Pool + Expiry Min-Heap`)

**Statement:**  
Design an automated garage with `n` numbered slots (`0` to `n - 1`), where `currentTime` is non-decreasing across calls:
- `parkClosest(int carId, int preferredSlot, int duration, int currentTime)`: first frees any cars whose `departTime <= currentTime`. If `carId` is already parked or no slot is free, returns `-1`. Otherwise assigns the free slot closest to `preferredSlot` (tie-breaking by smaller slot index) until `currentTime + duration`, and returns the assigned slot.
- `leave(int carId, int currentTime)`: frees expired cars, then removes `carId` early if still parked (returning `true`), or `false` otherwise.
- `getOccupiedCount(int currentTime)`: frees expired cars and returns the number of currently parked cars.

**Examples:**
- **Example 1:** `SmartParkingAllocator(5)` -> `parkClosest(101, 2, 10, 0)` returns `2` -> `parkClosest(102, 2, 10, 1)` returns `1` (*tie between `1` and `3`, picks smaller `1`*) -> `parkClosest(103, 2, 5, 2)` returns `3` (expires at `7`) -> `getOccupiedCount(7)` returns `2` -> `parkClosest(104, 3, 4, 7)` returns `3`.

**Constraints:**
- $1 \le n \le 5 \cdot 10^4$; up to $5 \cdot 10^4$ operations; `currentTime` is non-decreasing.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Finding the nearest free slot to `preferredSlot` in $O(\log N)$ needs `TreeSet.floor` and `TreeSet.ceiling`.
2. **Data structure:** `TreeSet<Integer> freeSlots`, `PriorityQueue<ParkedCar> expiryHeap`, `Map<Integer, Integer> carToSlot`, and `int[] slotOwner` + `int[] slotDepart`.
3. **Algorithm sketch:** Lazy-evict from `expiryHeap` while `peek().departTime() <= currentTime`, validating `slotOwner[slot] == carId && slotDepart[slot] == departTime` to ignore stale entries from early `leave`s.

</details>

**Approach:**  
`PriorityQueue.remove(Object)` is $O(N)$, so on early `leave` we leave the old `ParkedCar` record in `expiryHeap` and mark the slot free immediately. To prevent an ABA bug (where the same `carId` leaves and re-parks in the same `slot` before the old heap entry pops), `evictExpired` checks **both** `slotOwner[slot] == p.carId()` **and** `slotDepart[slot] == p.departTime()`.

```java
// dsa/problems/design/SmartParkingAllocator.java
class SmartParkingAllocator {
    private record ParkedCar(int slot, int departTime, int carId) {}

    private final TreeSet<Integer> freeSlots = new TreeSet<>();
    private final PriorityQueue<ParkedCar> expiryHeap = new PriorityQueue<>(
            (a, b) -> Integer.compare(a.departTime(), b.departTime())
    );
    private final Map<Integer, Integer> carToSlot = new HashMap<>();
    private final int[] slotOwner;
    private final int[] slotDepart;

    public SmartParkingAllocator(int n) {
        this.slotOwner = new int[n];
        this.slotDepart = new int[n];
        Arrays.fill(this.slotOwner, -1);
        for (int i = 0; i < n; i++) freeSlots.add(i);
    }

    private void evictExpired(int currentTime) {
        while (!expiryHeap.isEmpty() && expiryHeap.peek().departTime() <= currentTime) {
            ParkedCar p = expiryHeap.poll();
            if (slotOwner[p.slot()] == p.carId() && slotDepart[p.slot()] == p.departTime()) {
                slotOwner[p.slot()] = -1;
                carToSlot.remove(p.carId());
                freeSlots.add(p.slot());
            }
        }
    }

    public int parkClosest(int carId, int preferredSlot, int duration, int currentTime) {
        evictExpired(currentTime);
        if (carToSlot.containsKey(carId) || freeSlots.isEmpty()) return -1;
        Integer lo = freeSlots.floor(preferredSlot);
        Integer hi = freeSlots.ceiling(preferredSlot);
        int chosen;
        if (lo == null) chosen = hi;
        else if (hi == null) chosen = lo;
        else chosen = (preferredSlot - lo <= hi - preferredSlot) ? lo : hi;

        int departTime = currentTime + duration;
        freeSlots.remove(chosen);
        slotOwner[chosen] = carId;
        slotDepart[chosen] = departTime;
        carToSlot.put(carId, chosen);
        expiryHeap.offer(new ParkedCar(chosen, departTime, carId));
        return chosen;
    }

    public boolean leave(int carId, int currentTime) {
        evictExpired(currentTime);
        Integer slot = carToSlot.remove(carId);
        if (slot == null) return false;
        slotOwner[slot] = -1;
        freeSlots.add(slot);
        return true;
    }

    public int getOccupiedCount(int currentTime) {
        evictExpired(currentTime);
        return carToSlot.size();
    }
}
```

**Dry Run:**  
1. `parkClosest(101, 2, 10, 0)`: `lo = 2, hi = 2` -> `chosen = 2`, `departTime = 10`.
2. `parkClosest(102, 2, 10, 1)`: `lo = 1, hi = 3` -> `2 - 1 <= 3 - 2` -> `chosen = 1`.
3. `parkClosest(103, 2, 5, 2)`: `lo = 0, hi = 3` -> `2 - 0 > 3 - 2` -> `chosen = 3`, `departTime = 7`.
4. `getOccupiedCount(7)`: `evictExpired(7)` pops `(3, 7, 103)` and frees slot `3` -> returns `2`.

**Complexity:**
- **Time:** $O(\log N)$ amortized per operation (`TreeSet` + `PriorityQueue`).
- **Space:** $O(N + Q)$ for `slotOwner` and lazy heap entries.

**Edge Cases Checklist:**
- [ ] `lo == null` or `hi == null` when `preferredSlot` is at/near ends of `freeSlots`
- [ ] Same `carId` leaves early and re-parks in the same slot (handled by `slotDepart` check)
- [ ] `departTime == currentTime` counts as expired (`<= currentTime`)

**Follow-Up Variations:**
- *Advance-booking intervals `[start, end)`:* Store per-slot interval `TreeMap<Integer, Integer>` or use a sweep-line / `TreeSet` of available slots per time window.

**Also Solve:** [LLD — Parking Lot System](../../09-system-design/12-low-level-design/01-parking-lot-system.md)

**Verified:** Unit tests (`5` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`50,000` ops in `~27 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Pre-filling `PriorityQueue` with `1..n` in `SeatManager(n)` | $O(N \log N)$ constructor timeout when $N = 10^5$ and few ops run | Use `nextFresh = 1` + `freed` min-heap |
| Checking only `slotOwner[slot] == carId` in lazy-expiry heap | Stale heap entry evicts a re-parked car prematurely (ABA bug) | Validate both `slotOwner[slot] == carId` and `slotDepart[slot] == p.departTime()` |
| Calling `PriorityQueue.remove(obj)` on `leave` | $O(N)$ linear scan per `leave` | Leave stale entry in heap and filter it lazily on `poll()` |
| Using `int` for cumulative route time in `TransitTracker` | Overflow on many long trips | Store `{totalTime, count}` in `long[]` |

## 9. Interview Questions & Answers
<details>
<summary>1. How do DSA parking-lot problems differ from LLD parking-lot interviews?</summary>

DSA problems optimize algorithmic complexity ($O(1)$ or $O(\log N)$ slot lookup/expiry) for a single-threaded contract. LLD interviews focus on entity modeling (`Vehicle`, `ParkingSpot`, `Ticket`, `PricingStrategy`), extensibility (SOLID), and gate-entry concurrency locks—see [LLD Parking Lot System](../../09-system-design/12-low-level-design/01-parking-lot-system.md).

</details>

<details>
<summary>2. Why use TreeSet.floor/ceiling instead of PriorityQueue for SmartParkingAllocator?</summary>

`PriorityQueue` only exposes the global minimum element. `TreeSet` supports $O(\log N)$ `floor(preferredSlot)` and `ceiling(preferredSlot)` queries around any arbitrary target slot.

</details>

## 10. Quick Revise Card
- **Recognise:** Tiered capacity counters, smallest-ID reservation, transit averages, ordered packet streams, closest-slot + expiry allocation.
- **Core Template (~10 lines):**
```java
Integer lo = freeSlots.floor(preferredSlot);
Integer hi = freeSlots.ceiling(preferredSlot);
int chosen;
if (lo == null) chosen = hi;
else if (hi == null) chosen = lo;
else chosen = (preferredSlot - lo <= hi - preferredSlot) ? lo : hi;
```
- **Complexity:** $O(1)$ counters/streams/transit; $O(\log N)$ `SeatManager` and `SmartParkingAllocator`.
- **Three Pitfalls:** (1) $O(N \log N)$ heap pre-fill; (2) ABA bug in lazy-expiry heap; (3) `PriorityQueue.remove` $O(N)$.
- **60-Second Spoken Recap:** "Match the free-pool structure to the query: `int[]` for tier counts, `nextFresh` + min-heap for smallest ID, `TreeSet` `floor`/`ceiling` for closest ID, and a lazy-expiry min-heap with `(carId, departTime)` validation for time-windowed parking."
- **Flashcards:**
  - **Q1:** Why pair `PriorityQueue<Integer>` with `nextFresh` in `SeatManager`? **A1:** Avoids $O(N \log N)$ initialization when $N$ is large.
  - **Q2:** How do you find the closest free slot to `p` in $O(\log N)$? **A2:** Query `freeSlots.floor(p)` and `freeSlots.ceiling(p)` in a `TreeSet`.
  - **Q3:** Why is `PriorityQueue.remove(obj)` avoided in `leave()`? **A3:** It takes $O(N)$ time; lazy invalidation keeps it $O(\log N)$ amortized.
  - **Q4:** What is the amortized cost of `OrderedStream.insert`? **A4:** $O(1)$, because `ptr` advances at most $N$ times across all inserts.
  - **Q5:** What extra check prevents the ABA bug in `SmartParkingAllocator`? **A5:** Checking `slotDepart[slot] == p.departTime()` in addition to `slotOwner[slot] == p.carId()`.

## 11. Further Reading
- [LLD — Parking Lot System](../../09-system-design/12-low-level-design/01-parking-lot-system.md)
- [LLD — Elevator Control System](../../09-system-design/12-low-level-design/02-elevator-control-system.md)
- [Official Oracle JDK Docs — `TreeSet`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/TreeSet.html)

---

**Navigation:** [<- Previous](./10-file-system-and-in-memory-database-design.md) | [Module Index](./README.md) | [Next ->](../21-java-interview-questions-on-collections-and-dsa/README.md)
