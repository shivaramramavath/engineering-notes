# 04 — How to Practise and Track Progress

> A practical system for building durable DSA recall using spaced repetition, timed attempts, and a personal bug log.

| Attribute | Value |
| :--- | :--- |
| **Level** | Foundation |
| **Prerequisites** | [01 — Problem-Solving Framework](./01-problem-solving-framework.md) |
| **Estimated Time** | 15–20 min |
| **Java Version** | Java 17+ (verified on JDK 25.0.1 LTS) |
| **Status** | Complete |

## Table of Contents
1. [The Two Practice Traps](#1-the-two-practice-traps)
2. [The 25-Minute Rule](#2-the-25-minute-rule)
3. [Spaced Repetition Schedule](#3-spaced-repetition-schedule)
4. [Keep a 1-Line Bug & Insight Log](#4-keep-a-1-line-bug--insight-log)
5. [Weekly Drill Mix](#5-weekly-drill-mix)
6. [Quick Revise Card](#6-quick-revise-card)

---

## 1. The Two Practice Traps

1. **The Editorial Trap:** Reading solutions after 3 minutes of struggle creates *recognition* ("yeah, that makes sense"), not *recall* (being able to derive it under pressure).
2. **The Grinding Trap:** Solving 300 random problems without grouping by pattern or revisiting mistakes leaves you unable to spot why a solution works.

## 2. The 25-Minute Rule

Use a timer for every practice problem:

| Elapsed Time | Action |
| :--- | :--- |
| **0–10 min** | Restate, trace 2–3 examples, state brute force, identify pattern from $N$. |
| **10–25 min** | Design the optimal algorithm and code it cleanly. |
| **At 25 min (if stuck)** | Stop. Read **only a hint** (the pattern name or key invariant), then take 10 more minutes. |
| **After 35 min (still stuck)** | Read the solution, close it, **re-implement from scratch** without peeking, and schedule a retry in 3 days. |

## 3. Spaced Repetition Schedule

True mastery happens when you re-solve a problem you struggled with **cold**:

- **Day 0:** Solve (or learn) the problem; write a 1-line summary of the key insight.
- **Day 3:** Re-code the solution from scratch in <15 minutes without looking at notes.
- **Day 14:** Re-solve or verbally walk through the invariant and edge cases using the Quick Revise card.
- **Day 30+:** Mix into a timed 2-problem mock session (`22-mock-interviews-and-problem-sets/`).

## 4. Keep a 1-Line Bug & Insight Log

Whenever you fail a test case or need a hint, record **one line** in a personal notebook:

```text
[Date] [Topic] [Problem] | Why stuck / Bug | Key Invariant
2026-12-16 | Binary Search | Min Capacity | Used hi = mid - 1 when valid | Valid mid can still be answer -> hi = mid
2026-12-16 | Prefix Sum | Subarray Sum K | Used sliding window with negatives | Negatives break monotonicity -> map of prefix sums
```

Reviewing this 20-line log before interviews eliminates 80% of your repeat mistakes.

## 5. Weekly Drill Mix

A balanced weekly routine (6–8 hours/week):
- **3–4 sessions:** Learn 1 new topic note + implement its template + solve 3 graded problems (`Easy` $\rightarrow$ `Medium`).
- **1 session:** Timed 45-minute mock (1 `Easy` + 1 `Medium`, or 1 `Medium` + 1 `Hard`) with no IDE autocomplete.
- **1 session:** Spaced-repetition review of Day-3 / Day-14 problems and Quick Revise flashcards.

## 6. Quick Revise Card

- **25-Minute Rule:** 25 min solo $\rightarrow$ 10 min with pattern hint $\rightarrow$ read, close, re-implement from scratch.
- **Spaced Repetition:** Day 0 $\rightarrow$ Day 3 $\rightarrow$ Day 14 $\rightarrow$ Day 30.
- **Bug Log:** Track *why* you got stuck, not just the problem title.

---

**Navigation:** [<- Previous](./03-input-size-to-complexity-cheat.md) | [Module Index](./README.md) | [Next ->](./05-testing-your-own-solutions.md)
