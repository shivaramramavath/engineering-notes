# MongoDB One-Hit Patterns

- **Atomic Update/Consume:** `findOneAndUpdate(filter, update, { returnDocument: 'after' })` is atomic on a **single document** (great for `balance >= amt` or `status: 'PENDING'` transitions).
- **Upsert Duplicate-Key Race (`E11000`):** Concurrent `findOneAndUpdate(..., { upsert: true })` when no doc exists can cause one caller to throw `E11000 duplicate key error` on the unique index. **Fix:** Always enforce a unique index and catch `E11000` in a bounded retry loop!
- **Multi-Document Transactions:** Supported on replica sets/sharded clusters, but prefer single-document atomicity where possible.
