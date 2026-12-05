# Data Access 01: Create Patterns

| # | Note | Focus |
| :---: | :--- | :--- |
| 00 | [Create-If-Not-Exists in One Statement](./00-create-if-not-exists-in-one-statement.md) | Flagship `ON CONFLICT DO NOTHING RETURNING` |
| 01 | [Get-or-Create Returning the Row](./01-get-or-create-returning-the-row.md) | CTE / PG 19+ `DO SELECT RETURNING` |
| 02 | [Created vs Already-Existed Signal](./02-created-vs-already-existed-signal.md) | Telling `INSERT` apart from conflict (`201` vs `200`/`409`) |
| 03 | [Upsert and MERGE](./03-upsert-and-merge.md) | `ON CONFLICT DO UPDATE` & SQL `MERGE` |
| 04 | [Bulk Insert & Bulk Upsert](./04-bulk-insert-and-bulk-upsert.md) | Multi-row `VALUES` & batch atomicity |
| 05 | [Insert with Parent Existence Check](./05-insert-with-parent-existence-check.md) | `INSERT ... SELECT` / FK check in 1 hit |
| 06 | [Unique Slug & Code Generation](./06-unique-slug-and-code-generation.md) | Collision retry loop with unique index |
| 07 | [Insert and Return to Avoid SELECT-After-Insert](./07-insert-and-return-to-avoid-select-after-insert.md) | `RETURNING *` eliminates extra read |

| Previous | Section Index | Next |
| :--- | :--- | :--- |
| [00 Foundations](../00-foundations/README.md) | [Data Access](../README.md) | [02 Update](../02-update/README.md) |
