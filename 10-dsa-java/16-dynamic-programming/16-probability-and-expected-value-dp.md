# Probability & Expected Value DP

> Compute win probabilities and expected costs on stochastic processes using linearity of expectation and backward DAG / Markov recurrences.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate to Advanced |
| **Prerequisites** | [01 — DP Foundations & Memoisation](./01-dp-foundations-and-memoisation.md), [12 — DP on DAGs](./12-dp-on-dags.md) |
| **Estimated Time** | 60–75 min |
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
- **Definition:** Probability DP tracks `dp[state] = P(reaching target from state)` (or `P(being in state)`), while Expected Value DP tracks `dp[state] = E[cost/steps from state to target]`.
- **Problem-Statement Signals:**
  - *"Find the probability that..."* with dice, cards, coins, or random transitions.
  - *"Find the expected number of steps / expected total cost..."* until a stopping condition.
  - *Self-loops or resets:* "If it fails, retry" or "If it fails, restart from the beginning."
- **Constraint Cue:** $N \le 2000$ for $O(N^2)$ transitions, or $N \le 10^5$ when a sliding window or closed-form Markov step reduces transitions to $O(1)$ per state.

## 2. Core Idea & Intuition
Two laws govern almost every Probability & Expected Value DP problem:

1. **Law of Total Probability (Forward or Backward):**
   $$P(\text{win} \mid s) = \sum_{s'} P(s \to s') \cdot P(\text{win} \mid s')$$
2. **Linearity of Expectation (Backward from Target):**
   $$E[s] = \text{stepCost}(s) + \sum_{s'} P(s \to s') \cdot E[s']$$
   With $E[\text{target}] = 0$.

```
Self-loop at state s:
  s --(p)--> s'       E[s] = 1 + (1-p)*E[s] + p*E[s']
  ^--(1-p)--'         ==>  p*E[s] = 1 + p*E[s']  ==>  E[s] = 1/p + E[s']
```

Whenever a state has a self-loop (or cycles back to `E[0]`), algebraically isolate `E[s]` on the left-hand side before writing the loop.

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `double[]` / `double[][]` | Store probabilities / expectations (~15–17 decimal digits) | $O(1)$ access | Never compare `double` with `==`; use `Math.abs(a - b) < 1e-9` |
| `ArrayDeque<Integer>` | Kahn's topological sort for DAG expectation DP | $O(V + E)$ | Only works if the graph is acyclic (or cycles are eliminated algebraically) |
| Sliding window `double` sum | $O(1)$ transition over $M$ uniform outcomes | $O(N)$ total | Guard index `i - M >= 0` and avoid subtracting after terminal states |

## 4. The Template(s)
```java
// dsa/templates/ExpectedValueDagTemplate.java
// Backward expectation DP on a DAG: E[target] = 0
public double expectedCost(int n, List<List<int[]>> adj, int[] topoOrder) {
    double[] E = new double[n];
    // Process in reverse topological order so E[v] is ready before E[u]
    for (int i = n - 1; i >= 0; i--) {
        int u = topoOrder[i];
        List<int[]> out = adj.get(u);
        if (out.isEmpty()) continue; // terminal state: E[u] = 0
        double sum = 0.0;
        for (int[] edge : out) {
            int v = edge[0], weight = edge[1];
            sum += weight + E[v];
        }
        E[u] = sum / out.size();
    }
    return E[0];
}
```

## 5. Variations & How the Template Changes
- **Forward Probability Distribution:** `dp[next] += dp[curr] * prob` when you want the final distribution over all states after $N$ steps.
- **Sliding-Window Probability DP:** When transitions are uniform over `[s - M, s - 1]`, maintain a running `windowSum` instead of an inner $O(M)$ loop.
- **Self-Loops:** Rearrange $E[s] = c + q \cdot E[s] + \sum_{s' \ne s} p_{s'} E[s']$ into $E[s] = \frac{c + \sum p_{s'} E[s']}{1 - q}$.
- **Reset-to-Start Chains:** Express $E_i$ in terms of $E_0$ or solve forward for the expected time $T_i$ to reach stage $i$ from $0$: $T_{i+1} = (T_i + 1) / p_i$.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Linear / Sliding Window** | $O(N)$ | $O(N)$ | Rolling array can reduce space to $O(M)$ |
| **DAG Expectation** | $O(V + E)$ | $O(V + E)$ | Topological sort + single backward pass |
| **General Markov Chain** | $O(V^3)$ | $O(V^2)$ | Required only when arbitrary cycles exist (Gaussian elimination) |

## 7. Practice Problems

### Problem 1: Target Dice Sum Probability (`Easy` | Pattern: `Probability DP — Sliding Window`)

**Statement:**  
You roll a fair 6-sided die $N$ times ($1 \le N \le 100$). Compute the probability that the sum of all $N$ rolls is at least $K$ ($1 \le K \le 600$).

**Examples:**
- **Example 1:** `N = 1, K = 4` -> `output = 0.500000` (*Explanation: Outcomes `4, 5, 6` out of `6` give `3/6 = 0.5`.*)
- **Example 2:** `N = 2, K = 7` -> `output = 0.583333` (*Explanation: `21` of `36` pairs sum to $\ge 7$.*)

**Constraints:**
- $1 \le N \le 100$
- $1 \le K \le 600$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Fixed number of independent rolls $N$, asking for distribution of the sum.
2. **Data structure:** `double[] dp` of size `6 * N + 1` representing probability of each sum.
3. **Algorithm sketch:** For each roll, slide a 6-element window across `dp` and divide by `6.0`.

</details>

**Approach:**  
Start with `dp[0] = 1.0`. After each roll `1..N`, the probability of reaching sum `s` is $\frac{1}{6} \sum_{f=1}^{6} dp[s - f]$. Maintaining a 6-element sliding window computes each roll in $O(N)$ time, giving $O(N^2)$ overall.

```java
// dsa/problems/dp/TargetDiceSumProbability.java
public double diceSumAtLeast(int N, int K) {
    if (K <= N) return 1.0;
    if (K > 6 * N) return 0.0;
    double[] dp = new double[6 * N + 1];
    dp[0] = 1.0;
    for (int roll = 1; roll <= N; roll++) {
        double[] next = new double[6 * N + 1];
        double window = 0.0;
        for (int s = roll; s <= 6 * roll; s++) {
            window += dp[s - 1];
            if (s - 7 >= 0) window -= dp[s - 7];
            next[s] = window / 6.0;
        }
        dp = next;
    }
    double ans = 0.0;
    for (int s = K; s <= 6 * N; s++) ans += dp[s];
    return ans;
}
```

**Dry Run:**  
For `N = 2, K = 7`:
- Roll 1: `dp[1..6] = 1/6`.
- Roll 2: `next[2] = 1/36`, `next[3] = 2/36`, ..., `next[7] = 6/36`, ..., `next[12] = 1/36`.
Summing `next[7..12]` gives $(6+5+4+3+2+1)/36 = 21/36 \approx 0.583333$.

**Complexity:**
- **Time:** $O(N^2)$ — $N$ rolls, each updating $6N$ sums in $O(1)$.
- **Space:** $O(N)$ — two `double[]` arrays of length $6N + 1$.

**Edge Cases Checklist:**
- [ ] `K <= N` (minimum possible sum is $N$, probability `1.0`)
- [ ] `K > 6 * N` (impossible sum, probability `0.0`)
- [ ] `N = 100` (floating-point precision remains accurate because values are non-negative)

**Follow-Up Variations:**
- *Custom $F$-sided die:* Replace `6` with `F` and `s - 7` with `s - F - 1`.

**Also Solve:** [Problem 3: Card Draw Threshold](#problem-3-card-draw-threshold-medium--pattern-probability-dp--bounded-turns)

**Verified:** Unit tests (2 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.15 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Sticker Album Completion (`Easy` | Pattern: `Expected Value DP — Coupon Collector`)

**Statement:**  
An album has $N$ distinct stickers ($1 \le N \le 2000$). Each pack you buy contains exactly one sticker chosen uniformly at random from all $N$ types. Compute the expected number of packs needed to collect at least $K$ distinct stickers ($1 \le K \le N$).

**Examples:**
- **Example 1:** `N = 2, K = 2` -> `output = 3.000000` (*Explanation: First pack gives 1 distinct sticker (1 pack); second distinct sticker has probability `1/2` per pack (expected 2 packs). Total = `3.0`.*)
- **Example 2:** `N = 5, K = 1` -> `output = 1.000000` (*Explanation: The very first pack guarantees 1 distinct sticker.*)

**Constraints:**
- $1 \le K \le N \le 2000$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** State depends only on how many distinct stickers `i` you currently own.
2. **Data structure:** `double[] dp` of size `K + 1` where `dp[i]` is expected remaining packs from `i` distinct stickers.
3. **Algorithm sketch:** From state `i`, you stay at `i` with probability `i/N` and advance to `i + 1` with probability `(N - i)/N`. Solve for `dp[i]`.

</details>

**Approach:**  
Let `dp[i]` be the expected additional packs needed when you already have `i` distinct stickers (`dp[K] = 0`). Buying one pack costs `1`, stays at `i` with probability $\frac{i}{N}$, and moves to `i + 1` with probability $\frac{N - i}{N}$:
$$dp[i] = 1 + \frac{i}{N} dp[i] + \frac{N - i}{N} dp[i + 1] \implies dp[i] = dp[i + 1] + \frac{N}{N - i}$$

```java
// dsa/problems/dp/StickerAlbumCompletion.java
public double expectedStickers(int N, int K) {
    double[] dp = new double[K + 1];
    dp[K] = 0.0;
    for (int i = K - 1; i >= 0; i--) {
        dp[i] = dp[i + 1] + (double) N / (N - i);
    }
    return dp[0];
}
```

**Dry Run:**  
For `N = 2, K = 2`:
- `dp[2] = 0.0`
- `dp[1] = 0.0 + 2.0 / 1 = 2.0`
- `dp[0] = 2.0 + 2.0 / 2 = 3.0`

**Complexity:**
- **Time:** $O(K)$ — single backward loop.
- **Space:** $O(K)$ — reducible to $O(1)$ with a single scalar variable.

**Edge Cases Checklist:**
- [ ] `K = 1` (returns `1.0`)
- [ ] `K = N` (full coupon collector: $N \cdot H_N$)
- [ ] Integer division pitfall: cast `(double) N / (N - i)`

**Follow-Up Variations:**
- *Starting with `S` distinct stickers already owned:* Return `dp[S]`.

**Also Solve:** [Problem 4: Unreliable Server Retries](#problem-4-unreliable-server-retries-medium--pattern-expected-value-dp--reset-to-start)

**Verified:** Unit tests + randomized Markov-chain stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.01 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Card Draw Threshold (`Medium` | Pattern: `Probability DP — Bounded Turns`)

> **See also:** LeetCode 837 (New 21 Game)

**Statement:**  
You draw cards from an infinite deck where each card has a value uniformly chosen from $\{1, 2, \dots, M\}$ ($1 \le M \le 50$). You keep drawing while your running total is strictly less than $K$ ($0 \le K \le 1000$). You win if your final total is at most $N$ ($K \le N \le 1050$). Compute your probability of winning.

**Examples:**
- **Example 1:** `N = 10, K = 1, M = 10` -> `output = 1.000000` (*Explanation: You draw once from `1..10`, which is always $\le 10$.*)
- **Example 2:** `N = 21, K = 17, M = 10` -> `output = 0.732778`

**Constraints:**
- $1 \le M \le 50$
- $0 \le K \le N \le 1050$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** `dp[i]` is the probability of reaching sum `i`. Once `i >= K`, you stop drawing!
2. **Data structure:** `double[] dp` of size `N + 1` plus a sliding `windowSum` of active states `[i - M, min(i - 1, K - 1)]`.
3. **Algorithm sketch:** Only states `< K` contribute to `windowSum`; states in `[K, N]` accumulate into `ans`.

</details>

**Approach:**  
If `K == 0` or `N >= K - 1 + M`, you can never exceed `N` (the largest reachable sum is `K - 1 + M`), so the win probability is `1.0`. Otherwise, `dp[0] = 1.0`, and for each `i` from `1` to `N`, `dp[i] = windowSum / M`, where `windowSum` sums `dp[j]` for `j` in `[max(0, i - M), min(i - 1, K - 1)]`. States `i < K` are added to `windowSum`, while states `i >= K` are added to `ans`.

```java
// dsa/problems/dp/CardDrawThreshold.java
public double cardDrawWinProb(int N, int K, int M) {
    if (K == 0 || N >= K - 1 + M) return 1.0;
    double[] dp = new double[N + 1];
    dp[0] = 1.0;
    double windowSum = 1.0;
    double ans = 0.0;
    for (int i = 1; i <= N; i++) {
        dp[i] = windowSum / M;
        if (i < K) {
            windowSum += dp[i];
        } else {
            ans += dp[i];
        }
        if (i - M >= 0 && i - M < K) {
            windowSum -= dp[i - M];
        }
    }
    return ans;
}
```

**Dry Run:**  
For `N = 4, K = 3, M = 2`:
- `dp[0] = 1.0, windowSum = 1.0`
- `i=1 (<3)`: `dp[1] = 0.5`, `windowSum = 1.5`
- `i=2 (<3)`: `dp[2] = 0.75`, `windowSum = 2.25`, subtract `dp[0]` $\to$ `windowSum = 1.25`
- `i=3 (>=3)`: `dp[3] = 0.625`, `ans = 0.625`, subtract `dp[1]` $\to$ `windowSum = 0.75`
- `i=4 (>=3)`: `dp[4] = 0.375`, `ans = 1.0` (matches `N >= K - 1 + M` since `4 >= 2 + 2`).

**Complexity:**
- **Time:** $O(N)$ — single pass with $O(1)$ window updates.
- **Space:** $O(N)$ — `dp` array of length $N + 1$.

**Edge Cases Checklist:**
- [ ] `K == 0` (start at 0, already $\ge K$, win immediately with `1.0`)
- [ ] `N >= K - 1 + M` (impossible to bust, return `1.0`)
- [ ] `i - M < K` guard before subtracting `dp[i - M]` from `windowSum`

**Follow-Up Variations:**
- *Non-uniform card probabilities:* Drop the sliding window and sum `dp[i - c] * prob[c]` in $O(N \cdot M)$.

**Also Solve:** [Problem 1: Target Dice Sum Probability](#problem-1-target-dice-sum-probability-easy--pattern-probability-dp--sliding-window)

**Verified:** Unit tests + randomized $O(NM)$ brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.00 ms` with early exit / $<1\text{ ms}$, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Unreliable Server Retries (`Medium` | Pattern: `Expected Value DP — Reset to Start`)

**Statement:**  
A deployment pipeline has $N$ sequential stages ($1 \le N \le 1000$). Attempting stage $i$ takes $1$ minute and succeeds with probability $p_i \in (0, 1]$. If stage $i$ fails, the pipeline resets all the way back to stage $0$. Compute the expected total minutes to complete all $N$ stages.

**Examples:**
- **Example 1:** `p = [0.5, 0.5]` -> `output = 6.000000` (*Explanation: Stage 0 takes expected `2` minutes to pass; from stage 1 you fail back to 0 half the time, yielding total expected `6.0` minutes.*)
- **Example 2:** `p = [1.0, 1.0, 1.0]` -> `output = 3.000000`

**Constraints:**
- $1 \le N \le 1000$
- $0 < p_i \le 1$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Failure at any stage resets to stage `0`, creating a cyclic dependency on `E[0]`.
2. **Data structure:** A single `double e` tracking the expected time to reach stage `i + 1` from stage `0`.
3. **Algorithm sketch:** Let `T[k]` be the expected time to pass stages `0..k-1` starting from `0`. To pass stage `k`, you first reach `k` (`T[k]` minutes), spend `1` minute on stage `k`, and with probability `1 - p[k]` restart (`T[k+1]` extra minutes).

</details>

**Approach:**  
Let $T_k$ be the expected minutes to reach stage $k$ starting from stage $0$ ($T_0 = 0$). To advance from stage $0$ to stage $k + 1$, you must first reach stage $k$ (expected $T_k$ minutes), then attempt stage $k$ ($1$ minute). With probability $p_k$ you succeed; with probability $1 - p_k$ you reset to stage $0$ and still need $T_{k+1}$ more minutes:
$$T_{k+1} = T_k + 1 + (1 - p_k) T_{k+1} \implies p_k T_{k+1} = T_k + 1 \implies T_{k+1} = \frac{T_k + 1}{p_k}$$

```java
// dsa/problems/dp/UnreliableServerRetries.java
public double expectedServerMinutes(double[] p) {
    double e = 0.0;
    for (double prob : p) {
        e = (e + 1.0) / prob;
    }
    return e;
}
```

**Dry Run:**  
For `p = [0.5, 0.5]`:
- `T_0 = 0.0`
- `T_1 = (0.0 + 1.0) / 0.5 = 2.0`
- `T_2 = (2.0 + 1.0) / 0.5 = 6.0`

**Complexity:**
- **Time:** $O(N)$ — single pass over `p`.
- **Space:** $O(1)$ — constant extra memory.

**Edge Cases Checklist:**
- [ ] All `p[i] == 1.0` (returns `N`)
- [ ] `N = 1` (geometric distribution: `1 / p[0]`)
- [ ] Very small `p[i]` can cause `T` to grow exponentially ($O(\prod 1/p_i)$)

**Follow-Up Variations:**
- *Failure retries only the current stage:* $T_{k+1} = T_k + 1/p_k$.

**Also Solve:** [Problem 2: Sticker Album Completion](#problem-2-sticker-album-completion-easy--pattern-expected-value-dp--coupon-collector)

**Verified:** Unit tests + randomized Gaussian-elimination stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.04 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Random Walk on Weighted DAG (`Hard` | Pattern: `Expected Value DP — DAG`)

**Statement:**  
Given a directed acyclic graph (DAG) with $N$ nodes ($2 \le N \le 1000$) and weighted directed edges `(u, v, w)`. Starting at node `0`, at each node `u != N - 1`, you pick one of `u`'s outgoing edges uniformly at random and add its weight `w` to your total cost, stopping when you reach node `N - 1`. Every node can reach `N - 1`, and `N - 1` has out-degree `0`. Compute the expected total cost from `0` to `N - 1`.

**Examples:**
- **Example 1:** `N = 3, edges = [[0,1,2], [0,2,4], [1,2,3]]` -> `output = 4.500000` (*Explanation: From `0`, half the time go `0->2` (cost 4), half go `0->1->2` (cost 2+3=5). Average = `4.5`.*)
- **Example 2:** `N = 2, edges = [[0,1,7]]` -> `output = 7.000000`

**Constraints:**
- $2 \le N \le 1000$
- $1 \le M \le 5000$
- $0 \le w \le 10^4$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Acyclic random walk with terminal node `N - 1`.
2. **Data structure:** Adjacency list, `indeg` array for Kahn's topological sort, and `double[] dp` for `E[u]`.
3. **Algorithm sketch:** Compute topological order, then iterate backward from `N - 1` to `0`: `dp[u] = avg(w + dp[v])`.

</details>

**Approach:**  
By linearity of expectation, $E[u] = \frac{1}{\deg^+(u)} \sum_{(u,v,w)} (w + E[v])$, with $E[N - 1] = 0$. Computing Kahn's topological order ensures that when we evaluate `dp[u]` in reverse topological order, `dp[v]` has already been finalized for every successor `v`.

```java
// dsa/problems/dp/RandomWalkWeightedDag.java
public double expectedDagWeight(int n, int[][] edges) {
    List<List<int[]>> adj = new ArrayList<>(n);
    int[] indeg = new int[n];
    for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
    for (int[] e : edges) {
        adj.get(e[0]).add(new int[]{e[1], e[2]});
        indeg[e[1]]++;
    }
    ArrayDeque<Integer> q = new ArrayDeque<>();
    for (int i = 0; i < n; i++) {
        if (indeg[i] == 0) q.add(i);
    }
    int[] topo = new int[n];
    int idx = 0;
    while (!q.isEmpty()) {
        int u = q.poll();
        topo[idx++] = u;
        for (int[] e : adj.get(u)) {
            if (--indeg[e[0]] == 0) q.add(e[0]);
        }
    }
    double[] dp = new double[n];
    for (int i = n - 1; i >= 0; i--) {
        int u = topo[i];
        List<int[]> out = adj.get(u);
        if (out.isEmpty()) continue;
        double sum = 0.0;
        for (int[] e : out) {
            sum += e[1] + dp[e[0]];
        }
        dp[u] = sum / out.size();
    }
    return dp[0];
}
```

**Dry Run:**  
For `N = 3, edges = [[0,1,2], [0,2,4], [1,2,3]]`:
- Topological order: `[0, 1, 2]`.
- Reverse pass:
  - `u = 2`: `out` empty $\to$ `dp[2] = 0.0`.
  - `u = 1`: `dp[1] = (3 + dp[2]) / 1 = 3.0`.
  - `u = 0`: `dp[0] = ((2 + dp[1]) + (4 + dp[2])) / 2 = (5.0 + 4.0) / 2 = 4.5`.

**Complexity:**
- **Time:** $O(N + M)$ — Kahn's sort + single backward pass over all edges.
- **Space:** $O(N + M)$ — adjacency list and topological array.

**Edge Cases Checklist:**
- [ ] Disconnected nodes with `indeg == 0` that don't affect `0` (handled cleanly by Kahn's)
- [ ] Multiple parallel edges between the same `(u, v)`
- [ ] `0`-weight edges

**Follow-Up Variations:**
- *Non-uniform transition probabilities:* Replace `/ out.size()` with weighted sum `sum(p_uv * (w + dp[v]))`.

**Also Solve:** [12 — DP on DAGs](./12-dp-on-dags.md)

**Verified:** Unit tests + randomized path-enumeration stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.70 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Computing `E[u]` forward from `0` | Wrong averages because path probabilities aren't uniform across states | Always compute Expected Value **backward** from terminal states (`E[target] = 0`) |
| Integer division `(N / (N - i))` | Truncates fractional expectations to integers | Cast numerator to `(double)` |
| Forgetting to isolate self-loops | Infinite recursion or wrong `E[s]` | Move `q * E[s]` to the LHS and divide by `(1 - q)` |
| Subtracting expired states indiscriminately in sliding window | Terminal states `>= K` pollute or get subtracted from `windowSum` | Only add/remove states strictly `< K` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why do we compute Expected Value DP backward from the target, whereas Probability DP can go forward?</summary>

For expected value, `E[u] = cost(u) + sum(p(u->v) * E[v])` depends only on the future from `u`, so `E[target] = 0` is a clean base case. Going forward requires tracking *both* the probability of reaching `u` and the expected cost accumulated so far, which is more error-prone.

</details>

<details>
<summary>2. What if the state graph has cycles that are not simple self-loops?</summary>

If cycles have no topological order, we cannot compute `E[u]` in a single pass. For small $N$ ($N \le 300$), write the linear system $E_u - \sum p_{uv} E_v = c_u$ and solve it with Gaussian elimination in $O(N^3)$.

</details>

## 10. Quick Revise Card
- **Recognise:** "Probability of..." or "Expected steps/cost until...".
- **Core Template (~10 lines):**
```java
double[] dp = new double[n];
for (int i = n - 1; i >= 0; i--) {
    int u = topo[i];
    if (adj.get(u).isEmpty()) continue;
    double sum = 0;
    for (int[] e : adj.get(u)) sum += e[1] + dp[e[0]];
    dp[u] = sum / adj.get(u).size();
}
```
- **Complexity:** Time $O(N)$ to $O(V + E)$ | Space $O(N)$ to $O(V + E)$
- **Three Pitfalls:** (1) Integer division (2) Computing expectation forward without weighting by reach probability (3) Unhandled self-loops.
- **60-Second Spoken Recap:** "Use backward DP from terminal states (`E[target] = 0`) via linearity of expectation. Eliminate self-loops algebraically ($E = (1 + \dots)/p$), and use sliding windows when transitions are uniform over a range."
- **Flashcards:**
  - **Q1:** What is `E[target]` in backward expectation DP? **A1:** `0.0`.
  - **Q2:** How do you resolve `E[s] = 1 + (1-p)E[s] + p*E[s']`? **A2:** `E[s] = 1/p + E[s']`.
  - **Q3:** What is the expected packs to collect all $N$ coupons? **A3:** $N \sum_{i=1}^N \frac{1}{i} = O(N \log N)$.
  - **Q4:** How do you speed up uniform $M$-range transitions? **A4:** Maintain a sliding `windowSum`.
  - **Q5:** When is Gaussian elimination needed? **A5:** When transitions form general cycles without a DAG order.

## 11. Further Reading
- [Official Oracle JDK Docs](https://docs.oracle.com/en/java/javase/25/docs/api/index.html)
- [CP-Algorithms: Expected Value & Markov Chains](https://cp-algorithms.com/)

---

**Navigation:** [<- Previous](./15-digit-dp.md) | [Module Index](./README.md) | [Next ->](./17-dp-optimisation-overview.md)
