# `src/infrastructure/email/` — Transactional Email Adapter

> Implements the outbound email delivery port (e.g., SES, Resend, Postmark, SMTP) behind a clean interface so domain/application modules never couple to a specific email vendor.

- Define `EmailSenderPort` in `shared/application/interfaces/` (or `notifications/application/interfaces/`).
- Implement vendor adapters and HTML/React-Email template rendering here.
- Trigger slow email sends asynchronously via `infrastructure/messaging/bullmq/` rather than blocking HTTP requests.

---

**Navigation:** [websocket/](../websocket/README.md) | [storage/](../storage/README.md)
