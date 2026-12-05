# DynamoDB Conditional Writes

- **Create-If-Not-Exists:** `PutItem` with `ConditionExpression: attribute_not_exists(PK)`.
- **Optimistic Locking / Floor Guard:** `UpdateItem` with `ConditionExpression: #ver = :expected` or `balance >= :amt` (`ConditionalCheckFailedException` on mismatch).
- **Multi-Item Atomicity:** `TransactWriteItems` (ACID across up to 100 items/tables — e.g., primary user item + unique email sentinel item `EMAIL#<norm>`).
