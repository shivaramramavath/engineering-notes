# Double-Spend Prevention for Wallets

- Combine **3 layers** so concurrent withdrawals can never spend money twice:
  1. **`Idempotency-Key`** (`UNIQUE` constraint) to deduplicate client/webhook retries.
  2. **Guarded Expression Update** (`UPDATE wallets SET balance = balance - :amt WHERE id = :wid AND balance >= :amt RETURNING balance`) + `CHECK (balance >= 0)`.
  3. **Append-Only Ledger Entry** (`ledger_entries(id, wallet_id, delta, idempotency_key UNIQUE)`) inside the same ACID transaction.
- **Observed SQLite 3.50.4:** Two 60-unit withdrawals from a 100-unit wallet returned `(40,)` then `None` (rejected cleanly).
