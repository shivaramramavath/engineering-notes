# Fencing Tokens

> **Intent:** Prevent stale distributed lock holders (waking up after a GC pause or network partition) from corrupting storage.

1. Lock service issues a **monotonically increasing `fencing_token`** (`33`, then `34`) on every acquisition.
2. Storage verifies `WHERE fencing_token < :incoming_token` (rejecting token `33` after `34` has written).
3. See [Leader Election by Conditional Write](../../data-access/03-consume-and-claim/05-leader-election-by-conditional-write.md).
