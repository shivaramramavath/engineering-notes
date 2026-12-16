# 07 — Interview Communication Tips

> How to turn a silent coding session into a structured engineering conversation that interviewers enjoy grading.

| Attribute | Value |
| :--- | :--- |
| **Level** | Foundation |
| **Prerequisites** | [01 — Problem-Solving Framework](./01-problem-solving-framework.md) |
| **Estimated Time** | 15–20 min |
| **Java Version** | Java 17+ (verified on JDK 25.0.1 LTS) |
| **Status** | Complete |

## Table of Contents
1. [What Interviewers Actually Evaluate](#1-what-interviewers-actually-evaluate)
2. [Phase-by-Phase Communication Script](#2-phase-by-phase-communication-script)
3. [Handling Hints & Bugs Gracefully](#3-handling-hints--bugs-gracefully)
4. [Common Communication Anti-Patterns](#4-common-communication-anti-patterns)
5. [Quick Revise Card](#5-quick-revise-card)

---

## 1. What Interviewers Actually Evaluate

An interview is **not** a silent online judge. Interviewers score four signals:
1. **Problem Comprehension:** Did you clarify ambiguity and edge cases before coding?
2. **Algorithmic Thinking:** Can you state a brute force, spot the bottleneck, and justify trade-offs?
3. **Code Quality:** Is your Java clean, modular, idiomatic, and free of common traps?
4. **Verification & Debugging:** Did you trace edge cases yourself and fix bugs calmly?

## 2. Phase-by-Phase Communication Script

| Phase | Target Time | What to Say Out Loud |
| :--- | :---: | :--- |
| **1. Clarify** | 2–3 min | *"Let me restate the problem to be sure... Can `nums` be empty or negative? Does the result fit in `int` or should I return `long`?"* |
| **2. Brute Force** | 1–2 min | *"A straightforward baseline is checking all pairs in $O(N^2)$ time and $O(1)$ space. Since $N$ can be $10^5$, let's aim for $O(N \log N)$ or $O(N)$."* |
| **3. Propose & Align** | 3–5 min | *"If we maintain a `HashMap` / sliding window, we can eliminate the inner scan and drop time to $O(N)$ at the cost of $O(N)$ space. Does that direction sound good before I code?"* |
| **4. Narrate Code** | 10–15 min | Explain *why* each block exists (*"First I guard the empty case... next I maintain the window invariant..."*), not character-by-character syntax. |
| **5. Dry-Run** | 3–5 min | *"Let me trace `[2, -1, 3]` line by line, and then check `[1]` and all-negative inputs."* |
| **6. Complexity** | 1 min | *"Time is $O(N)$ because each element enters and leaves the deque at most once; auxiliary space is $O(N)$."* |

## 3. Handling Hints & Bugs Gracefully

- **When given a hint:** Never ignore it or get defensive. Repeat it back and connect it: *"Good point — if the array is sorted, we don't need the `HashMap` at all; two pointers gives $O(1)$ space."*
- **When you hit a blank:** Think aloud instead of going silent for 2 minutes: *"I know I need fast range-minimum queries. A `PriorityQueue` gives $O(\log N)$ push/pop, though stale elements need lazy deletion — or a monotonic `ArrayDeque` gives $O(N)$ total."*
- **When you spot a bug during dry-run:** Frame it positively: *"Good catch — at `i = k`, I need to evict `nums[i - k]` after checking, not before. Let me update that condition."*

## 4. Common Communication Anti-Patterns

| Anti-Pattern | Why It Hurts | Better Alternative |
| :--- | :--- | :--- |
| Coding in silence for 10 minutes | Interviewer cannot help or follow your plan | Align on the approach in 2–3 sentences first |
| Saying *"it's $O(N)$"* without explaining why | Sounds guessed, especially with nested loops or recursion | State *why* (e.g., *"each index is pushed and popped once"*) |
| Writing `Stack`, `(l+r)/2`, or `a - b` comparators | Signals unfamiliarity with Java pitfalls | Use `ArrayDeque`, `l + (r - l) / 2`, `Integer.compare` |
| Saying *"looks good"* without tracing | Leaves off-by-one bugs for the interviewer to find | Always trace 1 normal + 1 boundary case aloud |

## 5. Quick Revise Card

- **Golden Rule:** Align on the algorithm *before* writing code.
- **4 Signals:** Comprehension, Algorithmic Trade-offs, Clean Java, Self-Verification.
- **60-Second Spoken Recap:** *"I start by clarifying constraints and stating the brute force, then align on the optimal pattern before coding. While coding I narrate invariants, and afterwards I dry-run a normal and edge case aloud before giving exact time and space complexity."*

---

**Navigation:** [<- Previous](./06-fast-io-and-contest-template-in-java.md) | [Module Index](./README.md) | [Next ->](../01-java-toolbox/README.md)
