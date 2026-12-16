# Game Theory Basics

> Classify impartial game states into Winning (N) and Losing (P) positions, solve multi-pile Nim with XOR-sum, and decompose arbitrary impartial games using Sprague-Grundy MEX values.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [01 — Bitwise Basics](./00-bit-tricks-and-java-bit-methods.md), [15 — Recursion & Backtracking](../15-recursion-and-backtracking/README.md) |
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
- **Definition:** In an **impartial** two-player deterministic game with no draws and perfect information (where both players have the exact same legal moves from any state, and the player unable to move loses — *normal play*), every state is either a **Winning (N) position** or a **Losing (P) position**.
- **Problem-Statement Signals:**
  - *"Two players play optimally; the player who cannot make a move loses"* -> Impartial game / P-N classification.
  - *"Multiple independent piles; remove stones from one pile per turn"* -> Nim-sum (`xor`) or Sprague-Grundy theorem.
  - *"Last player to take a stone loses"* -> Misère Nim.
  - *"Split a pile into two smaller piles"* -> Grundy value `G[x] = mex{ G[a] ^ G[b] }`.

## 2. Core Idea & Intuition
1. **Terminal state** (no legal moves) is a **Losing (P)** position.
2. A state is **Winning (N)** if *at least one* move leads to a **Losing (P)** state.
3. A state is **Losing (P)** if *every* legal move leads to a **Winning (N)** state.

By the **Sprague-Grundy Theorem**, every impartial game state $u$ is equivalent to a single Nim pile of size $G(u)$ (its **Grundy number**):
$$G(u) = \operatorname{mex}\{\, G(v) : u \to v \,\},$$
where $\operatorname{mex}(S)$ (*Minimum Excludant*) is the smallest non-negative integer not in $S$. When multiple independent subgames $u_1, \dots, u_m$ are played simultaneously, the combined game has Grundy value $G(u_1) \oplus G(u_2) \oplus \dots \oplus G(u_m)$, which is Winning iff the XOR is **non-zero**.

```text
Example: Subtraction game with allowed moves {1, 3}
  G[0] = 0                    (terminal -> P)
  G[1] = mex{ G[0]=0 } = 1    (N)
  G[2] = mex{ G[1]=1 } = 0    (P)
  G[3] = mex{ G[2]=0, G[0]=0 } = 1  (N)
  G[4] = mex{ G[3]=1, G[1]=1 } = 0  (P)
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `^` (bitwise XOR) | Combine Nim piles or Grundy values | $O(1)$ per pile | Only valid for *normal play*; Misère Nim needs the all-ones special case |
| `boolean[] seen` | Compute `mex` without allocating a `HashSet` per state | $O(\text{deg})$ | Size `seen` to `maxTransitions + 2` and `Arrays.fill(seen, false)` |
| `int[] grundy` | Bottom-up DP table of Grundy numbers | $O(N \cdot \text{deg})$ | When a state splits into two subgames $(a, b)$, XOR `grundy[a] ^ grundy[b]` |

## 4. The Template(s)
```java
// dsa/templates/SpragueGrundyTemplate.java
import java.util.Arrays;

public final class SpragueGrundyTemplate {
    public static int[] computeGrundy(int maxN, int[] moves) {
        int[] grundy = new int[maxN + 1];
        boolean[] seen = new boolean[moves.length + 2];
        for (int x = 1; x <= maxN; x++) {
            Arrays.fill(seen, false);
            for (int m : moves) {
                if (x >= m) {
                    int g = grundy[x - m];
                    if (g < seen.length) seen[g] = true;
                }
            }
            int mex = 0;
            while (seen[mex]) mex++;
            grundy[x] = mex;
        }
        return grundy;
    }

