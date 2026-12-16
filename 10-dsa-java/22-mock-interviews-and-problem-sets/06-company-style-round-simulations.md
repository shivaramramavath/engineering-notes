# Generic 45- and 60-Minute Round Simulations

> Four realistic, generic technical interview round simulations (Screening, Core Coding, Design & Implementation, and Bar-Raiser Stretch) with minute-by-minute pacing scripts, interviewer follow-up prompts, and self-evaluation scorecards.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate -> Advanced |
| **Prerequisites** | [Interview Communication Tips](../00-start-here/07-interview-communication-tips.md), [01-medium-core-set.md](./01-medium-core-set.md), [02-hard-set.md](./02-hard-set.md) |
| **Estimated Time** | 45–60 min per round |
| **Java Version** | Java 17+ (JDK 25.0.1 LTS) |
| **Status** | Complete |

---

## How to Run a Solo Mock Round

1. **Strict Timer:** Set an alarm for `45:00` or `60:00`. Leave 5 minutes at the end for Q&A or final review, just as in a real loop.
2. **Narrate Everything:** Before typing a single line of Java, state: (a) restated problem & constraints, (b) brute-force baseline, (c) optimal data structure & invariant, and (d) exact Time/Space complexity.
3. **No IDE Autocomplete:** Practice in a plain text editor or whiteboard-style buffer, then compile and test only *after* your manual dry run.

---

## Round 1: 45-Minute Phone / Video Screen Simulation
**Format:** 1 Easy Warmup (`15 min`) + 1 Core Medium (`25 min`) + Wrap-up (`5 min`).

