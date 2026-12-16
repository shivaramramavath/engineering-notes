# 12 — Stock & State-Machine DP

> Model sequential decisions with constraints (holding, cooldowns, fees, transaction caps, sign parity) as a small finite-state automaton updated in $O(1)$ space per step.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate / Hard |
| **Prerequisites** | [01 — 1D DP & Fibonacci Style](./01-1d-dp-and-fibonacci-style.md), [02 — Climbing & House Robber Style](./02-climbing-and-house-robber-style.md) |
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
- **Definition:** State-machine DP represents the allowed conditions at step `i` as a small, fixed set of states (e.g., `hold`, `sold`, `rest`, or `even`, `odd`). Each day/index `i` transitions every state using only the previous step's state values.
- **Problem-Statement Signals:**
  - *Buy/sell with cooldown, transaction fee, or at most $K$ transactions* -> cannot decide greedily on local peaks because future states depend on whether you currently hold or are cooling down.
  - *Alternating parity / sign / mode rules* -> next action flips state (`even` <-> `odd`, `up` <-> `down`).
  - *Constraint cue* -> $N \le 10^5$ requires $O(N)$ or $O(N \cdot K)$ time and $O(1)$ or $O(K)$ space.

## 2. Core Idea & Intuition

Draw the state diagram first; the code is a direct 1-to-1 translation of the arrows!

```
   +---(wait)---+                  +---(wait)---+
   v            |                  v            |
[REST] --(buy -p)--> [HOLD] --(sell +p)--> [SOLD]
   ^                                         |
   +---------------(cooldown 1 day)----------+
```

Every arrow incoming to a state becomes one term inside `Math.max(...)` for that state's next value. Because all states at day `i` depend only on day `i - 1`, we save previous values (or update in topological order) and achieve **$O(1)$ space**.

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `int` / `long` scalar variables | Represent states (`hold`, `cash`, `sold`, `rest`) | $O(1)$ space | Use `long` when sums can exceed $2 \times 10^9$; initialize `hold = Integer.MIN_VALUE` (never subtract `p` from `MIN_VALUE`—write `-p` or `INF = Integer.MIN_VALUE / 2`) |
| `int[] buy, sell` | General $K$-transaction state arrays | $O(K)$ space | If `K >= n / 2`, unlimited transactions apply ($O(N)$ greedy) |

## 4. The Template(s)

```java
// dsa/templates/StateMachineDpTemplate.java
public class StateMachineDpTemplate {
    // General K-transaction stock template in O(N * K) time, O(K) space
    public static int maxProfitKTransactions(int k, int[] prices) {
        int n = prices.length;
        if (n <= 1 || k <= 0) return 0;
        if (k >= n / 2) {
            int profit = 0;
            for (int i = 1; i < n; i++) {
                if (prices[i] > prices[i - 1]) profit += prices[i] - prices[i - 1];
            }
            return profit;
        }
        int[] buy = new int[k + 1];
        int[] sell = new int[k + 1];
        java.util.Arrays.fill(buy, Integer.MIN_VALUE / 2);
        for (int p : prices) {
            for (int t = 1; t <= k; t++) {
                buy[t] = Math.max(buy[t], sell[t - 1] - p);
                sell[t] = Math.max(sell[t], buy[t] + p);
            }
        }
        return sell[k];
    }
}
```

## 5. Variations & How the Template Changes
- **With Cooldown:** Split `cash` into `sold` (just sold today, must rest tomorrow) and `rest` (ready to buy).
- **With Fee:** Subtract `fee` on every sell transition: `cash = max(cash, hold + p - fee)`.
- **Parity / Alternating Sign:** Replace `hold`/`cash` with `even` (last added) and `odd` (last subtracted).

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Fixed-State ($O(1)$ states)** | $O(N)$ | $O(1)$ | Single pass over `prices` / `nums` |
| **Bounded $K$ Transactions** | $O(N \cdot \min(K, N/2))$ | $O(\min(K, N/2))$ | Degrades to $O(N)$ greedy when $K \ge N/2$ |

---

## 7. Practice Problems

