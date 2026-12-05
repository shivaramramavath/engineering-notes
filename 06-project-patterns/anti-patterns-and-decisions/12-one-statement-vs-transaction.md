# Decision Guide: One Statement vs Explicit Transaction

- **Use 1 Statement (`ON CONFLICT`, `UPDATE ... WHERE ... RETURNING`, `DELETE ... RETURNING`):** Whenever touching a single table/row — zero round-trip lock hold, simpler code, safe under `READ COMMITTED`.
- **Use Explicit `BEGIN ... COMMIT` Transaction:** When atomically updating **2+ tables** together (e.g., `orders` + `inventory` + `outbox`, or `debit` + `credit` + `ledger`).
