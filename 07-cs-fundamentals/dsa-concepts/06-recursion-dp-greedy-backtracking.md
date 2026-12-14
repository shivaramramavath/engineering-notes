# Recursion, Dynamic Programming, Greedy & Backtracking

> **Summary:** These four algorithmic paradigms solve multi-step decision problems by decomposing into subproblems—differing in whether they explore all paths (Backtracking), cache overlapping subproblems (DP), or commit irrevocably to local optima (Greedy).

| Attribute | Details |
| :--- | :--- |
| **Subject** | DSA Concepts |
| **Level** | Intermediate |
| **Prerequisites** | [Complexity Analysis](./00-complexity-analysis.md), [Graphs & Traversals](./04-graphs-and-traversals.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 35–45 min |
| **Status** | Complete |

---

## Table of Contents
- [1. What It Is](#1-what-it-is)
- [2. Why It Exists](#2-why-it-exists)
- [3. Intuition & Analogy](#3-intuition--analogy)
- [4. How It Works](#4-how-it-works)
- [5. Key Terms](#5-key-terms)
- [6. Worked Example / Numerical](#6-worked-example--numerical)
- [7. Advantages, Disadvantages & Trade-Offs](#7-advantages-disadvantages--trade-offs)
- [8. Comparison Table](#8-comparison-table)
- [9. Real-World Usage](#9-real-world-usage)
- [10. Common Misconceptions](#10-common-misconceptions)
- [11. Quick Revision](#11-quick-revision)
- [12. Interview Questions with Answers](#12-interview-questions-with-answers)
- [13. Practice Problems with Solutions](#13-practice-problems-with-solutions)
- [14. Further Reading](#14-further-reading)

---

## 1. What It Is
- **Recursion:** Solving a problem by reducing it to smaller instances of itself until hitting a **base case**.
- **Divide & Conquer:** Splitting a problem into **disjoint** (non-overlapping) subproblems, solving each recursively, and combining results (e.g., Merge Sort).
- **Dynamic Programming (DP):** Solving problems with **optimal substructure** and **overlapping subproblems** by computing each unique state once and storing it—either top-down (**memoization**) or bottom-up (**tabulation**).
- **Greedy:** Making the locally optimal choice at each step without backtracking, valid only when the problem satisfies the **greedy-choice property** and optimal substructure.
- **Backtracking:** Exploring a **decision tree** of all valid candidates via DFS, **pruning** invalid branches early and undoing state changes on return.

## 2. Why It Exists
Naive brute-force recursion re-computes identical subproblems exponentially many times (e.g., $O(2^n)$ for Fibonacci). These paradigms provide a structured decision framework:
- When you must **enumerate all valid combinations/configurations**, use **Backtracking**.
- When you need an **exact optimum** and subproblems repeat, use **DP** to collapse exponential trees into polynomial DAGs.
- When a local choice can be **proven** never to hurt the global optimum, **Greedy** eliminates the DP table entirely for $O(n)$ or $O(n \log n)$ speed.

## 3. Intuition & Analogy
- **Recursion:** Nested Russian dolls—open each doll until you reach the smallest solid doll (base case).
- **Backtracking:** Solving a Sudoku puzzle in pencil—try a number, move forward, and if you hit a contradiction, erase it and try the next candidate.
- **Dynamic Programming:** Keeping a notebook of solved math sub-expressions so you never solve `f(5)` twice; every state is computed once and looked up in $O(1)$.
- **Greedy:** Making change with US coins (`25¢, 10¢, 5¢, 1¢`) by always picking the largest coin that fits—fast and optimal for standard coins, though it fails for arbitrary denominations like `{1, 3, 4}` for target `6` (Greedy picks `4+1+1 = 3` coins; DP finds `3+3 = 2` coins).

## 4. How It Works

```mermaid
flowchart TD
    P["Multi-Step Decision Problem"] --> Q1{"Need all valid solutions / combinations?"}
    Q1 -- "Yes" --> BT["Backtracking (DFS + Choose / Explore / Unchoose + Pruning)"]
    Q1 -- "No (Optimization / Counting)" --> Q2{"Does local best choice guarantee global optimum?"}
    Q2 -- "Yes (Proven via Exchange Arg)" --> GR["Greedy: O(n) or O(n log n), O(1) extra space"]
    Q2 -- "No" --> Q3{"Overlapping subproblems + Optimal substructure?"}
    Q3 -- "Yes" --> DP["Dynamic Programming (Memoization or Tabulation)"]
    Q3 -- "No (Independent subproblems)" --> DC["Divide & Conquer (e.g., Merge Sort)"]
```

### DP Mechanics: Top-Down vs. Bottom-Up
1. **Top-Down (Memoization):** Write the natural recurrence recursively and cache `memo[state]`. Only visits reachable states; incurs recursion stack overhead.
2. **Bottom-Up (Tabulation):** Order states topologically (e.g., increasing index/capacity) and fill an iterative table. Avoids recursion stack, allows **space optimization** (e.g., rolling 1D array instead of 2D table in 0/1 Knapsack), and has better cache locality.

### Proving Greedy Correctness: The Exchange Argument
To prove a greedy algorithm is optimal:
1. Assume an arbitrary optimal solution $O$ differs from the greedy solution $G$ at the first step.
2. Show that you can **swap** $O$'s choice with $G$'s greedy choice without worsening the objective and while keeping $O$ valid.
3. By induction, $G$ is as good as $O$.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Base Case** | Condition that terminates recursion without making further recursive calls. |
| **Call Stack** | LIFO stack of active function frames; limits recursion depth (risking Stack Overflow). |
| **Tail Recursion** | Recursion where the recursive call is the very last action; some compilers optimize it to $O(1)$ stack. |
| **Optimal Substructure** | Optimal solution to a problem can be built from optimal solutions to its subproblems. |
| **Overlapping Subproblems** | The same subproblem states are reached repeatedly across different branches. |
| **Memoization vs. Tabulation** | Top-down recursive caching vs. bottom-up iterative table filling. |
| **State & Transition** | The minimal parameters uniquely identifying a subproblem, and the recurrence linking states. |
| **Pruning** | Cutting off backtracking branches early when they violate constraints or cannot beat the best-known bound (Branch & Bound). |

## 6. Worked Example / Numerical

### Example A: 0/1 Knapsack (DP vs. Greedy Failure)
Capacity $W = 50$. Items:
- Item A: weight $10$, value $60$ (ratio $6.0$)
- Item B: weight $20$, value $100$ (ratio $5.0$)
- Item C: weight $30$, value $120$ (ratio $4.0$)

- **Greedy by value/weight ratio (0/1):** Picks A ($10$), then B ($20$), total weight $30$, value $160$. Item C ($30$) doesn't fit!
- **DP (`dp[w]` = max value for capacity `w`):** Evaluates both taking and skipping each item, discovering **B + C** ($20 + 30 = 50$) yields **$220$**.
- *(Note: If items are divisible—**Fractional Knapsack**—Greedy by ratio IS optimal: A + B + 2/3 of C = $240$.)*

### Example B: Fibonacci Complexity Collapse
- **Naive Recursion:** $T(n) = T(n-1) + T(n-2) + O(1) \implies \Theta(\phi^n) \approx O(1.618^n)$ time, $O(n)$ stack.
- **Memoization / Tabulation:** $n+1$ unique states, $O(1)$ per state $\implies \Theta(n)$ time, $\Theta(n)$ space.
- **Space-Optimized Tabulation:** Keep only `prev2, prev1` $\implies \Theta(n)$ time, $\Theta(1)$ space.

## 7. Advantages, Disadvantages & Trade-Offs
- **Recursion:** Clean, declarative code for trees/graphs; risks stack overflow on deep inputs ($n > 10^4$) and function-call overhead.
- **DP:** Converts exponential brute force into polynomial time; requires identifying compact state representations and can consume $O(n \cdot W)$ space if not space-optimized.
- **Greedy:** Fastest and simplest ($O(n)$ or $O(n \log n)$, $O(1)$ space); **dangerous** if used without proof—often fails subtly on edge cases.
- **Backtracking:** Finds all valid solutions and handles complex constraints; worst-case exponential ($O(2^n)$ or $O(n!)$), relying heavily on pruning to stay practical.

## 8. Comparison Table
| Paradigm | Subproblems Overlap? | Explores All Paths? | Typical Time | Extra Space | Optimal? |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Divide & Conquer** | No (disjoint) | N/A | $O(n \log n)$ | $O(\log n)$–$O(n)$ | Exact |
| **Dynamic Programming** | Yes | Implicitly (via DAG) | Polynomial (e.g., $O(n^2)$) | $O(n)$–$O(n^2)$ | Exact |
| **Greedy** | N/A | No (single path) | $O(n)$ or $O(n \log n)$ | $O(1)$ | Only if proven |
| **Backtracking** | Usually no | Yes (pruned DFS) | Exponential ($O(b^d)$) | $O(d)$ stack | Exact |

## 9. Real-World Usage
- **Dynamic Programming:** Text diffing (`git diff` / Myers / LCS), spellcheck edit distance (Levenshtein), bioinformatics sequence alignment, shortest paths (Bellman-Ford, Floyd-Warshall), compiler instruction selection.
- **Greedy:** Huffman data compression, Kruskal's/Prim's MST, Dijkstra's shortest path, CPU interval scheduling, LRU/LFU cache eviction heuristics.
- **Backtracking:** SAT/CSP solvers, regex engine matching, N-Queens/Sudoku solvers, compiler type inference / constraint solving.
- For language-specific recursion limits and implementations, see [Java Notes](../../01-languages/java/README.md) and [Python Notes](../../01-languages/python/02-data-structures/README.md).

## 10. Common Misconceptions
1. **"DP is just recursion with caching."** That describes *memoization*, which is only one implementation style; DP's essence is formulating a **DAG of subproblems** with optimal substructure (which can be solved bottom-up with no recursion at all).
2. **"If a greedy algorithm passes 5 test cases, it's probably right."** False—greedy heuristics are notorious for passing small examples and failing subtle counterexamples (like coin change `{1, 3, 4}` for `6`). Always test with a counterexample or exchange argument.
3. **"Backtracking and DFS are different algorithms."** Backtracking *is* DFS over an implicit state-space tree, combined with constraint pruning and state restoration ("unchoosing").

## 11. Quick Revision
- **Divide & Conquer:** Disjoint subproblems; **DP:** Overlapping subproblems + optimal substructure.
- **Memoization** (top-down, only reachable states) vs. **Tabulation** (bottom-up, no stack overflow, space-optimizable).
- **Greedy** commits locally without backtracking—requires an **exchange argument** or matroid proof.
- **Backtracking** = pruned DFS over a decision tree (choose $\to$ explore $\to$ unchoose).
- **1-Minute Spoken Interview Answer:** "Recursion solves problems via smaller self-similar subproblems down to a base case. When subproblems are disjoint, Divide and Conquer splits and combines them, as in Merge Sort. When subproblems overlap and satisfy optimal substructure, Dynamic Programming computes each state once via top-down memoization or bottom-up tabulation—often allowing space optimization to a rolling 1D array. Greedy algorithms skip the DP table by making a single locally optimal choice per step, which is faster at $O(n)$ or $O(n \log n)$ but only valid when proven via an exchange argument. Finally, Backtracking uses DFS with early pruning to systematically explore all valid configurations."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Compare Top-Down Memoization and Bottom-Up Tabulation in Dynamic Programming.</summary>

- **Concise Answer (2–5 sentences):** Top-down memoization starts from the main goal recursively and caches computed subproblem results, only evaluating states that are actually reachable. Bottom-up tabulation fills a table iteratively from base cases up in topological order, avoiding recursion stack overflow, improving cache locality, and enabling rolling-array space optimization.
- **Go Deeper:** Memoization is often easier to write when state transitions are irregular or sparse, while tabulation is preferred in production for strict stack safety and lower memory footprint.
- **Likely Follow-Up:** Does Python or Java have Tail Call Optimization (TCO)? Neither JVM nor CPython performs general TCO, so deep top-down recursion can trigger `StackOverflowError` / `RecursionError`.
- **Common Trap:** Thinking memoization and tabulation have different asymptotic *time* complexities—both visit each state once (except when many states are unreachable, where memoization can visit fewer).
</details>

<details>
<summary>2. [Basic] What two properties must a problem have for Dynamic Programming to apply?</summary>

- **Concise Answer (2–5 sentences):** First, **Optimal Substructure**: an optimal solution to the overall problem can be constructed from optimal solutions to its subproblems. Second, **Overlapping Subproblems**: the recursive decomposition visits the same subproblem states repeatedly rather than generating brand-new independent subproblems every time.
- **Go Deeper:** Additionally, the subproblem dependency graph must be a **DAG** (acyclic)—if subproblems depend on each other cyclically (like shortest paths in graphs with cycles), standard DP ordering breaks unless you bound path length (as Bellman-Ford does).
- **Likely Follow-Up:** Give an example of a problem with optimal substructure but *no* overlapping subproblems. Merge Sort (Divide & Conquer).
- **Common Trap:** Confusing "overlapping subproblems" with "overlapping intervals."
</details>

<details>
<summary>3. [Basic] Explain the "Choose, Explore, Unchoose" pattern in Backtracking.</summary>

- **Concise Answer (2–5 sentences):** At each decision step, Backtracking **chooses** a valid candidate and mutates the current state, **explores** deeper recursively, and then **unchooses** (restores the state) before trying the next sibling candidate. Restoring state allows a single shared buffer (like a list or board) to be reused across all branches instead of copying it at every node.
- **Go Deeper:** Pruning checks constraints *before* recursing (e.g., checking row/diagonal conflicts in N-Queens), cutting entire subtrees from the $O(n!)$ search space.
- **Likely Follow-Up:** What is the space complexity of Backtracking? $O(\text{recursion depth})$ for the call stack and current path, *excluding* the output list if all solutions are stored.
- **Common Trap:** Forgetting to undo the state mutation (leaving stale elements in the shared path or `visited` set) when returning from a recursive call.
</details>

<details>
<summary>4. [Intermediate] Why does Greedy work for Fractional Knapsack and Activity Selection, but fail for 0/1 Knapsack?</summary>

- **Concise Answer (2–5 sentences):** In Fractional Knapsack, you can take any fraction of an item, so filling remaining capacity with the highest value-to-weight ratio item never wastes space and can be proven optimal via an exchange argument. In 0/1 Knapsack, items are indivisible; picking a high-ratio item may leave unusable capacity that prevents a better combination of heavier items from fitting.
- **Go Deeper:** Similarly, Activity Selection (maximizing non-overlapping intervals) is solved greedily by sorting by **earliest finish time**, because finishing earliest leaves maximum room for remaining intervals; sorting by start time or shortest duration fails counterexamples.
- **Likely Follow-Up:** What is the time complexity of 0/1 Knapsack DP? $O(n \cdot W)$—which is **pseudo-polynomial**, not truly polynomial in input bit-length $\log W$!
- **Common Trap:** Thinking 0/1 Knapsack DP is polynomial time; because $W$ can be exponentially large relative to $\log W$ bits, 0/1 Knapsack is NP-complete.
</details>

<details>
<summary>5. [Intermediate] How do you optimize 2D Dynamic Programming space down to 1D (e.g., in 0/1 Knapsack or LCS)?</summary>

- **Concise Answer (2–5 sentences):** When `dp[i][j]` only depends on the previous row `dp[i-1][...]`, you only need to keep one or two 1D rows in memory instead of all $n$ rows, reducing space from $O(n \cdot m)$ to $O(m)$. In 0/1 Knapsack, iterating capacity `w` **backward** (from $W$ down to $w_i$) lets you update a single 1D array in-place without overwriting `dp[w - w_i]` from the previous row.
- **Go Deeper:** Conversely, in **Unbounded Knapsack** (infinite supply of each item), iterating `w` **forward** (from $w_i$ up to $W$) intentionally reuses the current row's updated values to allow multiple copies of the same item!
- **Likely Follow-Up:** When can you *not* apply the 1D rolling-array optimization? When you need to **reconstruct the actual solution path** (e.g., which items were picked), unless you store parent pointers or use Hirschberg's divide-and-conquer algorithm.
- **Common Trap:** Iterating `w` forward in 0/1 Knapsack with a 1D array, which silently turns it into Unbounded Knapsack.
</details>

<details>
<summary>6. [Intermediate] What is the difference between Backtracking and Branch & Bound?</summary>

- **Concise Answer (2–5 sentences):** Both explore a state-space tree with pruning, but Backtracking is typically a DFS looking for *all* feasible solutions or *any* feasible solution, pruning only when constraints are violated. Branch & Bound targets *optimization* problems (min/max), computing an optimistic bound at each node and pruning any branch whose bound cannot beat the best solution found so far.
- **Go Deeper:** Branch & Bound often uses Best-First Search (a priority queue ordered by bound) rather than plain DFS, and is widely used in Integer Linear Programming and Traveling Salesperson (TSP) solvers.
- **Likely Follow-Up:** Does Branch & Bound change worst-case exponential complexity? No, in the worst case it can still explore the full tree, though it dramatically prunes average-case search.
- **Common Trap:** Treating Branch & Bound as a polynomial-time algorithm.
</details>

<details>
<summary>7. [Advanced] How do you design DP states for problems with constraints like "at most $K$ transactions" or "subset bitmasking"?</summary>

- **Concise Answer (2–5 sentences):** Any factor that affects future valid transitions must be part of the DP state. For Stock Buy/Sell with $K$ transactions, the state needs `(day, transactions_left, holding_stock)`. When $n \le 20$ and you must track which subset of items has been used (e.g., TSP), encode the visited set as an integer **bitmask** (`mask` from $0$ to $2^n - 1$), yielding $O(n^2 \cdot 2^n)$ DP instead of $O(n!)$.
- **Go Deeper:** Bitmask DP collapses $n!$ permutations into $2^n$ subsets because future transitions only depend on *which* nodes were visited, not the *order* they were visited before the current node.
- **Likely Follow-Up:** What is the practical limit of $n$ for Bitmask DP? Around $n \le 20$ ($2^{20} \approx 10^6$ states).
- **Common Trap:** Omitting a necessary constraint from the state (causing invalid transitions) or including redundant variables (blowing up time/space).
</details>

<details>
<summary>8. [Advanced] Explain Longest Increasing Subsequence (LIS) in $O(n^2)$ DP vs. $O(n \log n)$ Patience Sorting.</summary>

- **Concise Answer (2–5 sentences):** Standard DP defines `dp[i]` as the LIS ending at index `i`, checking all `j < i` with `a[j] < a[i]` in $O(n^2)$ time. The $O(n \log n)$ approach maintains an array `tails` where `tails[k]` is the smallest possible ending element of an increasing subsequence of length `k+1`; for each element, binary search finds the first `tails[k] >= x` and replaces it (or appends if `x` is largest).
- **Go Deeper:** Note that `tails` is always strictly increasing (allowing binary search), though `tails` itself does *not* necessarily hold a valid subsequence—its *length* equals the LIS length.
- **Likely Follow-Up:** How would you reconstruct the actual LIS in $O(n \log n)$? Store the element indices in `tails` and maintain a `parent[i]` array pointing to the previous index in the subsequence.
- **Common Trap:** Returning the `tails` array directly as the LIS sequence.
</details>

## 13. Practice Problems with Solutions
1. **Coin Change: Coins `{1, 3, 4}`, target `6`. Compare Greedy vs. DP.**
   - *Solution:* Greedy picks `4 + 1 + 1` ($3$ coins). DP computes `dp[6] = min(dp[5], dp[3], dp[2]) + 1 = 2` (`3 + 3`).
2. **Given $N = 10^5$, can you use Backtracking to generate all subsets?**
   - *Solution:* No—there are $2^{10^5}$ subsets, which is astronomically larger than the number of atoms in the universe. Backtracking only works for small $N$ (typically $N \le 20$–$25$) or heavily pruned constraint problems.
3. **Why is `dp[i][j]` in Edit Distance (Levenshtein) $O(m \cdot n)$ time and reducible to $O(\min(m, n))$ space?**
   - *Solution:* Each cell depends only on `(i-1, j)`, `(i, j-1)`, and `(i-1, j-1)`, so only one previous row (of length $\min(m, n)$) and one scalar diagonal variable are needed.

## 14. Further Reading
- [MIT 6.006: Dynamic Programming](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/)
- [CLRS — Ch. 14 (Dynamic Programming), Ch. 15 (Greedy Algorithms)](https://mitpress.mit.edu/9780262046305/introduction-to-algorithms/)
- [CP-Algorithms: Dynamic Programming](https://cp-algorithms.com/dynamic_programming/intro-to-dp.html)

---
**Navigation:** [Previous: Sorting & Searching](./05-sorting-and-searching.md) | [Module Index](./README.md) | Next: —
