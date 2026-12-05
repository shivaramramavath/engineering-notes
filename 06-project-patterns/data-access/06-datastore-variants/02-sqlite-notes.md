# SQLite Notes (Verified on 3.50.4)

- **UPSERT (`ON CONFLICT`):** Supported since **3.24.0**.
- **`RETURNING` Clause:** Supported since **3.35.0** on `INSERT`, `UPDATE`, `DELETE`, and `UPSERT`.
- **Concurrency:** Single-writer lock (`WAL` mode allows concurrent readers with 1 writer; use `BEGIN IMMEDIATE` for multi-statement write transactions to avoid `SQLITE_BUSY` upgrades).
- **No `SKIP LOCKED`:** Use `UPDATE ... WHERE id = (SELECT id FROM jobs ... LIMIT 1) RETURNING *`.
