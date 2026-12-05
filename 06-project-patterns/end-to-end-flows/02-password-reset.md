# End-to-End Flow 02: Password Reset

1. `POST /password-reset/request`: Always returns `202 Accepted` immediately; if email exists, inserts `SHA-256(token)` + enqueues email via Outbox/Queue.
2. `GET /password-reset/confirm`: Renders form (prevents email scanner pre-consumption).
3. `POST /password-reset/confirm`: In **1 ACID transaction**, `DELETE FROM reset_tokens WHERE token_hash = :h AND expires_at > NOW() RETURNING user_id` → `UPDATE users SET password_hash = :new` → `UPDATE sessions SET status = 'revoked' WHERE user_id = :uid` (+ Redis session purge).
