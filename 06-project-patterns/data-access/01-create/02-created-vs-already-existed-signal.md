# Created vs Already-Existed Signal

> **Intent:** Know whether a one-hit upsert/get-or-create **inserted a new row** (`201 Created`) or **matched an existing row** (`200 OK` / `409 Conflict`) without extra queries.

## Techniques
| Dialect | How to Detect `created` vs `existed` |
| :--- | :--- |
| **PostgreSQL (`ON CONFLICT DO UPDATE`)** | `RETURNING id, (xmax = 0) AS created` (`xmax = 0` means freshly inserted in this TX!) |
| **PostgreSQL / SQLite (`DO NOTHING` CTE)** | Tag the `ins` branch with `TRUE AS created` and fallback `SELECT` with `FALSE AS created` |
| **MySQL (`ON DUPLICATE KEY UPDATE`)** | `ROW_COUNT() == 1` (inserted), `2` (updated), `0` (unchanged existing) |
| **DynamoDB (`PutItem` / `UpdateItem`)** | `ConditionalCheckFailedException` or `ReturnValues: ALL_OLD` (`Attributes == null` → created) |