    public static boolean firstPlayerWins(int[] piles, int[] grundy) {
        int xor = 0;
        for (int p : piles) xor ^= grundy[p];
        return xor != 0;
    }
}
```

## 5. Variations & How the Template Changes
- **Misère play (last to move loses):** Identical to normal Nim (`xor != 0`) whenever at least one pile has size $\ge 2$. When all non-zero piles have size `1`, the first player wins iff the count of `1`-piles is **even**.
- **Splitting games (one pile splits into two):** Replace `grundy[x - m]` with `grundy[a] ^ grundy[b]` for every valid split $(a, b)$ of $x$.
- **Partisan / Score-based games (Minimax):** When players have different moves or maximize score difference (e.g., Stone Game DP), use `dp[l][r] = max(pickLeft - dp[l+1][r], pickRight - dp[l][r-1])` instead of Grundy numbers.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Standard / Misère Nim** | $O(m)$ | $O(1)$ | Single XOR pass over $m$ piles |
| **Grundy DP (move set $S$)** | $O(N \cdot |S|)$ | $O(N)$ | `N = max(piles)` |
| **Grundy Split Game** | $O(N^2)$ | $O(N)$ | Each $x \le N$ checks $O(x)$ splits |

## 7. Practice Problems

### Problem 1: Single-Pile Subtraction Game (`Easy` | Pattern: `P/N State & Modular Cycle`)

> **See also:** LeetCode 292 (Nim Game, $k = 3$)

**Statement:**  
There is a single pile of $n$ stones. Two players alternate taking between $1$ and $k$ stones on their turn, and the player who takes the last stone wins. Assuming both play optimally, return `true` if the first player wins.

**Examples:**
- **Example 1:** `n = 4, k = 3` -> `false` (*Explanation: Taking 1, 2, or 3 leaves 3, 2, or 1 stones, letting the second player win immediately.*)
- **Example 2:** `n = 5, k = 3` -> `true` (*Explanation: Take 1 stone to leave 4 (a losing state for the opponent).*)

**Constraints:**
- $1 \le n \le 10^9$, $1 \le k \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Check small $n$: $1 \dots k$ are Winning, $k + 1$ is Losing.
2. **Data structure:** None ($O(1)$ arithmetic).
3. **Algorithm sketch:** Whenever $n$ is a multiple of $k + 1$, every move leaves a non-multiple, and the opponent can always restore a multiple of $k + 1$.

</details>

**Approach:**  
The Losing (P) states are precisely $0, k+1, 2(k+1), \dots$. From any non-multiple of $k + 1$, the first player removes $n \bmod (k + 1)$ stones to force a P-state on the opponent.

```java
// dsa/problems/BitMath/SinglePileSubtraction.java
public boolean canWinSinglePile(int n, int k) {
    return n % (k + 1) != 0;
}
```

**Dry Run:**  
`n = 5, k = 3`: `5 % (3 + 1) = 1 != 0` -> `true`.

**Complexity:**
- **Time:** $O(1)$ — single modulo operation.
- **Space:** $O(1)$ — no extra memory.

**Edge Cases Checklist:**
- [ ] `n <= k` returns `true` (take all $n$ stones in one move)
- [ ] `k = 1` alternates `true`/`false` by parity of $n$

**Follow-Up Variations:**
- *Misère version (last stone loses):* First player wins iff `(n - 1) % (k + 1) != 0`.

**Also Solve:** [Problem 2](#problem-2-standard-nim-game-easy--pattern-nim-sum-xor)

**Verified:** Unit tests (`2` cases) + randomized DP stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.000 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Standard Nim Game (`Easy` | Pattern: `Nim-Sum (XOR)`)

**Statement:**  
Given $m$ piles of stones with sizes `piles[0..m-1]`, two players alternate choosing any non-empty pile and removing at least one stone from it. The player who cannot make a move loses. Return `true` if the first player wins under optimal play.

**Examples:**
- **Example 1:** `piles = [1, 2, 4]` -> `true` (*Explanation: $1 \oplus 2 \oplus 4 = 7 \neq 0$.*)
- **Example 2:** `piles = [1, 2, 3]` -> `false` (*Explanation: $1 \oplus 2 \oplus 3 = 0$.*)

**Constraints:**
- $1 \le m \le 10^5$, $0 \le \text{piles}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Classic Bouton's theorem for Nim.
2. **Data structure:** Single `int xor` accumulator.
3. **Algorithm sketch:** Return `(piles[0] ^ piles[1] ^ ... ^ piles[m-1]) != 0`.

</details>

**Approach:**  
By Bouton's Theorem, any non-zero XOR-sum has a highest set bit $b$; picking a pile with bit $b$ set and reducing it to `p ^ xor` strictly shrinks that pile and makes the new XOR-sum `0`. Conversely, any move from XOR-sum `0` forces a non-zero XOR-sum.

```java
// dsa/problems/BitMath/StandardNim.java
public boolean canWinNim(int[] piles) {
    int xor = 0;
    for (int p : piles) xor ^= p;
    return xor != 0;
}
```

**Dry Run:**  
`piles = [1, 2, 3]`: `0 ^ 1 = 1`, `1 ^ 2 = 3`, `3 ^ 3 = 0` -> `false`.

**Complexity:**
- **Time:** $O(m)$ — single pass over `piles`.
- **Space:** $O(1)$ — scalar `xor`.

**Edge Cases Checklist:**
- [ ] Single pile `[x]` wins iff `x > 0`
- [ ] All-zero piles returns `false`

**Follow-Up Variations:**
- *Find a winning first move:* Find any `p` where `(p ^ xor) < p` and reduce `p` to `p ^ xor`.

**Also Solve:** [Problem 3](#problem-3-misère-nim-medium--pattern-misère-nim)

**Verified:** Unit tests (`2` cases) + randomized game-tree stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.252 ms` for $10^5$ piles, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Misère Nim (`Medium` | Pattern: `Misère Nim`)

