# Job Idempotency

- Every job carries a deterministic `jobId` / `messageId`.
- Wrap side effects in `inbox_messages` or conditional `UPDATE`s so a visibility-timeout retry never sends duplicate emails or double-bills.