### Pacing Script
- `00:00 – 03:00` Clarify Warmup constraints (empty input, negative numbers, ties).
- `03:00 – 15:00` Code & dry-run **Warmup:** [Pair Sum Within Budget](./00-easy-warmups.md#problem-1-pair-sum-within-budget-easy--pattern-hashing) ($O(n)$ `HashMap`).
- `15:00 – 20:00` Clarify Core Medium, propose $O(n^2)$ baseline, pivot to optimal.
- `20:00 – 38:00` Code & dry-run **Core:** [Longest Substring With At Most K Distinct Characters](./01-medium-core-set.md#problem-1-longest-substring-with-at-most-k-distinct-characters-medium--pattern-sliding-window--hashmap).
- `38:00 – 45:00` Answer follow-up prompt and verify edge cases.

<details>
<summary>Interviewer Follow-Up Prompts (Open at 38:00)</summary>

1. *Warmup Follow-Up:* "What if the input array is already sorted and memory is tight?" -> Switch to opposite-direction two pointers for $O(1)$ space.
2. *Core Follow-Up:* "What if the input is a **character stream** where you cannot index `s.charAt(left)` directly?" -> Store the last-seen index of each character in a `LinkedHashMap<Character, Integer>` (or `TreeMap<Integer, Character>`) so the oldest character's index can be evicted in $O(1)$ / $O(\log k)$ without keeping the full string in memory.

</details>

---

## Round 2: 60-Minute Core Coding Loop Simulation
**Format:** 1 Medium (`25 min`) + 1 Medium-Hard (`30 min`) + Wrap-up (`5 min`).

### Pacing Script
- `00:00 – 25:00` **Problem A:** [Next Warmer Day Wait](./01-medium-core-set.md#problem-2-next-warmer-day-wait-medium--pattern-monotonic-stack) (Monotonic Stack).
- `25:00 – 55:00` **Problem B:** [Minimum Shipping Capacity Within D Days](./01-medium-core-set.md#problem-3-minimum-shipping-capacity-within-d-days-medium--pattern-binary-search-on-answer) (Binary Search on Answer).
- `55:00 – 60:00` Edge-case audit (`long` overflow, `Integer.compare`, `ArrayDeque`).

<details>
<summary>Interviewer Follow-Up Prompts (Open at 50:00)</summary>

1. *Problem A Follow-Up:* "Why is the amortized time $O(n)$ despite the nested `while` loop?" -> Each index is pushed onto `ArrayDeque` once and popped at most once, so the `while` body executes at most $n$ times across the entire run.
2. *Problem B Follow-Up:* "What if weights can be up to $10^9$ and `n = 10^5`?" -> `right = sum(weights)` reaches $10^{14}$, which overflows `int`. Using `long` for `left`, `right`, `mid`, and `curLoad` keeps the binary search exact in ~47 iterations.

</details>

---

## Round 3: 60-Minute Data Structure Design & Extension Simulation
**Format:** 1 Core Design Problem (`35 min`) + 1 Algorithmic Extension (`20 min`) + Wrap-up (`5 min`).

### Prompt
1. **Part 1 (`35 min`):** Design and implement an **LRU Cache** supporting `get(key)` and `put(key, value)` in $O(1)$ average time. Reference: [00-lru-cache.md](../20-design-problems/00-lru-cache.md).
2. **Part 2 (`20 min`):** Design a **Hit Counter / Sliding-Window Rate Limiter** that records timestamps and returns hits in the last `300` seconds. Reference: [06-hit-counter-and-rate-limiter-design.md](../20-design-problems/06-hit-counter-and-rate-limiter-design.md).

<details>
<summary>Interviewer Follow-Up Prompts (Open at 45:00)</summary>

1. *LRU Concurrency:* "How would you make `LRUCache` thread-safe?" -> Explain coarse-grained `ReentrantReadWriteLock` vs `ConcurrentHashMap` + segmented locks (note: even `get()` mutates node order in LRU, so a plain read lock is insufficient).
2. *Rate Limiter Scale:* "What if `100,000` hits arrive in the same second?" -> Replace the per-event `ArrayDeque` with a fixed-size circular buffer of `300` buckets (`int[300] times`, `int[300] counts`), giving $O(1)$ space and $O(300) = O(1)$ `getHits()`.

</details>

---

## Round 4: 60-Minute Graph / DP Bar-Raiser Simulation
**Format:** 1 Graph Problem (`30 min`) + 1 Hard Optimization (`25 min`) + Wrap-up (`5 min`).

### Pacing Script
- `00:00 – 30:00` **Problem A:** [Minimum Effort Grid Crossing](./02-hard-set.md#problem-2-minimum-effort-grid-crossing-hard--pattern-dijkstra-on-grid) (Dijkstra on Grid).
- `30:00 – 55:00` **Problem B:** [Sliding Window Maximum](./02-hard-set.md#problem-1-sliding-window-maximum-hard--pattern-monotonic-deque) (Monotonic Deque).
- `55:00 – 60:00` Complexity comparison & Java performance notes.

<details>
<summary>Interviewer Follow-Up Prompts (Open at 50:00)</summary>

1. *Problem A Follow-Up:* "Compare Dijkstra $O(mn \log(mn))$ vs Binary Search + BFS $O(mn \log H)$." -> When height range $H$ is small (e.g., $10^3$), Binary Search + BFS avoids `PriorityQueue` boxing overhead (`int[]` allocations). When $H$ is huge ($10^9$) or continuous, Dijkstra is independent of $H$.
2. *Problem B Follow-Up:* "Why not use a `TreeMap`?" -> `TreeMap` takes $O(n \log k)$ time and allocates `Integer` wrapper nodes; `ArrayDeque<Integer>` achieves $O(n)$ time with $O(k)$ contiguous array backing.

</details>

---

## Post-Round Self-Evaluation Scorecard

| Signal | Rating (`1–4`) | What to Check |
| :--- | :---: | :--- |
| **Clarification & Constraints** | `___ / 4` | Asked about empty inputs, duplicates, negative values, and `long` bounds before coding. |
| **Problem Solving & Optimal Complexity** | `___ / 4` | Reached optimal time/space without needing more than 1 small hint. |
| **Java Implementation Hygiene** | `___ / 4` | Zero `Stack`/`Vector`, overflow-safe `mid`, `Integer.compare`, clean helper extraction. |
| **Testing & Debugging** | `___ / 4` | Caught at least one bug or edge case during manual dry run before declaring done. |

- **13–16:** Strong Hire / Ready for live loops.
- **9–12:** Lean Hire / Polish pacing or edge-case discipline.
- **< 9:** Review [Module 23: Quick Revise](../23-quick-revise/README.md) and re-run the round in 5 days.

---

**Navigation:** [<- Previous](./05-weekly-revision-sets.md) | [Module Index](./README.md) | [Next ->](../23-quick-revise/README.md)
