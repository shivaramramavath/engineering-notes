# Optimistic Chat Send with Ack

1. Client generates `clientMessageId` (UUID), appends message immediately with `status = "SENDING"`.
2. Server persists message with `UNIQUE (channel_id, client_message_id)` (`ON CONFLICT DO NOTHING`) and returns `{ serverId, seq }`.
3. Client reconciles `"SENDING" -> "SENT"` (or shows `"Failed — Retry"` using the same `clientMessageId` so retries never duplicate!).
