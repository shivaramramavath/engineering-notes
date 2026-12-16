# Hit Counter & Rate Limiter Design

> Track event counts and enforce per-client request quotas over rolling time windows using circular buffers, monotonic queues, and lazy token-bucket refill.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [Hashing & Maps](../05-hashing/README.md), [Stacks & Queues](../10-stacks-and-queues/README.md), [Sliding Window](../06-two-pointers-and-sliding-window/README.md) |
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
- **Definition:** Hit counters and rate limiters are stateful data structures that record timestamped events and answer either *"how many events occurred in the last $W$ time units?"* or *"should this request be admitted under a quota?"*.
- **Problem-Statement Signals:**
  - *"Count hits in the past 5 minutes / $W$ seconds"* -> circular bucket array indexed by `timestamp % W`.
  - *"Allow at most $K$ requests per client in any rolling $W$-second window"* -> per-client `ArrayDeque<Integer>` evicting expired timestamps from the front.
  - *"Allow bursts up to $C$ with steady refill rate $r$ tokens/sec"* -> lazy token bucket storing `(tokensScaled, lastUpdatedMs)` per client.
  - *"Timestamps are non-decreasing and $N \le 10^5$"* -> amortized $O(1)$ per operation is required; scanning all historical events on every query will TLE.

> **LLD Cross-Link:** For concurrency, lock-free CAS token buckets, striped sliding windows, and SOLID abstractions in production services, see [In-Process Rate Limiter](../../09-system-design/12-low-level-design/04-rate-limiter-in-process.md).

## 2. Core Idea & Intuition
Three core mechanisms cover almost every single-node hit-counter and rate-limiter problem:

1. **Circular Bucket Array (Fixed Window Size $W$):** Map each second `t` to slot `t % W`. Store two arrays: `times[W]` and `hits[W]`. When `times[idx] != t`, the slot holds stale data from an earlier cycle, so reset `times[idx] = t` and `hits[idx] = 1`; otherwise increment `hits[idx]`. Querying sums only slots where `timestamp - times[i] < W`.
2. **Sliding-Window Log (`ArrayDeque`):** Keep exact timestamps of accepted requests in chronological order. On each call at `t`, pop all entries from the head with `entry <= t - W`. If `deque.size() < limit`, append `t` and admit; otherwise reject.
3. **Lazy Token Bucket (Integer-Scaled Arithmetic):** Instead of a background timer thread, compute newly accrued tokens on demand when a request arrives: `added = (nowMs - lastMs) * ratePerSec` (using `tokens * 1000` to avoid floating-point rounding drift).

```text
Sliding-Window Log (limit = 3, window = 5):
t=1 -> [1]         size 1 < 3 -> ALLOW
t=2 -> [1, 2]      size 2 < 3 -> ALLOW
t=4 -> [1, 2, 4]   size 3 == 3 -> ALLOW
t=5 -> [1, 2, 4]   cutoff = 5-5 = 0; none expired; size 3 >= 3 -> DENY
t=7 -> [4]         cutoff = 7-5 = 2; pop 1, 2; size 1 < 3 -> push 7 -> ALLOW
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `int[] times, hits` | Circular bucket ring for bounded integer windows | $O(1)$ write, $O(W)$ read | Fails if timestamps are non-integer or $W$ is huge ($10^9$). |
| `ArrayDeque<Integer>` | Monotonic sliding-window timestamp log | $O(1)$ amortized | Never use `Stack` or `LinkedList`; watch `Integer` boxing if $N$ is massive. |
| `HashMap<String, ...>` | Per-client state isolation | $O(1)$ expected | Idle clients leak memory unless periodically evicted or bounded. |
| `long` fixed-point | Exact fractional token refill (`tokens * 1000`) | $O(1)$ | `double` accumulates precision error over millions of refills. |

## 4. The Template(s)
```java
// dsa/templates/SlidingWindowLimiterTemplate.java
public final class SlidingWindowLimiterTemplate {
    private final int limit;
    private final int window;
    private final java.util.Map<String, java.util.ArrayDeque<Integer>> logs = new java.util.HashMap<>();

