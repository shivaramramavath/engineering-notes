# End-to-End Flow 10: Chat Message Send

1. Client generates `clientMessageId` (UUID), renders message optimistically as `"SENDING"`, and calls `POST /channels/:id/messages`.
2. API checks membership + inserts in **1 statement**: `INSERT INTO messages (id, channel_id, client_message_id, body) ... ON CONFLICT (channel_id, client_message_id) DO NOTHING RETURNING *` (or CTE returning existing row on retry).
3. API publishes to Redis Pub/Sub / Outbox → WebSocket gateway fans out to online channel members.
