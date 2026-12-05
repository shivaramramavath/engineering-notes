# Enqueue via Outbox

- Insert the job/event into `outbox` inside the same ACID DB transaction as the business mutation; never call Redis/SQS before `COMMIT` (ghost jobs) or after `COMMIT` without Outbox (lost jobs).