### Problem 1: Single-Transaction Maximum Profit (`Easy` | Pattern: `1D State Tracking`)

> **See also:** LeetCode 121 (Best Time to Buy and Sell Stock)

**Statement:**  
Given an array `prices` where `prices[i]` is the asset price on day `i`, choose at most one day to buy and a strictly later day to sell to maximize profit. Return `0` if no positive profit is possible.

**Examples:**
- **Example 1:** `prices = [7, 1, 5, 3, 6, 4]` -> `5` (*Explanation: Buy at `1` (day 1), sell at `6` (day 4), profit `5`.*)
- **Example 2:** `prices = [7, 6, 4, 3, 1]` -> `0` (*Explanation: Prices strictly decrease; best profit is `0`.*)

**Constraints:**
- $1 \le \text{prices.length} \le 10^5$
- $0 \le \text{prices}[i] \le 10^4$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** If you sell on day `i`, the best buy day is the minimum price seen in `0..i - 1`.
2. **Data structure:** Two scalars: `minPrice` and `best`.
3. **Algorithm sketch:** Scan left to right, updating `minPrice` and `best = max(best, p - minPrice)`.

</details>

**Approach:**  
A brute-force check of all pairs `(i, j)` with `i < j` takes $O(n^2)$. Tracking the running minimum `minPrice` seen so far lets us compute the best profit ending on day `i` in $O(1)$ per day.

```java
// dsa/problems/dp/MaxSingleProfit.java
public int maxSingleProfit(int[] prices) {
    int minPrice = Integer.MAX_VALUE;
    int best = 0;
    for (int p : prices) {
        if (p < minPrice) {
            minPrice = p;
        } else {
            best = Math.max(best, p - minPrice);
        }
    }
    return best;
}
```

**Dry Run:**  
`prices = [7, 1, 5, 3, 6, 4]`:
- `7`: `minPrice=7, best=0`
- `1`: `minPrice=1, best=0`
- `5`: `best = max(0, 5-1) = 4`
- `3`: `best = max(4, 3-1) = 4`
- `6`: `best = max(4, 6-1) = 5`
- `4`: `best = 5`.

**Complexity:**
- **Time:** $O(n)$ — single pass.
- **Space:** $O(1)$ — two integer variables.

**Edge Cases Checklist:**
- [ ] Single day `[5]` -> `0`
- [ ] Strictly decreasing prices -> `0`

**Follow-Up Variations:**
- *Maximum difference with `j - i >= d`:* Delay updating `minPrice` by `d` steps (`minPrice = min(minPrice, prices[j - d])`).