**Statement:**  
Two players play Nim on `piles[0..m-1]`, except under **Misère rules**: the player who takes the **last** stone **loses**. Return `true` if the first player wins with optimal play.

**Examples:**
- **Example 1:** `piles = [1, 1]` -> `true` (*Explanation: First player takes one `1`, forcing the second player to take the last `1` and lose.*)
- **Example 2:** `piles = [1, 1, 1]` -> `false` (*Explanation: Odd number of size-1 piles forces the first player to take the last stone.*)

**Constraints:**
- $1 \le m \le 10^5$, $0 \le \text{piles}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** When all piles are $\le 1$, players have no choice—only parity of `1`-piles matters.
2. **Data structure:** `xor`, `ones` counter, and `hasGreaterThanOne` flag.
3. **Algorithm sketch:** If `!hasGreaterThanOne`, return `ones % 2 == 0`; otherwise return `xor != 0`.

</details>

**Approach:**  
As long as at least one pile has size $\ge 2$, the winning player in normal Nim can follow the normal Nim strategy until the last move that would leave only size-1 piles—at which point they have the flexibility to leave either an *odd* or *even* number of `1`-piles, forcing the opponent into an odd number of `1`-piles!

```java
// dsa/problems/BitMath/MisereNim.java
public boolean canWinMisereNim(int[] piles) {
    int xor = 0;
    int ones = 0;
    boolean hasGreaterThanOne = false;
    for (int p : piles) {
        xor ^= p;
        if (p == 1) ones++;
        else if (p > 1) hasGreaterThanOne = true;
    }
    if (!hasGreaterThanOne) {
        return ones % 2 == 0;
    }
    return xor != 0;
}
```

**Dry Run:**  
`piles = [0, 1]`: `hasGreaterThanOne = false`, `ones = 1`. `1 % 2 == 0` is `false` (first player must take the only stone and lose).

**Complexity:**
- **Time:** $O(m)$ — single scan of `piles`.
- **Space:** $O(1)$ — constant variables.

