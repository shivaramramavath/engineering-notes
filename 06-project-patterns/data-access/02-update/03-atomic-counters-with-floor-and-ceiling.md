# Atomic Counters with Floor and Ceiling (Stock, Wallet, Quota)

> **Intent:** Prevent overselling, negative wallet balances, and quota overruns in **1 database hit** using guarded expression updates + `CHECK` constraints.

## Pattern
```sql
-- Floor guard (wallet / inventory)
UPDATE wallets
SET balance = balance - :amount
WHERE id = :wallet_id AND balance >= :amount
RETURNING balance;

-- Ceiling guard (quota / seat capacity)
UPDATE events
SET seats_booked = seats_booked + :seats
WHERE id = :event_id AND seats_booked + :seats <= capacity
RETURNING seats_booked;
```

## Schema Safety Net
```sql
ALTER TABLE wallets ADD CONSTRAINT chk_balance_non_negative CHECK (balance >= 0);
```

## Observed SQLite 3.50.4 Verification
Starting with `balance = 100`, running `UPDATE wallets SET balance = balance - 60 WHERE id = 'w1' AND balance >= 60 RETURNING balance` twice returned `(40,)` on the first call and `None` (0 rows, rejected!) on the second call—**1 round trip**, zero overspend.

## Datastore Variants
| Datastore | Pattern |
| :--- | :--- |
| **SQL** | `UPDATE ... SET x = x - :amt WHERE id = :id AND x >= :amt RETURNING x` |
| **MongoDB** | `findOneAndUpdate({ _id: id, balance: { $gte: amt } }, { $inc: { balance: -amt } })` |
| **DynamoDB** | `UpdateItem` `SET balance = balance - :amt` + `ConditionExpression: balance >= :amt` |
| **Redis** | Lua / atomic script checking `tonumber(GET key) >= amt` before `DECRBY` |
