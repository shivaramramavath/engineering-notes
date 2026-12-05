# `06-project-patterns/` — Blockers (`PP_BLOCKERS.md`)

| Blocker | Impact | Mitigation / Status |
| :--- | :--- | :--- |
| **PostgreSQL server not installed / Docker Desktop daemon not running** (`dockerDesktopLinuxEngine` pipe not found) | Cannot execute live two-connection PostgreSQL concurrency tests (`ON CONFLICT DO NOTHING RETURNING`, `SKIP LOCKED`) locally | All SQLite 3.50.4 equivalents (`ON CONFLICT`, `RETURNING`, two-connection race reproduction) are executed locally; PostgreSQL-specific syntax (`PG 19+ DO SELECT`, `SKIP LOCKED`) is verified against official PostgreSQL documentation and cited in `PP_FACTS.md`. |
| **Local Redis / MySQL / MongoDB / DynamoDB servers not installed** | Cannot execute live Redis Lua, MySQL `ROW_COUNT()`, or Mongo `E11000` commands locally | Commands and guarantees are verified against official documentation URLs in `PP_FACTS.md`. |