    public SlidingWindowLimiterTemplate(int limit, int window) {
        this.limit = limit;
        this.window = window;
    }

    public boolean allow(String clientId, int timestamp) {
        var q = logs.computeIfAbsent(clientId, k -> new java.util.ArrayDeque<>());
        int cutoff = timestamp - window;
        while (!q.isEmpty() && q.peekFirst() <= cutoff) {
            q.pollFirst();
        }
        if (q.size() >= limit) return false;
        q.offerLast(timestamp);
        return true;
    }
}
```

## 5. Variations & How the Template Changes
- **Fixed Window Counter (`t % W`):** Replace the `ArrayDeque` with `int[W]` arrays when timestamps are integer seconds and $W$ is small (e.g., `300`).
- **Token Bucket:** Replace the `ArrayDeque` with `long[2]{tokensScaled, lastMs}` when smooth burst capacity + steady refill is needed instead of a hard window boundary.
- **Weighted Requests:** Store `long[]{timestamp, weight}` in the `ArrayDeque` and maintain a running `long totalWeight` per client.
- **Multi-Tier + Cooldown:** Maintain two `ArrayDeque`s per user (burst window + daily window) plus a `bannedUntil` timestamp.

## 6. Complexity Analysis
| Variant | Time (Record / Allow) | Time (Query) | Space | Notes |
| :--- | :---: | :---: | :---: | :--- |
| **Circular Bucket (`W`)** | $O(1)$ | $O(W)$ | $O(W)$ | $O(1)$ space independent of hit volume |
| **Sliding-Window Log** | $O(1)$ amortized | $O(1)$ amortized | $O(U \cdot K)$ | $U$ clients, $K$ active requests per window |
| **Lazy Token Bucket** | $O(1)$ | — | $O(U)$ | Constant memory per active client |

## 7. Practice Problems

### Problem 1: Fixed-Window Hit Counter (`Easy` | Pattern: `Circular Buffer / Sliding Window`)

> **See also:** Design Hit Counter (LC 362)

**Statement:**  
Design a hit counter that records events arriving at non-decreasing integer second timestamps and reports how many events occurred strictly within the last `window` seconds ending at `timestamp` — i.e., in the half-open interval `(timestamp - window, timestamp]`.

**Examples:**
- **Example 1 (`window = 300`):** `recordHit(1)`, `recordHit(2)`, `recordHit(3)`, `countHits(4)` -> `3` (*Explanation: All three hits lie in `(-296, 4]`.*)
- **Example 2 (`window = 300`):** continuing from Example 1, `recordHit(300)` -> `countHits(300)` -> `4`; `countHits(301)` -> `3` (*Explanation: Hit at `t=1` falls outside `(1, 301]`.*)

**Constraints:**
- $1 \le \text{window} \le 10^4$
- $1 \le \text{timestamp} \le 2 \cdot 10^9$, non-decreasing across calls
- Up to $10^5$ calls

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Fixed-size rolling integer window `window` with non-decreasing timestamps.
2. **Data structure:** Two arrays `times[window]` and `hits[window]` indexed by `timestamp % window`.
3. **Algorithm sketch:** On `recordHit(t)`, if `times[t % W] != t`, overwrite `times[idx] = t` and reset `hits[idx] = 1`; else increment `hits[idx]`. On `countHits(t)`, sum `hits[i]` for all slots with `times[i] > 0 && t - times[i] < W`.

</details>

**Approach:**  
Because timestamps are integer seconds and we only care about the last `window` seconds, at most `window` distinct timestamps are active at any instant. Mapping `timestamp % window` into a fixed ring buffer overwrites expired buckets lazily on write and scans at most `window` buckets on read, keeping space $O(\text{window})$ even if millions of hits occur at the same second.

```java
// dsa/problems/Design/HitCounter.java
public final class HitCounter {
    private final int window;
    private final int[] times;
    private final int[] hits;

    public HitCounter(int window) {
        this.window = window;
        this.times = new int[window];
        this.hits = new int[window];
    }

