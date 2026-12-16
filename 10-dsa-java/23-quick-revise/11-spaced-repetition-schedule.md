# 11 — Spaced Repetition Schedule

> Prevent pattern decay with a structured 1-3-7-14-30 day review cadence, a concrete error log, and a 4-stage mastery rubric.

---

## 1. The 1-3-7-14-30 Review Cadence

Solving a problem once only puts it in short-term memory. Schedule **active cold re-solves** (no peeking at your old code) at expanding intervals:

| Stage | When | Target Time | Promotion Rule |
| :---: | :--- | :---: | :--- |
| **Day 0** | Initial solve | $\le 35$ min | Understand optimal time/space and code cleanly |
| **Day 1** | +1 day | $\le 20$ min | Re-implement from scratch; if stuck or buggy, **stay at Day 1** |
| **Day 3** | +3 days | $\le 15$ min | Recognize pattern in $< 2$ min and pass all edge cases |
| **Day 7** | +7 days | $\le 15$ min | Explain trade-offs and pitfalls aloud while coding |
| **Day 14** | +14 days | $\le 12$ min | Zero hints, zero off-by-one/overflow bugs |
| **Day 30** | +30 days | $\le 12$ min | **Graduated** — move to monthly random maintenance |

**Reset Rule:** Any time you need a hint, fail a hidden edge case on first run, or exceed the time cap, reset that problem's interval back to **Day 1**.

---

## 2. Mastery Rubric (4 Levels)

| Level | Label | Definition |
| :---: | :--- | :--- |
| **0** | **Unseen / Stuck** | Could not identify the pattern or finish within 40 minutes. |
| **1** | **Guided** | Solved after reading a pattern hint or checking one invariant. |
| **2** | **Independent** | Solved cold within 25 minutes with optimal complexity and clean Java. |
| **3** | **Teach-Back** | Solved cold in $\le 15$ minutes AND can explain *why* alternatives fail and state all edge cases. |

---

## 3. Problem & Error-Log Tracker Template

Copy this table into your personal study log and update it after every session:

| Problem | Pattern | Level (0–3) | Mistake / Root Cause | Next Review |
| :--- | :--- | :---: | :--- | :--- |
| *e.g., Subarray Sum Equals K* | Prefix Sum + `HashMap` | 2 | Forgot `map.put(0L, 1)` on first attempt | +7 days |
| *e.g., Koko Eating Bananas* | Binary Search on Answer | 3 | None (clean `lo + (hi - lo) / 2`) | +30 days |
| *e.g., Course Schedule II* | Kahn's Topological Sort | 1 | Missed cycle check `order.size() == n` | +1 day |

---

## 4. Weekly Maintenance Routine (Post-Sprint)

Once you complete your initial prep, spend **45 minutes twice a week** to prevent decay:
1. **10 min:** Drill 15 random flashcards from [08-flashcards-by-topic.md](./08-flashcards-by-topic.md).
2. **35 min:** Pick 2 due problems from your Day 7 / Day 14 / Day 30 queue and solve them cold under a timer.

---

**Navigation:** [<- Previous](./10-7-day-crash-plan.md) | [Module Index](./README.md) | [Next ->](../24-extras/README.md)
