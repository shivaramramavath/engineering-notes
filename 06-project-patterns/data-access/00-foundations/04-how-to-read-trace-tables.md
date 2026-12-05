# How to Read Trace Tables

> **Intent:** Use step-by-step interleaved trace tables to prove whether a concurrent algorithm is race-free or broken.

Every concurrency note in `06-project-patterns/` pairs **Naive** vs **Fixed** trace tables:
- **Rows** = chronological steps (`t1`, `t2`, `t3`...).
- **Columns** = `Request A`, `Request B`, `Store State`, `Outcome`.
- If two requests both observe the same pre-condition before either writes, the design has a **Check-Then-Act race**.
- If the second request waits on a row/index lock and sees the **post-commit** state (or receives `0 rows` from CAS/conflict), the design is **linearizable/safe**.
