# End-to-End Flow 03: Email Verification

1. Signup inserts `email_verification_tokens(token_hash, user_id, expires_at)` and enqueues verification email.
2. User clicks link → browser loads confirmation page → user/app submits `POST /verify-email`.
3. In **1 transaction**: `DELETE FROM email_verification_tokens WHERE token_hash = :h AND expires_at > NOW() RETURNING user_id` → `UPDATE users SET email_verified_at = NOW() WHERE id = :uid AND email_verified_at IS NULL`.