    public void recordHit(int timestamp) {
        int idx = timestamp % window;
        if (times[idx] != timestamp) {
            times[idx] = timestamp;
            hits[idx] = 1;
        } else {
            hits[idx]++;
        }
    }

    public int countHits(int timestamp) {
        int total = 0;
        for (int i = 0; i < window; i++) {
            if (times[i] > 0 && timestamp - times[i] < window) {
                total += hits[i];
            }
        }
        return total;
    }
}
```

**Dry Run:**  
With `window = 300`:
- `recordHit(1)`: `idx = 1`, `times[1] = 1, hits[1] = 1`.
- `recordHit(300)`: `idx = 0`, `times[0] = 300, hits[0] = 1`.
- `countHits(301)`: `301 - times[1] = 300` (not `< 300`, skipped), `301 - times[0] = 1 < 300` (included) -> returns remaining valid hits.

**Complexity:**
- **Time:** $O(1)$ for `recordHit`, $O(\text{window})$ for `countHits`.
- **Space:** $O(\text{window})$.

**Edge Cases Checklist:**
- [ ] Multiple hits at the exact same timestamp (`times[idx] == timestamp`)
- [ ] Large gap between hits (`timestamp` jumps by $> \text{window}$)
- [ ] Query at `timestamp == window` vs `timestamp == window + 1` (boundary inclusivity)

**Follow-Up Variations:**
- *High-frequency `countHits` with rare `recordHit`:* Maintain a running `total` and evict expired slots lazily using a pointer or `ArrayDeque`.

**Also Solve:** [Sliding Window Templates](../06-two-pointers-and-sliding-window/README.md)

**Verified:** Unit tests (3 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~1 ms` for 100k ops, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Per-Client Sliding-Window Log Rate Limiter (`Easy` | Pattern: `Queue / Deque`)

> **See also:** Logger Rate Limiter (LC 359, generalized to K requests per window)

**Statement:**  
Design a rate limiter initialized with `limit` and `window`. Each call `allowRequest(clientId, timestamp)` receives a client identifier and a non-decreasing integer timestamp. Return `true` if `clientId` has had fewer than `limit` accepted requests in `(timestamp - window, timestamp]` (and record this request); otherwise return `false` without recording it.

**Examples:**
- **Example 1 (`limit = 2, window = 5`):** `allowRequest("a", 1)` -> `true`, `allowRequest("a", 3)` -> `true`, `allowRequest("a", 5)` -> `false` (*Explanation: Both `1` and `3` are inside `(0, 5]`.*)
- **Example 2:** Continuing Example 1, `allowRequest("a", 6)` -> `true` (*Explanation: `1 <= 6 - 5`, so `1` expires and only `3` remains.*)

**Constraints:**
- $1 \le \text{limit} \le 10^4$, $1 \le \text{window} \le 10^9$
- Timestamps are non-decreasing globally
- Up to $10^5$ calls

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Exact rolling window per client with large `window` ($10^9$).
2. **Data structure:** `HashMap<String, ArrayDeque<Integer>>`.
3. **Algorithm sketch:** Evict `q.peekFirst() <= timestamp - window`, then check `q.size() < limit`.

</details>

**Approach:**  
A circular array of size `window` is infeasible when `window` reaches $10^9$. Storing accepted timestamps in a per-client `ArrayDeque` uses space proportional only to `limit` per active client, and each timestamp is enqueued and dequeued at most once.

```java
// dsa/problems/Design/SlidingWindowRateLimiter.java
import java.util.*;

public final class SlidingWindowRateLimiter {
    private final int limit;
    private final int window;
    private final Map<String, ArrayDeque<Integer>> logs = new HashMap<>();

    public SlidingWindowRateLimiter(int limit, int window) {
        this.limit = limit;
        this.window = window;
    }

    public boolean allowRequest(String clientId, int timestamp) {
        ArrayDeque<Integer> q = logs.computeIfAbsent(clientId, k -> new ArrayDeque<>());
        int cutoff = timestamp - window;
        while (!q.isEmpty() && q.peekFirst() <= cutoff) {
            q.pollFirst();
        }
        if (q.size() >= limit) return false;
        q.offerLast(timestamp);
        return true;
    }
}
```

