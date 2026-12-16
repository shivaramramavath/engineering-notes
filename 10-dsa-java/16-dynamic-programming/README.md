# Module 16: Dynamic Programming

> Master Dynamic Programming in Java from first principles: the 5-step DP thinking framework, 1D linear recurrences, climbing & non-adjacent selection, 0/1 and unbounded knapsack, subset sum, string & alignment DP, LIS, grid & interval DP, palindromic DP, stock state machines, tree/bitmask/digit/probability DP, and space/time optimizations.

| Attribute | Value |
| :--- | :--- |
| **Module** | `16-dynamic-programming` |
| **Level** | Beginner to Advanced |
| **Prerequisites** | [Module 03: Complexity & Analysis](../03-complexity-and-analysis/README.md), [Module 15: Recursion & Backtracking](../15-recursion-and-backtracking/README.md) |
| **Notes** | 19 core notes (`00`–`18`) + 95 planned practice problems |
| **Java Version** | Java 17+ (verified on JDK 25.0.1 LTS) |
| **Status** | Part 1 (`00`–`04`) Complete; Part 2 (`05`–`18`) Indexed |

---

## Learning Path

| # | Note | Core Concepts | Practice Problems |
| :---: | :--- | :--- | :--- |
| `00` | [DP Thinking Framework](./00-dp-thinking-framework.md) | 5-step method (state, transition, base, order, space), DAG view, rolling variables | P1–P5 (Easy -> Hard) |
| `01` | [1D DP and Fibonacci-Style](./01-1d-dp-and-fibonacci-style.md) | Linear recurrences, modular arithmetic (`10^9+7`), decoding & tiling, multi-state `O(1)` space | P1–P5 (Easy -> Hard) |
| `02` | [Climbing and House Robber Style](./02-climbing-and-house-robber-style.md) | Step-cost DP, non-adjacent selection, circular split, value buckets, `k`-cooldown | P1–P5 (Easy -> Hard) |
| `03` | [0/1 Knapsack](./03-knapsack-0-1.md) | Take/skip recurrence, reverse `w` loop, exact-capacity `-INF`, 2D budgets, value-indexed DP | P1–P5 (Easy -> Hard) |
| `04` | [Unbounded Knapsack and Coin Change](./04-unbounded-knapsack-and-coin-change.md) | Unlimited supply, forward `w` loop, min-coins, combinations vs permutations, overshoot cap | P1–P5 (Easy -> Hard) |
| `05` | [Subset Sum and Partition](./05-subset-sum-and-partition.md) | Boolean reachability, equal-sum partition, target-sum sign flip, `BitSet` speedup | P1–P5 (Easy -> Hard) |
| `06` | [LCS and String DP](./06-lcs-and-string-dp.md) | Longest Common Subsequence, shortest common supersequence, distinct subsequences, interleaving | P1–P5 (Easy -> Hard) |
| `07` | [Edit Distance and Alignment](./07-edit-distance-and-alignment.md) | Levenshtein operations, wildcard & regex matching, delete-operation variants | P1–P5 (Easy -> Hard) |
| `08` | [LIS and Patience Sorting](./08-lis-and-patience-sorting.md) | $O(N^2)$ DP vs $O(N \log N)$ binary search tails, count of LIS, Russian doll envelopes | P1–P5 (Easy -> Hard) |
| `09` | [Grid and Path DP](./09-grid-and-path-dp.md) | Unique paths, obstacles, min/max path sums, multi-agent / cherry-pickup states | P1–P5 (Easy -> Hard) |
| `10` | [Matrix Chain and Interval DP](./10-matrix-chain-and-interval-dp.md) | Length-ordered `dp[l][r]`, split-point `k`, burst balloons, polygon triangulation | P1–P5 (Easy -> Hard) |
| `11` | [Palindromic DP](./11-palindromic-dp.md) | Longest palindromic substring/subsequence, palindrome partitioning cuts | P1–P5 (Easy -> Hard) |
| `12` | [Stock and State Machine DP](./12-stock-and-state-machine-dp.md) | `hold`/`cash` states, cooldown, transaction fees, at-most-$k$ trades | P1–P5 (Easy -> Hard) |
| `13` | [DP on Trees](./13-dp-on-trees.md) | Postorder subtree DP, tree diameter/independent set, rerooting technique | P1–P5 (Easy -> Hard) |
| `14` | [Bitmask DP](./14-bitmask-dp.md) | Subset-mask transitions, TSP, Hamiltonian paths, SOS DP intro | P1–P5 (Easy -> Hard) |
| `15` | [Digit DP](./15-digit-dp.md) | `pos`, `tight`, `leadingZero` states, counting numbers with digit constraints | P1–P5 (Easy -> Hard) |
| `16` | [Probability and Expected Value DP](./16-probability-and-expected-value-dp.md) | Linearity of expectation, backward probability states, absorbing Markov chains | P1–P5 (Easy -> Hard) |
| `17` | [DP Optimisation Overview](./17-dp-optimisation-overview.md) | Monotonic queue / deque DP, prefix-sum speedup, Divide & Conquer DP, Convex Hull Trick | P1–P5 (Easy -> Hard) |
| `18` | [Top-Down vs Bottom-Up and Memoisation in Java](./18-top-down-vs-bottom-up-and-memoisation-in-java.md) | Recursion depth limits, primitive `int[][]` vs `Map`, iterative conversion, debugging DP | P1–P5 (Easy -> Hard) |

