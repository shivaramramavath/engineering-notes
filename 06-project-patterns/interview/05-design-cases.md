# System & Low-Level Design Cases (With Solutions)

1. **Signup at Scale:** Normalize email → Argon2id outside TX → `INSERT ... ON CONFLICT (LOWER(email)) DO NOTHING RETURNING` (1 DB hit) → uniform `202` + Outbox email.
2. **Flash-Sale Seat/Ticket Booking:** 1-hit `UPDATE seats SET status='HELD', held_by=:u, hold_expires_at=:exp WHERE ... AND (status='AVAILABLE' OR hold_expires_at < NOW()) RETURNING *` + reaper job.
3. **Wallet Double-Spend:** `Idempotency-Key` + `UPDATE wallets SET balance = balance - :amt WHERE id = :id AND balance >= :amt RETURNING balance` + `CHECK (balance >= 0)` + append-only `ledger_entries`.
4. **High-Traffic Likes/Views Feed:** Unique `(post_id, user_id)` for likes + Redis `HINCRBY` write-behind buffer flushed to SQL every 10s + keyset pagination on reads.
5. **500 MB File Upload:** Presigned direct-to-object-storage URL + `POST /uploads/:id/complete` → `202 Accepted` + Outbox media-processing worker.
6. **Reliable Notifications:** Commit domain state + `outbox` in 1 TX → worker batches follower queries, writes `notifications`, increments Redis badge `HINCRBY`, pushes via WS/SSE.