**Dry Run:**  
`limit = 2, window = 5`:
- `("a", 1)`: `cutoff = -4`, `q = [1]` -> `true`
- `("a", 3)`: `cutoff = -2`, `q = [1, 3]` -> `true`
- `("a", 5)`: `cutoff = 0`, `q = [1, 3]`, `size == 2` -> `false`
- `("a", 6)`: `cutoff = 1`, poll `1`, `q = [3]`, push `6` -> `q = [3, 6]` -> `true`

**Complexity:**
- **Time:** $O(1)$ amortized per call (each accepted timestamp is added once and removed once).
- **Space:** $O(U \cdot \text{limit})$ where $U$ is the number of active clients.

**Edge Cases Checklist:**
- [ ] Rejected requests must NOT be added to the deque
- [ ] Multiple distinct clients do not interfere with each other
- [ ] `timestamp - window` can be negative at early timestamps (valid because `q.peekFirst() >= 0`)

**Follow-Up Variations:**
- *Memory-bounded client map:* Evict idle clients with an LRU map or periodic sweep if millions of one-off clients appear.

**Also Solve:** [Stacks & Queues Templates](../10-stacks-and-queues/README.md)

**Verified:** Unit tests (4 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~10 ms` for 100k ops, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Token Bucket Traffic Shaper (`Medium` | Pattern: `Lazy Refill / Simulation`)

**Statement:**  
Design a per-client token bucket rate limiter with integer `capacity` and `refillPerSecond`. Every new client starts with a full bucket (`capacity` tokens). Calling `allow(clientId, tokensNeeded, timestampMillis)` refills the bucket proportionally to elapsed milliseconds since the client's last request (capped at `capacity`), and if at least `tokensNeeded` tokens are available, deducts them and returns `true`; otherwise leaves the remaining tokens untouched and returns `false`.

**Examples:**
- **Example 1 (`capacity = 5, refillPerSecond = 2`):** `allow("u1", 3, 0)` -> `true` (remaining: `2.0`); `allow("u1", 3, 500)` -> `true` (*Explanation: `500 ms` refills `1.0` token to `3.0`, then `3` are consumed, leaving `0.0`.*)
- **Example 2:** Continuing Example 1, `allow("u1", 1, 500)` -> `false` (*Explanation: `0.0 < 1`.*)

**Constraints:**
- $1 \le \text{capacity}, \text{refillPerSecond} \le 10^5$
- $0 \le \text{timestampMillis} \le 10^{12}$, non-decreasing
- $1 \le \text{tokensNeeded} \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Continuous refill over millisecond timestamps without a background thread.
2. **Data structure:** `HashMap<String, long[]>` storing `{tokensMilliUnits, lastTimestampMs}` per client.
3. **Algorithm sketch:** Scale tokens by `1000` so `1 token = 1000` units. Then `elapsedMs * refillPerSecond` is the exact integer number of milli-tokens added!

</details>

**Approach:**  
Using `double` for fractional token refill introduces floating-point drift on boundary comparisons (e.g., `2.9999999999999996 < 3.0`). Scaling tokens by `1000` (`1 token = 1000` milli-tokens) turns `elapsedMs * (refillPerSecond / 1000.0)` into exact `long` integer arithmetic: `elapsedMs * refillPerSecond`.

```java
// dsa/problems/Design/TokenBucketLimiter.java
import java.util.*;

public final class TokenBucketLimiter {
    private final long capacityScaled;
    private final long ratePerSec;
    private final Map<String, long[]> buckets = new HashMap<>();

    public TokenBucketLimiter(int capacity, int refillPerSecond) {
        this.capacityScaled = capacity * 1000L;
        this.ratePerSec = refillPerSecond;
    }

    public boolean allow(String clientId, int tokensNeeded, long timestampMillis) {
        long neededScaled = tokensNeeded * 1000L;
        long[] state = buckets.get(clientId);
        if (state == null) {
            state = new long[]{capacityScaled, timestampMillis};
            buckets.put(clientId, state);
        } else {
            long elapsedMs = timestampMillis - state[1];
            if (elapsedMs > 0) {
                long added = elapsedMs * ratePerSec;
                state[0] = Math.min(capacityScaled, state[0] + added);
                state[1] = timestampMillis;
            }
        }
        if (state[0] < neededScaled) return false;
        state[0] -= neededScaled;
        return true;
    }
}
```

**Dry Run:**  
`capacity = 5 (5000), rate = 2`:
- `("u1", 3, 0)`: new client -> `state = {5000, 0}`, `5000 >= 3000` -> `state = {2000, 0}`, returns `true`.
- `("u1", 3, 500)`: `elapsed = 500`, `added = 500 * 2 = 1000`, `state = {3000, 500}`, `3000 >= 3000` -> `state = {0, 500}`, returns `true`.
- `("u1", 1, 500)`: `elapsed = 0`, `0 < 1000` -> returns `false`.

**Complexity:**
- **Time:** $O(1)$ per call.
- **Space:** $O(U)$ for $U$ distinct clients.

**Edge Cases Checklist:**
- [ ] `tokensNeeded > capacity` (always returns `false`, must not corrupt `state[0]`)
- [ ] `elapsedMs * ratePerSec` overflow if `elapsedMs` is huge — cap `elapsedMs` or check `added` against `capacityScaled`
- [ ] Multiple calls at the exact same `timestampMillis` (`elapsedMs == 0`)

**Follow-Up Variations:**
- *Concurrent access:* Wrap per-client `state` update in `ConcurrentHashMap.compute` or use an `AtomicLong` CAS loop packing `(tokens, lastTs)`.

**Also Solve:** [In-Process Rate Limiter (LLD)](../../09-system-design/12-low-level-design/04-rate-limiter-in-process.md)

**Verified:** Unit tests (3 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~9 ms` for 100k ops, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Burst-Weighted Sliding-Window Counter (`Medium` | Pattern: `Deque + Running Sum`)

**Statement:**  
Design a rate limiter for batch APIs where each request carries an integer `weight` (cost). Initialize with `maxWeight` and `window`. A call `allowWeighted(clientId, weight, timestamp)` is admitted if and only if adding `weight` keeps the total weight of all accepted requests for `clientId` in `(timestamp - window, timestamp]` at most `maxWeight`.

**Examples:**
- **Example 1 (`maxWeight = 10, window = 5`):** `allowWeighted("c1", 6, 1)` -> `true` (sum `6`), `allowWeighted("c1", 5, 3)` -> `false` (would be `11 > 10`), `allowWeighted("c1", 4, 3)` -> `true` (sum `10`).
- **Example 2:** Continuing Example 1, `allowWeighted("c1", 6, 6)` -> `true` (*Explanation: Request at `t=1` (weight `6`) expires at `t=6`, leaving `4 + 6 = 10 <= 10`.*)

**Constraints:**
- $1 \le \text{maxWeight} \le 10^9$, $1 \le \text{window} \le 10^9$
- $1 \le \text{weight} \le 10^9$, non-decreasing timestamps

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Sliding-window log where entries contribute variable weights instead of `1`.
2. **Data structure:** `HashMap<String, ArrayDeque<long[]>>` storing `{timestamp, weight}` plus `HashMap<String, Long>` for the running sum.
3. **Algorithm sketch:** Evict expired `{ts, wt}` pairs from the front while subtracting `wt` from `total`. Check `total + weight <= maxWeight` using `long` to avoid overflow.

</details>

**Approach:**  
Maintain both an `ArrayDeque<long[]>` of `(timestamp, weight)` entries and a running `long` total per client. Evicting expired entries updates the running sum in $O(1)$ per entry, avoiding an $O(\text{window})$ scan on every request.

```java
// dsa/problems/Design/WeightedWindowLimiter.java
import java.util.*;

public final class WeightedWindowLimiter {
    private final long maxWeight;
    private final int window;
    private final Map<String, ArrayDeque<long[]>> queues = new HashMap<>();
    private final Map<String, Long> totals = new HashMap<>();

    public WeightedWindowLimiter(long maxWeight, int window) {
        this.maxWeight = maxWeight;
        this.window = window;
    }

    public boolean allowWeighted(String clientId, int weight, int timestamp) {
        ArrayDeque<long[]> q = queues.computeIfAbsent(clientId, k -> new ArrayDeque<>());
        long total = totals.getOrDefault(clientId, 0L);
        int cutoff = timestamp - window;
        while (!q.isEmpty() && q.peekFirst()[0] <= cutoff) {
            total -= q.pollFirst()[1];
        }
        if (total + weight > maxWeight) {
            totals.put(clientId, total);
            return false;
        }
        q.offerLast(new long[]{timestamp, weight});
        totals.put(clientId, total + weight);
        return true;
    }
}
```

**Dry Run:**  
`maxWeight = 10, window = 5`:
- `("c1", 6, 1)`: `q = [(1,6)]`, `total = 6` -> `true`
- `("c1", 5, 3)`: `6 + 5 = 11 > 10` -> `false`
- `("c1", 4, 3)`: `6 + 4 = 10 <= 10`, `q = [(1,6), (3,4)]`, `total = 10` -> `true`
- `("c1", 6, 6)`: `cutoff = 1`, poll `(1,6)` -> `total = 4`, `4 + 6 <= 10`, `q = [(3,4), (6,6)]` -> `true`

**Complexity:**
- **Time:** $O(1)$ amortized per call.
- **Space:** $O(U \cdot \text{maxWeight})$ worst case (if every request has weight `1`).

**Edge Cases Checklist:**
- [ ] Remember to persist updated `total` even when returning `false` after evicting expired entries
- [ ] `total + weight` overflow if `int` were used instead of `long`

**Follow-Up Variations:**
- *Approximate fixed-memory weighted limiter:* Use a fixed number of sub-buckets (e.g., 10 buckets) when `maxWeight` is large and slight boundary approximation is acceptable.

**Also Solve:** [Prefix Sums & Sliding Window](../07-prefix-sums-and-sorting/README.md)

**Verified:** Unit tests (4 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~9 ms` for 100k ops, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Multi-Tier Quota & Cooldown Limiter (`Hard` | Pattern: `Dual-Window Deque + Cooldown Map`)

**Statement:**  
Design a two-tier rate limiter with parameters `(burstLimit, burstWindow, dailyLimit, dailyWindow, cooldown)`. For `tryAcquire(userId, timestamp)`:
1. If `timestamp < bannedUntil`, reject immediately (`false`) without modifying quotas or extending the ban.
2. Otherwise, evict expired timestamps from both the burst window `(timestamp - burstWindow, timestamp]` and daily window `(timestamp - dailyWindow, timestamp]`.
3. If the daily window already has `dailyLimit` requests, reject (`false`) without triggering a cooldown ban.
4. Else if the burst window already has `burstLimit` requests, set `bannedUntil = timestamp + cooldown` and reject (`false`).
5. Otherwise record `timestamp` in both windows and return `true`.

**Examples:**
- **Example 1 (`burstLimit=2, burstWindow=5, dailyLimit=4, dailyWindow=20, cooldown=4`):**
  - `t=1` -> `true`, `t=2` -> `true`
  - `t=3` -> `false` (burst limit hit; banned until `3 + 4 = 7`)
  - `t=6` -> `false` (still banned)
  - `t=7` -> `true` (ban lifted; `t=1, 2` expired from burst window of size `5`), `t=8` -> `true` (`4` daily requests reached)
  - `t=9` -> `false` (daily limit exhausted)

**Constraints:**
- $1 \le \text{burstLimit} \le \text{dailyLimit} \le 10^4$
- $1 \le \text{burstWindow} < \text{dailyWindow} \le 10^9$
- Non-decreasing timestamps; up to $10^5$ calls

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Two independent rolling windows plus a state-machine ban timer per user.
2. **Data structure:** `UserState` object holding `ArrayDeque<Integer> burstQ`, `ArrayDeque<Integer> dailyQ`, and `int bannedUntil`.
3. **Algorithm sketch:** Check `bannedUntil` first, prune both queues, check `dailyLimit` before `burstLimit` (so daily exhaustion does not spuriously trigger a burst ban), and update both queues only on acceptance.

</details>

**Approach:**  
Consolidating all per-user state into a single `UserState` class avoids three separate `HashMap` lookups per request. Checking `bannedUntil` before pruning is safe because `dailyQ` and `burstQ` will still be pruned on the next unbanned call. Checking `dailyLimit` before `burstLimit` ensures the exact precedence specified.

```java
// dsa/problems/Design/MultiTierQuotaLimiter.java
import java.util.*;

public final class MultiTierQuotaLimiter {
    private final int burstLimit;
    private final int burstWindow;
    private final int dailyLimit;
    private final int dailyWindow;
    private final int cooldown;

    private static final class UserState {
        final ArrayDeque<Integer> burstQ = new ArrayDeque<>();
        final ArrayDeque<Integer> dailyQ = new ArrayDeque<>();
        int bannedUntil = -1;
    }

    private final Map<String, UserState> users = new HashMap<>();

    public MultiTierQuotaLimiter(int burstLimit, int burstWindow,
                                 int dailyLimit, int dailyWindow, int cooldown) {
        this.burstLimit = burstLimit;
        this.burstWindow = burstWindow;
        this.dailyLimit = dailyLimit;
        this.dailyWindow = dailyWindow;
        this.cooldown = cooldown;
    }

    public boolean tryAcquire(String userId, int timestamp) {
        UserState st = users.computeIfAbsent(userId, k -> new UserState());
        if (timestamp < st.bannedUntil) return false;

        while (!st.burstQ.isEmpty() && st.burstQ.peekFirst() <= timestamp - burstWindow) {
            st.burstQ.pollFirst();
        }
        while (!st.dailyQ.isEmpty() && st.dailyQ.peekFirst() <= timestamp - dailyWindow) {
            st.dailyQ.pollFirst();
        }

        if (st.dailyQ.size() >= dailyLimit) return false;
        if (st.burstQ.size() >= burstLimit) {
            st.bannedUntil = timestamp + cooldown;
            return false;
        }
        st.burstQ.offerLast(timestamp);
        st.dailyQ.offerLast(timestamp);
        return true;
    }
}
```

**Dry Run:**  
Following Example 1:
- `t=1, 2`: `burstQ = [1, 2]`, `dailyQ = [1, 2]`.
- `t=3`: `burstQ.size() == 2 >= 2` -> `bannedUntil = 7`, returns `false`.
- `t=6`: `6 < 7` -> returns `false` immediately.
- `t=7`: `7 >= 7`; prune `burstQ` (`1, 2 <= 2` -> `[]`); `dailyQ = [1, 2]`; accept `7` -> `burstQ = [7]`, `dailyQ = [1, 2, 7]`.

**Complexity:**
- **Time:** $O(1)$ amortized per call.
- **Space:** $O(U \cdot \text{dailyLimit})$.

**Edge Cases Checklist:**
- [ ] `timestamp == bannedUntil` (ban has expired; request is evaluated normally)
- [ ] Requests rejected during ban do NOT extend `bannedUntil`
- [ ] `dailyLimit` checked before `burstLimit`

**Follow-Up Variations:**
- *Exponential backoff cooldown:* Double `cooldown` on consecutive burst violations and reset on a clean window.

**Also Solve:** [In-Process Rate Limiter (LLD)](../../09-system-design/12-low-level-design/04-rate-limiter-in-process.md)

**Verified:** Unit tests (7 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~14 ms` for 100k ops, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Using `Stack` or `LinkedList` for timestamp logs | Extra memory / slower cache locality | Use `ArrayDeque<Integer>` with `peekFirst()` / `pollFirst()` / `offerLast()`. |
| Inclusive vs exclusive window boundary (`<` vs `<=`) | Off-by-one acceptance at `timestamp == prev + window` | Define `(t - W, t]` clearly and evict `head <= t - W`. |
| Recording rejected requests in the deque | Legitimate requests stay blocked forever | Push to the deque **only** when returning `true`. |
| Using `double` for token bucket refill | Precision drift fails exact boundary tests | Scale tokens by `1000L` and compute in `long`. |

## 9. Interview Questions & Answers
<details>
<summary>1. When should you choose a circular bucket array over an ArrayDeque log?</summary>

Choose a circular bucket array when `window` is small and fixed (e.g., `300` seconds) and you only need aggregate counts in $O(1)$ space regardless of QPS. Choose an `ArrayDeque` log when `window` is huge ($10^9$) or you need exact per-request timestamps/weights, and `limit` bounds the deque size.

</details>

<details>
<summary>2. How does a token bucket differ from a sliding-window log?</summary>

A sliding-window log enforces a strict cap in every rolling window of length $W$, which can cause sharp boundary throttling. A token bucket allows controlled bursts up to `capacity` and smoothly replenishes tokens at `refillPerSecond`, using only $O(1)$ memory per client.

</details>

<details>
<summary>3. Why is lazy expiration preferred over a background cleanup thread in DSA & single-node LLD?</summary>

Lazy expiration avoids thread-synchronization overhead, timer-thread jitter, and unnecessary CPU work when no requests are arriving, while still guaranteeing $O(1)$ amortized work per call.

</details>

## 10. Quick Revise Card
- **Recognise:** Rolling time window queries, per-client QPS limits, burst + refill quotas.
- **Core Template (~10 lines):**
```java
// Sliding-window log per client
var q = logs.computeIfAbsent(clientId, k -> new ArrayDeque<>());
while (!q.isEmpty() && q.peekFirst() <= timestamp - window) q.pollFirst();
if (q.size() >= limit) return false;
q.offerLast(timestamp);
return true;
```
- **Complexity:** Circular bucket: $O(1)$ write / $O(W)$ read / $O(W)$ space; Deque log: $O(1)$ amortized / $O(U \cdot K)$ space; Token bucket: $O(1)$ time / $O(U)$ space.
- **Three Pitfalls:** (1) Off-by-one `<=` on `timestamp - window`; (2) Adding denied requests to the log; (3) Floating-point drift in token refill.
- **60-Second Spoken Recap:** "For small fixed-second windows, a circular array `t % W` gives $O(1)$ space. For large rolling windows, a per-client `ArrayDeque` evicts `<= t - W` in amortized $O(1)$. For smooth bursts with steady refill, a lazy token bucket stores `(tokensScaled, lastMs)` in $O(1)$ space using fixed-point `long` math."
- **Flashcards:**
  - **Q1:** Why use `times[idx] != timestamp` in a circular hit counter? **A1:** To detect stale counts from an earlier `W`-second cycle and reset `hits[idx]`.
  - **Q2:** What is the amortized time of `while (!q.isEmpty() && q.peekFirst() <= cutoff) q.pollFirst()`? **A2:** $O(1)$ per call because each timestamp is enqueued and dequeued at most once.
  - **Q3:** How do you avoid `double` precision errors in a token bucket? **A3:** Scale tokens by `1000L` and add `elapsedMs * ratePerSec` in `long`.
  - **Q4:** What happens if a rejected request is appended to the sliding-window deque? **A4:** Denied traffic consumes quota and can permanently starve the client.
  - **Q5:** In a multi-tier limiter, why check `dailyLimit` before `burstLimit`? **A5:** So a user who has exhausted their daily quota isn't spuriously given a burst cooldown penalty.

## 11. Further Reading
- [Official Oracle JDK Docs — `ArrayDeque`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ArrayDeque.html)
- [In-Process Rate Limiter (LLD)](../../09-system-design/12-low-level-design/04-rate-limiter-in-process.md)

---

**Navigation:** [<- Previous](./05-twitter-feed-and-news-feed-design.md) | [Module Index](./README.md) | [Next ->](./07-time-based-key-value-store.md)
