# End-to-End Flow 17: Audit Trail and Activity Feed

- **Compliance Audit Trail (Urgent):** Inserted **inside the same ACID transaction** as the sensitive mutation (`audit_logs` append-only table; never dropped).
- **Social Activity Feed (Non-Urgent):** Buffered in Redis / Outbox queue and projected asynchronously to followers' feed timelines.
