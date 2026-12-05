# Timeouts and Reconciliation Jobs

- **Why:** Webhooks get dropped, payment callbacks time out, and users close tabs mid-checkout—leaving orders stuck in `PENDING` or `AUTHORIZED`.
- **Pattern:** Schedule a periodic **reconciliation sweep** (`WHERE status = 'PENDING' AND updated_at < NOW() - 10 MINUTES`) that queries the payment provider's status API (by `idempotency_key`) and either completes or cancels/releases holds.
