# Data Access 02: Update Patterns

| # | Note | Focus |
| :---: | :--- | :--- |
| 00 | [Expression Updates Instead of Read-Modify-Write](./00-expression-updates-instead-of-read-modify-write.md) | Eliminating lost updates (`SET col = col + delta`) |
| 01 | [Conditional Update (Compare-and-Set)](./01-conditional-update-compare-and-set.md) | Atomic `WHERE expected_col = :val` |
| 02 | [State Transitions in One Statement](./02-state-transitions-in-one-statement.md) | `WHERE status = 'PENDING'` order/payment transitions |
| 03 | [Atomic Counters with Floor & Ceiling](./03-atomic-counters-with-floor-and-ceiling.md) | Stock, wallet & quota updates (`balance >= :amt`) |
| 04 | [Optimistic Locking with a Version Column](./04-optimistic-locking-with-a-version-column.md) | `version = version + 1 WHERE version = :v` (`409`/`412`) |
| 05 | [Last-Write-Wins vs Versioned Writes](./05-last-write-wins-vs-versioned-writes.md) | When LWW is acceptable vs dangerous |
| 06 | [Update and Return](./06-update-and-return.md) | `UPDATE ... RETURNING *` |
| 07 | [Partial Update & PATCH Semantics](./07-partial-update-and-patch-semantics.md) | `COALESCE` / explicit field presence vs `NULL` overwrite |

| Previous | Section Index | Next |
| :--- | :--- | :--- |
| [01 Create](../01-create/README.md) | [Data Access](../README.md) | [03 Consume & Claim](../03-consume-and-claim/README.md) |