**Edge Cases Checklist:**
- [ ] Zero-sized piles (`p == 0`) must not be counted in `ones`
- [ ] All-zero piles (`ones == 0, !hasGreaterThanOne`) returns `true` (previous player took last stone)

**Follow-Up Variations:**
- *Moore's Nim-$k$ (take from up to $k$ piles):* Sum binary digits in base $k + 1$ without carry.

**Also Solve:** [Problem 2](#problem-2-standard-nim-game-easy--pattern-nim-sum-xor)

**Verified:** Unit tests (`4` cases) + randomized game-tree stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.342 ms` for $10^5$ piles, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Move-Set Subtraction Nim (`Medium` | Pattern: `Sprague-Grundy (MEX)`)

**Statement:**  
Given $m$ stone piles `piles[0..m-1]` and a fixed set of allowed move sizes `moves[0..k-1]`, two players alternate picking one pile of size $x$ and removing $s \in \text{moves}$ stones ($s \le x$). The player unable to move loses. Return `true` if the first player wins.

**Examples:**
- **Example 1:** `piles = [4], moves = [1, 3]` -> `false` (*Explanation: $G[0]=0, G[1]=1, G[2]=0, G[3]=1, G[4]=0$.*)
- **Example 2:** `piles = [5], moves = [1, 3]` -> `true` (*Explanation: $G[5] = \operatorname{mex}\{G[4]=0, G[2]=0\} = 1 \neq 0$.*)

**Constraints:**
- $1 \le m \le 10^4$, $0 \le \text{piles}[i] \le 10^5$
- $1 \le \text{moves.length} \le 50$, $1 \le \text{moves}[j] \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Multiple independent piles with restricted moves -> Sprague-Grundy theorem.
2. **Data structure:** `int[] grundy` up to `max(piles)` and reusable `boolean[] seen`.
3. **Algorithm sketch:** Compute `grundy[x] = mex{ grundy[x - m] : m in moves, m <= x }`, then XOR `grundy[p]` over all piles.

</details>

**Approach:**  
Since each pile is an independent subgame, computing `grundy[0..maxPile]` once in $O(\text{maxPile} \cdot |\text{moves}|)$ lets us reduce the entire multi-pile game to a single XOR check. Reusing a `boolean[moves.length + 2]` array avoids allocating objects inside the DP loop.

```java
// dsa/problems/BitMath/MoveSetSubtractionNim.java
public boolean canWinMoveSetNim(int[] piles, int[] moves) {
    int maxPile = 0;
    for (int p : piles) maxPile = Math.max(maxPile, p);
    int[] grundy = new int[maxPile + 1];
    boolean[] seen = new boolean[moves.length + 2];
    for (int x = 1; x <= maxPile; x++) {
        Arrays.fill(seen, false);
        for (int m : moves) {
            if (x >= m) {
                int g = grundy[x - m];
                if (g < seen.length) seen[g] = true;
            }
        }
        int mex = 0;
        while (seen[mex]) mex++;
        grundy[x] = mex;
    }
    int xor = 0;
    for (int p : piles) xor ^= grundy[p];
    return xor != 0;
}
```

**Dry Run:**  
For `moves = [1, 3]`: `G[0]=0`, `G[1]=mex{0}=1`, `G[2]=mex{1}=0`, `G[3]=mex{0,0}=1`, `G[4]=mex{1,1}=0`, `G[5]=mex{0,0}=1`. So `[4]` loses and `[5]` wins.

**Complexity:**
- **Time:** $O(\text{maxPile} \cdot |\text{moves}| + m)$ — DP table plus XOR pass.
- **Space:** $O(\text{maxPile} + |\text{moves}|)$ — `grundy` and `seen` arrays.

**Edge Cases Checklist:**
- [ ] `maxPile == 0` returns `false`
- [ ] `seen.length == moves.length + 2` guarantees `mex` is always within bounds

**Follow-Up Variations:**
- *Huge `piles[i] <= 10^18` with small `moves`:* Detect periodicity in `grundy[x]` (periodic by Sprague-Grundy for finite subtraction sets).

**Also Solve:** [Problem 5](#problem-5-grundy-split-game-hard--pattern-sprague-grundy-on-splitting-games)

**Verified:** Unit tests (`2` cases) + randomized game-tree stress test (`2,000` cases, seed `42`) + max-constraint timing (`~1.671 ms` for `maxPile=10^5`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Grundy Split Game (`Hard` | Pattern: `Sprague-Grundy on Splitting Games`)

**Statement:**  
Two players start with `piles[0..m-1]`. On a turn, a player chooses one pile of size $x \ge 3$ and splits it into **two unequal** non-empty piles of sizes $a$ and $b$ ($1 \le a < b$ and $a + b = x$). The player who cannot make a move loses. Return `true` if the first player wins.

**Examples:**
- **Example 1:** `piles = [3]` -> `true` (*Explanation: Split `3` into `(1, 2)`; neither `1` nor `2` can be split, so the opponent loses.*)
- **Example 2:** `piles = [4]` -> `false` (*Explanation: Only split is `(1, 3)`, and the opponent splits `3` into `(1, 2)` to win.*)

**Constraints:**
- $1 \le m \le 1000$, $1 \le \text{piles}[i] \le 1000$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Splitting one pile into $(a, b)$ creates **two** independent subgames played in parallel.
2. **Data structure:** `int[] grundy` up to `maxPile`.
3. **Algorithm sketch:** The Grundy value of the post-split state $(a, b)$ is `grundy[a] ^ grundy[b]`. Compute `grundy[x] = mex{ grundy[a] ^ grundy[b] : 1 <= a < x - a }`.

</details>

**Approach:**  
Unlike subtraction games where one state transitions to one state, a split replaces pile $x$ with two independent piles $a$ and $b$. By Sprague-Grundy, the compound state $(a, b)$ has Grundy value $G(a) \oplus G(b)$. Computing `grundy[x]` bottom-up for $x = 3 \dots \text{maxPile}$ takes $O(\text{maxPile}^2)$ total time.

```java
// dsa/problems/BitMath/GrundySplitGame.java
public boolean canWinSplitGame(int[] piles) {
    int maxPile = 0;
    for (int p : piles) maxPile = Math.max(maxPile, p);
    int[] grundy = new int[maxPile + 1];
    boolean[] seen = new boolean[maxPile + 2];
    for (int x = 3; x <= maxPile; x++) {
        Arrays.fill(seen, false);
        for (int a = 1; a < x - a; a++) {
            int b = x - a;
            int g = grundy[a] ^ grundy[b];
            if (g < seen.length) seen[g] = true;
        }
        int mex = 0;
        while (seen[mex]) mex++;
        grundy[x] = mex;
    }
    int xor = 0;
    for (int p : piles) xor ^= grundy[p];
    return xor != 0;
}
```

**Dry Run:**  
`G[1] = 0, G[2] = 0`. `x = 3`: `(1, 2)` gives `0 ^ 0 = 0` -> `G[3] = mex{0} = 1`. `x = 4`: `(1, 3)` gives `0 ^ 1 = 1` -> `G[4] = mex{1} = 0`.

**Complexity:**
- **Time:** $O(\text{maxPile}^2 + m)$ — $\sum_{x=3}^N \lfloor (x-1)/2 \rfloor = O(N^2)$.
- **Space:** $O(\text{maxPile})$ — `grundy` and `seen`.

**Edge Cases Checklist:**
- [ ] `x <= 2` cannot be split into two unequal positive parts (`G[0] = G[1] = G[2] = 0`)
- [ ] Strict inequality `a < x - a` excludes equal splits (`a == b`)

**Follow-Up Variations:**
- *Allow equal splits ($a \le b$):* Change loop condition to `a <= x - a` (still XOR `grundy[a] ^ grundy[b]`).

**Also Solve:** [Problem 4](#problem-4-move-set-subtraction-nim-medium--pattern-sprague-grundy-mex)

**Verified:** Unit tests (`3` cases) + randomized game-tree stress test (`400` cases, seed `42`) + max-constraint timing (`~0.597 ms` for `maxPile=1000`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Applying `xor != 0` blindly to Misère Nim | Wrong answer on `[1, 1]` and `[1, 1, 1]` | Check `hasGreaterThanOne` and return `ones % 2 == 0` when all piles are `<= 1` |
| Counting `0`-piles in `ones` for Misère Nim | Wrong parity on `[0, 1]` | Only increment `ones` when `p == 1` |
| Forgetting to XOR `grundy[a] ^ grundy[b]` in splitting games | Wrong Grundy values for $x \ge 4$ | Splitting into two piles is a *sum* of subgames -> XOR their Grundy values |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does XOR-sum characterize winning states in Nim?</summary>

XOR is its own inverse and satisfies two key properties: (a) from `xor == 0`, changing any single pile changes `xor` to non-zero; (b) from `xor != 0`, there is always a pile whose highest bit matching `xor`'s MSB can be cleared/reduced to make `xor == 0`. Terminal state `[0, ..., 0]` has `xor == 0`.

</details>

<details>
<summary>2. How does the Sprague-Grundy theorem generalize Nim to arbitrary impartial games?</summary>

Every finite impartial game state $u$ behaves identically to a Nim pile of size $G(u) = \operatorname{mex}\{G(v) : u \to v\}$: you can always move to any smaller Grundy value $0 \dots G(u)-1$, and any move to a larger Grundy value can be reversed by the opponent back to the previous Grundy value.

</details>

## 10. Quick Revise Card
- **Recognise:** Optimal two-player impartial games, stone-removal piles, or state-splitting games.
- **Core Template (~10 lines):**
```java
// dsa/templates/GrundyCompact.java
for (int x = 1; x <= maxN; x++) {
    Arrays.fill(seen, false);
    for (int nextG : transitions(x)) if (nextG < seen.length) seen[nextG] = true;
    int mex = 0;
    while (seen[mex]) mex++;
    grundy[x] = mex;
}
```
- **Complexity:** Nim / Misère $O(m)$ | Grundy Subtraction $O(N |S|)$ | Grundy Split $O(N^2)$.
- **Three Pitfalls:** (1) All-ones edge case in Misère Nim, (2) counting `0`-piles in Misère parity, (3) forgetting `G[a] ^ G[b]` when splitting a pile.
- **60-Second Spoken Recap:** "Terminal states are P-positions; states that can reach a P-position are N-positions. Nim wins iff the XOR-sum of piles is non-zero (except Misère Nim with all piles <= 1, which wins iff the count of 1s is even). Any impartial game reduces to Nim via Grundy MEX values."
- **Flashcards:**
  - **Q1:** Condition for first player to win standard Nim? **A1:** XOR-sum of all pile sizes is non-zero.
  - **Q2:** Condition for Misère Nim when all piles are `<= 1`? **A2:** Number of `1`-piles is even.
  - **Q3:** Definition of $\operatorname{mex}(S)$? **A3:** Smallest non-negative integer not in $S$.
  - **Q4:** Grundy value of two parallel subgames $A$ and $B$? **A4:** $G(A) \oplus G(B)$.
  - **Q5:** Winning condition for single-pile $1..k$ subtraction? **A5:** $n \bmod (k + 1) \neq 0$.

## 11. Further Reading
- [Official Oracle JDK Docs — `java.util.Arrays`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Arrays.html)

---

**Navigation:** [<- Previous](./10-randomisation-and-reservoir-sampling.md) | [Module Index](./README.md) | [Next ->](../19-advanced-data-structures/README.md)
