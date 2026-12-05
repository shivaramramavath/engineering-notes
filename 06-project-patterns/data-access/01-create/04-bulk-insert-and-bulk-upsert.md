# Bulk Insert and Bulk Upsert

> **Intent:** Insert or upsert 100–1,000 rows in **1 database round trip** instead of an `N`-query loop.

## Pattern
- Batch into chunks of **100–1,000 rows** (bound parameter counts—e.g., SQLite default parameter limit and Postgres 65,535 bind parameter limit).
- Use multi-row `INSERT INTO items (id, sku, qty) VALUES (...), (...), ... ON CONFLICT (sku) DO UPDATE SET qty = items.qty + EXCLUDED.qty RETURNING id, sku`.
- **Deadlock Prevention in Bulk Upserts:** Always **sort input rows deterministically by the conflict key (`sku`)** before executing bulk upserts so two concurrent batch jobs acquire row locks in the same order!