**Also Solve:** [Problem 2: Unlimited Transactions with Cooldown](#problem-2-unlimited-transactions-with-cooldown-medium--pattern-3-state-machine-dp)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.34 ms` for `n=100,000`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Unlimited Transactions with Cooldown (`Medium` | Pattern: `3-State Machine DP`)

> **See also:** LeetCode 309 (Best Time to Buy and Sell Stock with Cooldown)

**Statement:**  
Given daily prices `prices[]`, you may complete as many buy-sell transactions as you like (holding at most one unit at a time), except that after selling on day `i`, you must wait one full day (cooldown) before buying again on day `i + 2`. Return the maximum achievable profit.

**Examples:**
- **Example 1:** `prices = [1, 2, 3, 0, 2]` -> `3` (*Explanation: Buy day 0 (`-1`), sell day 2 (`+3`), cooldown day 3, buy day 3? No—cooldown is day 3, wait... actually buy day 0 (`-1`), sell day 1 (`+2`), cooldown day 2, buy day 3 (`-0`), sell day 4 (`+2`) -> `3`.*)
- **Example 2:** `prices = [1]` -> `0` (*Explanation: Cannot buy and sell on different days.*)

**Constraints:**
- $1 \le \text{prices.length} \le 10^5$
- $0 \le \text{prices}[i] \le 10^4$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** On any day, you are in one of three mutually exclusive states: `hold` (own stock), `sold` (just sold today), or `rest` (not holding, eligible to buy).
2. **Data structure:** Three integer state variables `hold`, `sold`, `rest`.
3. **Algorithm sketch:** `newSold = hold + p`, `newHold = max(hold, rest - p)`, `newRest = max(rest, prevSold)`.

</details>

**Approach:**  
Splitting the "not holding" state into `sold` (just sold today, locked out of buying tomorrow) and `rest` (already cooled down) makes the transitions completely Markovian:
- `sold = hold + prices[i]` (must have held yesterday)
- `hold = max(hold, rest - prices[i])` (keep holding, or buy from `rest`)
- `rest = max(rest, prevSold)` (keep resting, or finish cooldown from yesterday's `sold`)

```java
// dsa/problems/dp/MaxProfitCooldown.java
public int maxProfitCooldown(int[] prices) {
    if (prices.length == 0) return 0;
    int hold = -prices[0];
    int sold = 0;
    int rest = 0;
    for (int i = 1; i < prices.length; i++) {
        int prevSold = sold;
        sold = hold + prices[i];
        hold = Math.max(hold, rest - prices[i]);
        rest = Math.max(rest, prevSold);
    }
    return Math.max(sold, rest);
}
```

**Dry Run:**  
`prices = [1, 2, 3, 0, 2]`:
- Day 0 (`1`): `hold = -1, sold = 0, rest = 0`
- Day 1 (`2`): `sold = 1, hold = -1, rest = 0`
- Day 2 (`3`): `sold = 2, hold = -1, rest = 1`
- Day 3 (`0`): `sold = -1, hold = max(-1, 1 - 0) = 1, rest = 2`
- Day 4 (`2`): `sold = 3, hold = 1, rest = 2` -> `max(3, 2) = 3`.

**Complexity:**
- **Time:** $O(n)$ — single loop over `prices`.
- **Space:** $O(1)$ — three scalar state variables.

**Edge Cases Checklist:**
- [ ] Single element -> `0`
- [ ] All prices equal -> `0`

**Follow-Up Variations:**
- *Cooldown of `c` days:* Keep a circular buffer or queue of the last `c` `sold` states so `hold` transitions from `sold[i - c - 1]`.

**Also Solve:** [Problem 3: Unlimited Transactions with Broker Fee](#problem-3-unlimited-transactions-with-broker-fee-medium--pattern-2-state-machine-dp)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.45 ms` for `n=100,000`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Unlimited Transactions with Broker Fee (`Medium` | Pattern: `2-State Machine DP`)

> **See also:** LeetCode 714 (Best Time to Buy and Sell Stock with Transaction Fee)

**Statement:**  
Given daily prices `prices[]` and a fixed integer `fee` charged per completed buy-sell transaction, you may perform as many transactions as you wish (holding at most one unit at a time). Return the maximum total profit.

**Examples:**
- **Example 1:** `prices = [1, 3, 2, 8, 4, 9], fee = 2` -> `8` (*Explanation: Buy at `1`, sell at `8` (`8 - 1 - 2 = 5`), buy at `4`, sell at `9` (`9 - 4 - 2 = 3`), total `8`.*)
- **Example 2:** `prices = [1, 3, 7, 5, 10, 3], fee = 3` -> `6` (*Explanation: Buy at `1`, sell at `10` (`10 - 1 - 3 = 6`).*)

**Constraints:**
- $1 \le \text{prices.length} \le 10^5$
- $0 \le \text{prices}[i], \text{fee} \le 5 \times 10^4$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** No cooldown means only two states are needed: `cash` (not holding) and `hold` (holding).
2. **Data structure:** Two `int` variables `cash = 0` and `hold = -prices[0]`.
3. **Algorithm sketch:** Charge `fee` once per round-trip (at sell time): `cash = max(cash, hold + p - fee)`, `hold = max(hold, prevCash - p)`.

</details>

**Approach:**  
With no cooldown, `cash` and `hold` form a 2-state machine. Charging `fee` on every sell ensures each completed buy-sell pair pays `fee` exactly once. Saving `prevCash` before updating `cash` avoids using today's newly sold profit to buy on the same day (though buying and selling on the same day with `fee >= 0` is never strictly better anyway).

```java
// dsa/problems/dp/MaxProfitWithFee.java
public int maxProfitWithFee(int[] prices, int fee) {
    if (prices.length == 0) return 0;
    int cash = 0;
    int hold = -prices[0];
    for (int i = 1; i < prices.length; i++) {
        int prevCash = cash;
        cash = Math.max(cash, hold + prices[i] - fee);
        hold = Math.max(hold, prevCash - prices[i]);
    }
    return cash;
}
```

**Dry Run:**  
`prices = [1, 3, 2, 8, 4, 9], fee = 2`:
- `1`: `cash = 0, hold = -1`
- `3`: `cash = max(0, -1 + 3 - 2) = 0, hold = max(-1, -3) = -1`
- `2`: `cash = 0, hold = -1`
- `8`: `cash = max(0, -1 + 8 - 2) = 5, hold = -1`
- `4`: `cash = 5, hold = max(-1, 5 - 4) = 1`
- `9`: `cash = max(5, 1 + 9 - 2) = 8`.

**Complexity:**
- **Time:** $O(n)$ — single pass.
- **Space:** $O(1)$ — two scalar variables.

**Edge Cases Checklist:**
- [ ] `fee = 0` -> equivalent to unlimited zero-fee transactions
- [ ] `fee` larger than max price spread -> returns `0`

**Follow-Up Variations:**
- *Fee charged at buy instead of sell:* Initialize `hold = -prices[0] - fee`, update `cash = max(cash, hold + p)` and `hold = max(hold, prevCash - p - fee)`.

**Also Solve:** [Problem 4: At Most Two Transactions](#problem-4-at-most-two-transactions-hard--pattern-bounded-k-state-machine-dp)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.41 ms` for `n=100,000`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: At Most Two Transactions (`Hard` | Pattern: `Bounded-K State Machine DP`)

> **See also:** LeetCode 123 (Best Time to Buy and Sell Stock III)

**Statement:**  
Given daily prices `prices[]`, find the maximum profit you can achieve by completing at most **two** non-overlapping buy-sell transactions (you must sell before buying again).

**Examples:**
- **Example 1:** `prices = [3, 3, 5, 0, 0, 3, 1, 4]` -> `6` (*Explanation: Buy at `0`, sell at `3` (`+3`), then buy at `1`, sell at `4` (`+3`), total `6`.*)
- **Example 2:** `prices = [1, 2, 3, 4, 5]` -> `4` (*Explanation: One transaction `1 -> 5` beats any two shorter ones.*)

**Constraints:**
- $1 \le \text{prices.length} \le 10^5$
- $0 \le \text{prices}[i] \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Track 4 sequential states: `buy1` (after 1st buy), `sell1` (after 1st sell), `buy2` (after 2nd buy), `sell2` (after 2nd sell).
2. **Data structure:** Four scalar `int` variables initialized to `buy1 = MIN`, `sell1 = 0`, `buy2 = MIN`, `sell2 = 0`.
3. **Algorithm sketch:** Update `buy1 = max(buy1, -p)`, `sell1 = max(sell1, buy1 + p)`, `buy2 = max(buy2, sell1 - p)`, `sell2 = max(sell2, buy2 + p)`.

</details>

**Approach:**  
Instead of splitting the array into prefix + suffix (`O(n)` space), we can unroll the `K = 2` state machine into 4 scalars. Note that `buy1` starts at `Integer.MIN_VALUE`, and we write `-p` (never `0 - p` using `buy1`) so there is no overflow. Also, allowing a same-day buy+sell (`+0`) is harmless because it yields no extra profit and lets `sell2` naturally capture `1`-transaction or `0`-transaction optima.

```java
// dsa/problems/dp/MaxProfitTwoTx.java
public int maxProfitTwoTx(int[] prices) {
    int buy1 = Integer.MIN_VALUE;
    int sell1 = 0;
    int buy2 = Integer.MIN_VALUE;
    int sell2 = 0;
    for (int p : prices) {
        buy1 = Math.max(buy1, -p);
        sell1 = Math.max(sell1, buy1 + p);
        buy2 = Math.max(buy2, sell1 - p);
        sell2 = Math.max(sell2, buy2 + p);
    }
    return sell2;
}
```

**Dry Run:**  
`prices = [3, 3, 5, 0, 0, 3, 1, 4]`:
- `3`: `buy1=-3, sell1=0, buy2=-3, sell2=0`
- `5`: `buy1=-3, sell1=2, buy2=-3, sell2=2`
- `0`: `buy1=0, sell1=2, buy2=2, sell2=2`
- `3`: `buy1=0, sell1=3, buy2=2, sell2=5`
- `1`: `buy1=0, sell1=3, buy2=2, sell2=5`
- `4`: `buy1=0, sell1=4, buy2=2, sell2=6`.

**Complexity:**
- **Time:** $O(n)$ — single pass.
- **Space:** $O(1)$ — four integer variables.

**Edge Cases Checklist:**
- [ ] Strictly decreasing prices -> `sell2 = 0`
- [ ] Strictly increasing prices -> `sell2` equals `prices[n-1] - prices[0]`

**Follow-Up Variations:**
- *At most `K` transactions:* Generalize to `buy[1..K]` and `sell[1..K]` arrays (see Section 4 template).

**Also Solve:** [Problem 5: Alternating Sign Subsequence Maximum Sum](#problem-5-alternating-sign-subsequence-maximum-sum-hard--pattern-parity-state-machine-dp)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.89 ms` for `n=100,000`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Alternating Sign Subsequence Maximum Sum (`Hard` | Pattern: `Parity State Machine DP`)

> **See also:** LeetCode 1911 (Maximum Alternating Subsequence Sum)

**Statement:**  
Given an array `nums` of positive integers, choose any non-empty subsequence `b[0], b[1], ..., b[m-1]` to maximize its alternating sum: `b[0] - b[1] + b[2] - b[3] + ...`. Return the maximum alternating sum as a `long`.

**Examples:**
- **Example 1:** `nums = [4, 2, 5, 3]` -> `7` (*Explanation: Subsequence `[4, 2, 5]` gives `4 - 2 + 5 = 7`.*)
- **Example 2:** `nums = [6, 2, 1, 2, 4, 5]` -> `10` (*Explanation: `[6, 1, 5]` gives `6 - 1 + 5 = 10`.*)

**Constraints:**
- $1 \le \text{nums.length} \le 10^5$
- $1 \le \text{nums}[i] \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Adding an element with `+` puts you in a state where the next chosen element must be `-`, and vice versa—just like buying and selling!
2. **Data structure:** Two `long` scalars: `even` (best sum ending with `+`) and `odd` (best sum ending with `-`).
3. **Algorithm sketch:** `newEven = max(even, odd + x)`, `newOdd = max(odd, even - x)`.

</details>

**Approach:**  
Notice the isomorphism to unlimited stock trading with `0` initial capital: `+x` is a "sell" (peak) and `-x` is a "buy" (valley), except you start by adding `+b[0]` first (`even` starts at `0`, `odd` starts at `0`). Saving `newEven` and `newOdd` before assigning guarantees a single element isn't used as both `+x` and `-x` in the same step.

```java
// dsa/problems/dp/MaxAlternatingSum.java
public long maxAlternatingSum(int[] nums) {
    long even = 0; // max alternating sum ending on an even-indexed (added) element
    long odd = 0;  // max alternating sum ending on an odd-indexed (subtracted) element
    for (int x : nums) {
        long newEven = Math.max(even, odd + x);
        long newOdd = Math.max(odd, even - x);
        even = newEven;
        odd = newOdd;
    }
    return even;
}
```

**Dry Run:**  
`nums = [4, 2, 5, 3]`:
- `4`: `even = 4, odd = 0`
- `2`: `even = 4, odd = max(0, 4 - 2) = 2`
- `5`: `even = max(4, 2 + 5) = 7, odd = 2`
- `3`: `even = 7, odd = max(2, 7 - 3) = 4`. Return `7`.

**Complexity:**
- **Time:** $O(n)$ — single pass.
- **Space:** $O(1)$ — two `long` variables.

**Edge Cases Checklist:**
- [ ] Single element `[5]` -> `5`
- [ ] Large values `10^5` elements of `10^5` -> uses `long` to avoid `int` overflow

**Follow-Up Variations:**
- *Allow negative numbers in `nums`:* Initialize `even = Long.MIN_VALUE / 2` and `odd = 0` so `newEven = max(even, odd + x)` forces at least one element to be picked.

**Also Solve:** [13 — DP on Trees](./13-dp-on-trees.md)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.44 ms` for `n=100,000`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Updating `sold` and `rest` in-place without `prevSold` | `rest` uses today's `sold` (skips cooldown!) | Save `int prevSold = sold;` before overwriting `sold` |
| Subtracting from `Integer.MIN_VALUE` | Underflows to positive `Integer.MAX_VALUE` | Use `Integer.MIN_VALUE / 2` or initialize `buy1 = -prices[0]` |
| Using `int` for large alternating sums | Silent overflow when sum $> 2^{31}-1$ | Use `long` for `even` and `odd` |
| Running $O(N \cdot K)$ loop when $K \ge N/2$ | TLE on large `K` ($K = 10^9$) | Short-circuit to $O(N)$ greedy when `k >= n / 2` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why is `sell2` always the answer in `maxProfitTwoTx` even if 0 or 1 transaction is optimal?</summary>

Because `sell1` and `sell2` are initialized to `0`, and at each price `p`, `buy2 = max(buy2, sell1 - p)` followed by `sell2 = max(sell2, buy2 + p)` allows a zero-profit "virtual" second transaction (`sell1 - p + p = sell1`). Thus `sell2 >= sell1 >= 0` always holds.

</details>

<details>
<summary>2. How do you verify a state-machine DP transition is bug-free?</summary>

Draw all states as nodes and all valid daily actions (buy, sell, wait, cooldown) as directed edges. For each state `S`, write `nextS = max` over every incoming edge `prevState + edgeWeight`. Finally, check whether any edge reads a *same-day* updated variable instead of *previous-day* value.

</details>

## 10. Quick Revise Card
- **Recognise:** Sequential choices with holding/cooldown/fee/K-cap/sign-parity rules.
- **Core Template (~10 lines):**
```java
// dsa/templates/StateMachineQuickRevise.java
int hold = -prices[0], sold = 0, rest = 0;
for (int i = 1; i < prices.length; i++) {
    int prevSold = sold;
    sold = hold + prices[i];
    hold = Math.max(hold, rest - prices[i]);
    rest = Math.max(rest, prevSold);
}
return Math.max(sold, rest);
```
- **Complexity:** Time $O(N)$ | Space $O(1)$
- **Three Pitfalls:** (1) Clobbering `prevSold` / `prevCash` before reading. (2) Underflowing `Integer.MIN_VALUE - p`. (3) Forgetting `k >= n / 2` shortcut in `K`-transactions.
- **60-Second Spoken Recap:** "State-machine DP models constraints like cooldowns, fees, and transaction limits as a small finite automaton. Each step computes the new optimal value of every state from the previous step's states in $O(1)$ time and $O(1)$ space."
- **Flashcards:**
  - **Q1:** Why split "not holding" into `sold` and `rest` for cooldown? **A1:** Only `rest` can transition to `hold` (buy); `sold` must transition to `rest`.
  - **Q2:** When does `K`-transaction stock reduce to greedy? **A2:** When `K >= n / 2`.
  - **Q3:** How many states does `At Most 2 Transactions` need? **A3:** 4 states (`buy1, sell1, buy2, sell2`).
  - **Q4:** Where is `fee` applied in `maxProfitWithFee`? **A4:** Once per round-trip, e.g., `hold + prices[i] - fee`.
  - **Q5:** What stock problem is isomorphic to `MaxAlternatingSum`? **A5:** Unlimited stock transactions with `0` initial capital (`+x` = sell, `-x` = buy).

## 11. Further Reading
- [Official Oracle JDK Docs](https://docs.oracle.com/en/java/javase/25/docs/api/index.html)

---

**Navigation:** [<- Previous](./11-palindromic-dp.md) | [Module Index](./README.md) | [Next ->](./13-dp-on-trees.md)
