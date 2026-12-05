# End-to-End Flows (`end-to-end-flows/`)

> Full-stack walkthroughs spanning **Browser → API → Primary DB → Redis → Queue/Worker** — showing where one-database-hit atomicity, idempotency keys, and async Redis/queue write-behind fit together.

| # | Flow | Key Mechanics |
| :---: | :--- | :--- |
| 00 | [Signup & Login](./00-signup-and-login.md) | One-hit signup `ON CONFLICT`, Argon2id outside TX, Redis `last_seen` |
| 01 | [Logout & Refresh Rotation](./01-logout-and-refresh-rotation.md) | Single-flight client refresh + server CAS rotation + revocation |
| 02 | [Password Reset](./02-password-reset.md) | Uniform `202` + Outbox email + `DELETE ... RETURNING` + revoke sessions |
| 03 | [Email Verification](./03-email-verification.md) | `POST` consume against email scanners + atomic user update |
| 04 | [OAuth Social Login (Get-or-Create)](./04-oauth-social-login-get-or-create.md) | PKCE + `state` + 1-hit `(provider, sub)` CTE + linking defence |
| 05 | [Invite & Onboard Team Member](./05-invite-and-onboard-team-member.md) | Hashed invite token + email match + upsert membership |
| 06 | [Create Order with Idempotency](./06-create-order-with-idempotency.md) | `Idempotency-Key` + inventory floor guard + Outbox |
| 07 | [Checkout & Payment Webhook](./07-checkout-and-payment-webhook.md) | Payment gateway ACL + HMAC webhook + Inbox table + reconciliation |
| 08 | [Seat or Slot Booking](./08-seat-or-slot-booking.md) | 1-hit seat hold with expiry + confirm transition |
| 09 | [File Upload & Processing](./09-file-upload-and-processing.md) | Presigned upload + complete callback + Outbox media worker |
| 10 | [Chat Message Send](./10-chat-message-send.md) | Optimistic UI + `UNIQUE (channel_id, client_message_id)` + fan-out |
| 11 | [Notifications Fan-Out](./11-notifications-fan-out.md) | Outbox → Queue → batched preferences + WS/SSE push |
| 12 | [Likes & Counters](./12-likes-and-counters.md) | Unique like toggle + Redis write-behind counter batching |
| 13 | [Comments & Threads](./13-comments-and-threads.md) | Parent-check `INSERT ... SELECT` + keyset pagination |
| 14 | [Search & Autocomplete](./14-search-and-autocomplete.md) | Debounce + cancel + async search index sync via Outbox |
| 15 | [Admin Approval Workflow](./15-admin-approval-workflow.md) | Guarded state transition + optimistic `version` + audit log |
| 16 | [Subscription Billing & Entitlements](./16-subscription-billing-and-entitlements.md) | Webhook inbox + monotonic event sequence + Redis entitlement cache |
| 17 | [Audit Trail & Activity Feed](./17-audit-trail-and-activity-feed.md) | Append-only audit log in TX + async feed projection |
| 18 | [Account Deletion & Data Export](./18-account-deletion-and-data-export.md) | Step-up auth + immediate session revocation + `202` async export/purge |
