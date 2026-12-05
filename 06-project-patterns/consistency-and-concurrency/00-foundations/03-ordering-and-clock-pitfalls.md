# Ordering and Clock Pitfalls

> **Intent:** Never rely on client timestamps or wall-clock `now()` across distributed nodes for ordering or lock correctness.

1. **Wall-Clock Skew & NTP Jumps:** `SystemClock` can jump backward! Use **monotonic clocks** for durations/TTLs, and **monotonic sequence numbers / `version` / fencing tokens** for ordering.
2. **Out-of-Order Events:** Reject stale updates using `WHERE event_seq > last_applied_seq`.
