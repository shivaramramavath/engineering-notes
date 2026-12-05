# Race Condition Catalogue

| Race | Mechanism | Classic Victim | One-Hit Fix |
| :--- | :--- | :--- | :--- |
| **Check-Then-Insert** | `SELECT` → `INSERT` | Duplicate signup | `INSERT ... ON CONFLICT DO NOTHING RETURNING` |
| **Read-Modify-Write** | `SELECT` → compute → `UPDATE` | Lost counter / wallet balance | `UPDATE ... SET x = x + d WHERE ...` |
| **TOCTOU (Time-of-Check to Time-of-Use)** | Check permission/token → act later | Double-redeemed reset token | `DELETE ... RETURNING` / `UPDATE ... WHERE used_at IS NULL` |
| **Double-Submit / Retry Race** | Network retry creates 2 orders | Duplicate payment | `Idempotency-Key` + `UNIQUE` constraint |
| **Write Skew** | Two TXs read disjoint rows, write overlapping invariant | Last two on-call doctors both sign off | `SERIALIZABLE` or lock shared parent row (`FOR UPDATE`) |
