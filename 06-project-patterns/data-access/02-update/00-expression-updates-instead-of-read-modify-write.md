# Expression Updates Instead of Read-Modify-Write

> **Intent:** Eliminate lost updates by computing new column values inside the database's `UPDATE` expression (`SET balance = balance - :amt`) in **1 round trip**.

## Naive vs Fixed
```pseudo
// ❌ NAIVE (2 round trips, loses concurrent updates!)
bal = CALL repo.getBalance(id)
CALL repo.setBalance(id, bal - 30)

// ✅ FIXED (1 round trip, row-locked by DB engine)
newBal = CALL repo.adjustBalance(id, -30)
```
```sql
UPDATE wallets SET balance = balance - 30 WHERE id = :id RETURNING balance;
```
**Observed SQLite 3.50.4:** Two concurrent connections running the naive `SELECT` → `UPDATE` (`-30` and `-40` from `100`) produced `60` instead of `30`. Expression updates serialize cleanly on the row lock.
