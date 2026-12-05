# Patterns Fundamentals Q&A

<details><summary>1. Why do we prefer One-Database-Hit patterns over check-then-act?</summary>
Check-then-act (`SELECT` then `INSERT`/`UPDATE`) takes 2+ round trips and races under `READ COMMITTED`. Combining check + write in 1 statement (`ON CONFLICT DO NOTHING RETURNING`, guarded `UPDATE ... WHERE`) eliminates the race and halves latency.
</details>

<details><summary>2. Why should services depend only on Interfaces (Ports)?</summary>
Swapping PostgreSQL for SQLite, or Stripe for a test fake, requires zero changes to business logic.
</details>
