# Scheduled and Delayed Jobs

- Store `run_at TIMESTAMP` on the `jobs` table (`WHERE status = 'PENDING' AND run_at <= CURRENT_TIMESTAMP`) or use a Redis Sorted Set (`ZADD delayed <unix_ts> <job_id>` + `ZRANGEBYSCORE` atomic pop).