---

## Pattern Selection Cheat Sheet

| Signal in Problem | Pattern | Note |
| :--- | :--- | :---: |
| Overlapping subproblems + optimal substructure | 5-Step DP Framework | [`00`](./00-dp-thinking-framework.md) |
| `dp[i]` depends on `dp[i-1], dp[i-2], ...`, count ways mod $10^9+7$ | 1D Linear Recurrence | [`01`](./01-1d-dp-and-fibonacci-style.md) |
| Pick non-adjacent elements, circular array, or `k`-cooldown | House Robber / Step DP | [`02`](./02-climbing-and-house-robber-style.md) |
| Choose items at most once under capacity/budget | 0/1 Knapsack (reverse `w`) | [`03`](./03-knapsack-0-1.md) |
| Unlimited item supply, min coins, combinations vs permutations | Unbounded Knapsack (forward `w`) | [`04`](./04-unbounded-knapsack-and-coin-change.md) |
| Can a subset sum to `target` or partition equally? | Subset Sum / Partition | [`05`](./05-subset-sum-and-partition.md) |
| Compare two strings/sequences (subsequences, matching) | 2D String DP (`dp[i][j]`) | [`06`](./06-lcs-and-string-dp.md) |
| Transform `s1` to `s2` via insert/delete/replace | Edit Distance DP | [`07`](./07-edit-distance-and-alignment.md) |
| Longest increasing subsequence / 2D box nesting | LIS / Patience Sorting | [`08`](./08-lis-and-patience-sorting.md) |
| Count or optimize paths on a 2D matrix | Grid DP | [`09`](./09-grid-and-path-dp.md) |
| Merge adjacent ranges, split `[l, r]` at `k` | Interval DP | [`10`](./10-matrix-chain-and-interval-dp.md) |
| Palindromic substrings, subsequences, or min cuts | Palindromic DP | [`11`](./11-palindromic-dp.md) |
| Buy/sell with cooldown, fee, or $k$-trade cap | State Machine DP | [`12`](./12-stock-and-state-machine-dp.md) |
| Optimal subtree selection or all-roots answers | Tree DP / Rerooting | [`13`](./13-dp-on-trees.md) |
| Small $N \le 20$, subset permutations or assignments | Bitmask DP | [`14`](./14-bitmask-dp.md) |
| Count integers in `[L, R]` with digit properties | Digit DP | [`15`](./15-digit-dp.md) |
| Expected steps, win probability under random transitions | Probability / EV DP | [`16`](./16-probability-and-expected-value-dp.md) |
| $O(N^2)$ DP too slow, sliding window or convex cost | Monotonic Queue / CHT / D&C | [`17`](./17-dp-optimisation-overview.md) |
| Sparse state space or stack overflow risk in Java | Memoisation vs Tabulation | [`18`](./18-top-down-vs-bottom-up-and-memoisation-in-java.md) |

