# End-to-End Flow 16: Subscription Billing and Entitlements

1. Billing webhook arrives (`invoice.paid` or `subscription.updated` with `event_seq`).
2. In **1 transaction**: `INSERT INTO inbox_messages (event_id) ON CONFLICT DO NOTHING` → `UPDATE subscriptions SET plan = :plan, status = :status, last_event_seq = :seq WHERE org_id = :org AND last_event_seq < :seq RETURNING *`.
3. Invalidate Redis entitlement cache (`DEL entitlements:<org>`) after commit so feature gates reflect the new plan immediately.
