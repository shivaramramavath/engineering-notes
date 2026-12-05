# Race-Condition Checklist

- [ ] Zero `SELECT` → `INSERT` patterns (use `UNIQUE` + `ON CONFLICT`).
- [ ] Zero `SELECT` → `UPDATE` patterns (use expression updates `SET x = x + d WHERE ...` or `version`).
- [ ] Zero `SELECT` → `DELETE` on one-time tokens (use `DELETE ... RETURNING`).
- [ ] Multi-row locks acquired in **sorted ID order** to prevent deadlocks.
- [ ] No external HTTP calls inside open SQL transactions.