---

## Practice Problems Index (Part 1: `00`–`04`)

| # | Problem | Difficulty | Pattern | Note |
| :---: | :--- | :---: | :--- | :--- |
| 00.1 | Maximum Alternating-Parity Subsequence Sum | `Easy` | 2-State Rolling DP | [`00`](./00-dp-thinking-framework.md#problem-1-maximum-alternating-parity-subsequence-sum-easy--pattern-2-state-rolling-dp) |
| 00.2 | Toll Booth Jump | `Easy` | Prefix-State 1D DP | [`00`](./00-dp-thinking-framework.md#problem-2-toll-booth-jump-easy--pattern-prefix-state-1d-dp) |
| 00.3 | Minimum Path Sum in a Triangular Grid | `Medium` | 2D-to-1D Rolling Array | [`00`](./00-dp-thinking-framework.md#problem-3-minimum-path-sum-in-a-triangular-grid-medium--pattern-2d-to-1d-rolling-array) |
| 00.4 | Minimum Cost to Reduce $N$ to $1$ | `Medium` | DAG-Ordered 1D DP | [`00`](./00-dp-thinking-framework.md#problem-4-minimum-cost-to-reduce-n-to-1-medium--pattern-dag-ordered-1d-dp) |
| 00.5 | Optimal Server Uptime Scheduling | `Hard` | Multi-State Rolling DP | [`00`](./00-dp-thinking-framework.md#problem-5-optimal-server-uptime-scheduling-hard--pattern-multi-state-rolling-dp) |
| 01.1 | Tribonacci Sequence Modulo $10^9 + 7$ | `Easy` | Fibonacci Recurrence | [`01`](./01-1d-dp-and-fibonacci-style.md#problem-1-tribonacci-sequence-modulo-109--7-easy--pattern-fibonacci-recurrence) |
| 01.2 | Binary Strings Without Consecutive Ones | `Easy` | Binary String Counting DP | [`01`](./01-1d-dp-and-fibonacci-style.md#problem-2-binary-strings-without-consecutive-ones-easy--pattern-binary-string-counting-dp) |
| 01.3 | Numeric Message Decodings | `Medium` | Digit Decoding DP | [`01`](./01-1d-dp-and-fibonacci-style.md#problem-3-numeric-message-decodings-medium--pattern-digit-decoding-dp) |
| 01.4 | $2 \times N$ Board Tiling with $1 \times 2$ and $2 \times 2$ Tiles | `Medium` | Tiling Recurrence DP | [`01`](./01-1d-dp-and-fibonacci-style.md#problem-4-2-x-n-board-tiling-with-1-x-2-and-2-x-2-tiles-medium--pattern-tiling-recurrence-dp) |
| 01.5 | Constrained Attendance Codes | `Hard` | Multi-State Linear Recurrence | [`01`](./01-1d-dp-and-fibonacci-style.md#problem-5-constrained-attendance-codes-hard--pattern-multi-state-linear-recurrence) |
| 02.1 | Min-Cost Staircase Ascent | `Easy` | Min-Cost Climbing DP | [`02`](./02-climbing-and-house-robber-style.md#problem-1-min-cost-staircase-ascent-easy--pattern-min-cost-climbing-dp) |
| 02.2 | Non-Adjacent Loot Collection | `Easy` | Linear Non-Adjacent Maximization | [`02`](./02-climbing-and-house-robber-style.md#problem-2-non-adjacent-loot-collection-easy--pattern-linear-non-adjacent-maximization) |
| 02.3 | Circular Ring Watchtower Selection | `Medium` | Circular Non-Adjacent DP | [`02`](./02-climbing-and-house-robber-style.md#problem-3-circular-ring-watchtower-selection-medium--pattern-circular-non-adjacent-dp) |
| 02.4 | Delete and Earn Points | `Medium` | Value-Bucketed House Robber | [`02`](./02-climbing-and-house-robber-style.md#problem-4-delete-and-earn-points-medium--pattern-value-bucketed-house-robber) |
| 02.5 | Weighted Task Selection with Cooldown $K$ | `Hard` | $K$-Skip Selection DP | [`02`](./02-climbing-and-house-robber-style.md#problem-5-weighted-task-selection-with-cooldown-k-hard--pattern-k-skip-selection-dp) |
| 03.1 | Cargo Hold Value Maximization | `Easy` | Classic 0/1 Knapsack | [`03`](./03-knapsack-0-1.md#problem-1-cargo-hold-value-maximization-easy--pattern-classic-01-knapsack) |
| 03.2 | Exact-Weight Treasure Chest | `Easy` | Exact-Capacity 0/1 Knapsack | [`03`](./03-knapsack-0-1.md#problem-2-exact-weight-treasure-chest-easy--pattern-exact-capacity-01-knapsack) |
| 03.3 | Dual-Budget Bitstring Selection | `Medium` | 2D Cost 0/1 Knapsack | [`03`](./03-knapsack-0-1.md#problem-3-dual-budget-bitstring-selection-medium--pattern-2d-cost-01-knapsack) |
| 03.4 | 0/1 Knapsack with Item Index Reconstruction | `Medium` | 0/1 Knapsack + Reconstruction | [`03`](./03-knapsack-0-1.md#problem-4-01-knapsack-with-item-index-reconstruction-medium--pattern-01-knapsack--reconstruction) |
| 03.5 | Large-Capacity, Small-Value Knapsack | `Hard` | Value-Indexed 0/1 Knapsack | [`03`](./03-knapsack-0-1.md#problem-5-large-capacity-small-value-knapsack-hard--pattern-value-indexed-01-knapsack) |
| 04.1 | Rod Cutting for Maximum Revenue | `Easy` | Unbounded Knapsack Maximization | [`04`](./04-unbounded-knapsack-and-coin-change.md#problem-1-rod-cutting-for-maximum-revenue-easy--pattern-unbounded-knapsack-maximization) |
| 04.2 | Minimum Coins to Make Amount | `Easy` | Min-Count Unbounded Knapsack | [`04`](./04-unbounded-knapsack-and-coin-change.md#problem-2-minimum-coins-to-make-amount-easy--pattern-min-count-unbounded-knapsack) |
| 04.3 | Coin Change Ways (Combinations) | `Medium` | Combination Count (Order-Independent) | [`04`](./04-unbounded-knapsack-and-coin-change.md#problem-3-coin-change-ways-combinations-medium--pattern-combination-count-order-independent) |
| 04.4 | Ordered Sum Formations (Permutations) | `Medium` | Permutation Count (Order-Dependent) | [`04`](./04-unbounded-knapsack-and-coin-change.md#problem-4-ordered-sum-formations-permutations-medium--pattern-permutation-count-order-dependent) |
| 04.5 | Minimum Cost for At-Least-$W$ Units | `Hard` | Overshoot-Capped Unbounded Knapsack | [`04`](./04-unbounded-knapsack-and-coin-change.md#problem-5-minimum-cost-for-at-least-w-units-hard--pattern-overshoot-capped-unbounded-knapsack) |

---

**Navigation:** [<- Previous Module](../15-recursion-and-backtracking/README.md) | [Course Index](../README.md) | [Start Note 00 ->](./00-dp-thinking-framework.md)
