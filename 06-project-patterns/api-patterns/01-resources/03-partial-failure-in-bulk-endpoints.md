# Partial Failure in Bulk Endpoints

- Cap batch size (e.g., max 100 items).
- Choose explicit semantics: **All-or-Nothing** (1 ACID TX, `400`/`422` on any bad item) OR **Best-Effort Itemized** (`207 Multi-Status` / `200` returning `{ results: [{ id, status: "ok" | "error", error }] }`).
