# 09 — Last-Day Revision Plan

> Hour-by-hour 24-hour triage before an interview or contest: lock in high-yield patterns, eliminate silly Java bugs, and protect sleep and mental clarity.

---

## 1. Core Principle for the Final 24 Hours

Do **not** try to learn brand-new hard algorithms (e.g., Heavy-Light Decomposition or Dinic's Max Flow) on the final day. Your goal is **zero unforced errors** and **instant pattern recall** on the 85% of problems built from core patterns.

---

## 2. Hour-by-Hour Triage Schedule

| Window | Duration | Focus & Concrete Actions | Reference |
| :--- | :---: | :--- | :--- |
| **T-24h to T-21h** | 3 h | **Pattern & Template Skim:** Read through all 15 compact templates and speak each invariant aloud. Write 5–6 core templates (Binary Search, Sliding Window, BFS, Dijkstra, DSU) from memory on blank paper/editor. | [07-templates](./07-templates-on-one-page-per-topic.md) |
| **T-21h to T-18h** | 3 h | **Anchor Problem Dry-Run:** Pick 4 medium anchor problems (1 Array/Window, 1 Tree/BST, 1 Graph/BFS-Topo, 1 1D/2D DP). Trace each by hand without an IDE, then verify edge cases. | [00-pattern-cards](./00-one-page-card-per-pattern.md) |
| **T-18h to T-16h** | 2 h | **Java Traps & Complexity Audit:** Review `HashMap`/`PriorityQueue`/`ArrayDeque` complexities, overflow traps, and comparator rules. Drill 20 random flashcards. | [05-mistakes](./05-common-mistakes-checklist.md) |
| **T-16h to T-14h** | 2 h | **Error-Log Review:** Re-read your own past mistakes from your spaced-repetition log so you do not repeat them tomorrow. | [11-spaced-rep](./11-spaced-repetition-schedule.md) |
| **T-14h to T-12h** | 2 h | **Wind Down:** Light dinner, pack/prepare desk, close all coding tabs. No screens or heavy problem-solving. | — |
| **T-12h to T-4h** | 8 h | **Sleep (Non-Negotiable):** 7–8 hours of sleep consolidates pattern recall far better than late-night cramming. | — |
| **T-4h to T-1.5h** | 2.5 h | **Gentle Warm-Up:** Solve 1 easy array/string problem and 1 easy tree traversal just to wake up typing fluency. Skim [04-pattern-chooser-flowchart.md](./04-pattern-chooser-flowchart.md). | [04-flowchart](./04-pattern-chooser-flowchart.md) |
| **T-1.5h to T-0h** | 1.5 h | **Logistics & Calm Reset:** Test mic/camera/IDE/whiteboard, hydrate, take a 10-minute walk, and review the 5-step execution protocol below. | — |

---

## 3. The 5-Step Interview Execution Protocol

1. **Clarify (2 min):** Restate the problem in your own words; ask about input size $n$, value ranges (negatives? `long` needed?), duplicates, and empty/null inputs.
2. **Propose Brute Force (2 min):** State the naive approach and its Big-O immediately to establish a correctness baseline.
3. **Optimize via Constraints (5 min):** Map $n$ to target complexity ($n \le 10^5 \implies O(n \log n)$ or $O(n)$) using [02-complexity-cheat-sheet.md](./02-complexity-cheat-sheet.md) and [04-pattern-chooser-flowchart.md](./04-pattern-chooser-flowchart.md).
4. **Code Cleanly (15–20 min):** Narrate invariants as you type; use `ArrayDeque`, `Integer.compare`, `lo + (hi - lo) / 2`, and `StringBuilder`.
5. **Dry-Run & Audit (5 min):** Trace a normal case + `n = 0`/`n = 1` + duplicates by hand using the 10-point checklist in [05-common-mistakes-checklist.md](./05-common-mistakes-checklist.md).

---

## 4. What NOT to Do in the Last 24 Hours

- **Do not** start a new 100-problem list or compare yourself to others.
- **Do not** pull an all-nighter — sleep deprivation causes off-by-one bugs and frozen recall.
- **Do not** switch programming languages or IDE keybindings right before the session.

---

**Navigation:** [<- Previous](./08-flashcards-by-topic.md) | [Module Index](./README.md) | [Next ->](./10-7-day-crash-plan.md)
