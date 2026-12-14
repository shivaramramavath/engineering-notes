# Scenario & Troubleshooting Questions

> **Summary:** 26 graded cross-layer production debugging and incident-response scenarios covering databases, OS/Linux, networking, caching, security, and distributed systems.

## Table of Contents
- [1. Troubleshooting Playbook](#1-troubleshooting-playbook)
- [2. Database & Storage Scenarios (1–6)](#2-database--storage-scenarios-16)
- [3. Operating System & Runtime Scenarios (7–12)](#3-operating-system--runtime-scenarios-712)
- [4. Networking & TLS Scenarios (13–18)](#4-networking--tls-scenarios-1318)
- [5. Caching, Queues & Distributed Systems Scenarios (19–23)](#5-caching-queues--distributed-systems-scenarios-1923)
- [6. Security & ML Production Scenarios (24–26)](#6-security--ml-production-scenarios-2426)

---

## 1. Troubleshooting Playbook

Use this 5-step cadence for every scenario below:
1. **Scope:** Is it one host, one AZ, one endpoint, or global? Did a deploy or traffic spike precede it?
2. **Measure:** Name the exact telemetry or command (`EXPLAIN ANALYZE`, `ss`, `top`/`htop`, `vmstat`, `iostat`, `dmesg`).
3. **Hypothesize:** Rank 2–3 plausible root causes.
4. **Mitigate:** Restore service safely (rollback, shed load, kill runaway query, increase pool/limits).
5. **Prevent:** Add guardrails (timeouts, indexes, alerts, regression tests).

---

## 2. Database & Storage Scenarios (1–6)

<details>
<summary>1. [Intermediate] A previously fast API endpoint suddenly becomes 20x slower right after a routine deployment, though database CPU is only at 35%.</summary>

- **Concise Answer:** Check the query plan and lock waits first—a new query pattern, missing index, implicit type cast, or an ORM N+1 loop often causes latency spikes without saturating CPU.
- **Go Deeper:**
  1. Compare `p95` DB query time vs app time to separate N+1 round-trips from a single slow query.
  2. Run `EXPLAIN ANALYZE` on the affected SQL to check for sequential scans replacing index scans (e.g., parameter type mismatch preventing index use, or stale table statistics).
  3. Check lock wait views (`pg_stat_activity` / `SHOW PROCESSLIST`)—a waiting query burns almost zero CPU while blocking for seconds.
- **Likely Follow-Up:** *Why would an ORM deploy cause high latency even if each individual SQL query is under 2 ms?* -> N+1 queries (e.g., 200 sequential `SELECT`s per request) add 200 network round-trips.
- **Common Trap:** Immediately scaling up the database CPU when the bottleneck is lock contention or N+1 round-trips.
</details>

<details>
<summary>2. [Intermediate] Database connections are exhausted (`too many connections`) during a moderate traffic bump.</summary>

- **Concise Answer:** Application instances are opening too many direct connections or leaking/holding connections open across slow external calls; introduce connection pooling (e.g., PgBouncer) and bound pool sizes and timeouts.
- **Go Deeper:**
  - Check connection states (`active`, `idle`, `idle in transaction`). `idle in transaction` indicates app code opened a transaction and then called a slow HTTP API or forgot to commit/rollback.
  - Calculate total max connections: `app_instances × pool_max`. Auto-scaling app pods from 10 to 50 with a pool of 20 each demands 1,000 DB connections.
  - Set `statement_timeout`, `idle_in_transaction_session_timeout`, and bounded client pool limits.
- **Likely Follow-Up:** *Does raising `max_connections` to 5,000 solve it?* -> No; excessive active backends cause context-switching and lock contention, degrading throughput.
- **Common Trap:** Raising `max_connections` blindly without fixing `idle in transaction` leaks or adding a pooler.
</details>

<details>
<summary>3. [Advanced] Adding a `NOT NULL` column with a default or creating a standard index on a 500M-row table causes an outage.</summary>

- **Concise Answer:** Standard `CREATE INDEX` or table-rewriting `ALTER TABLE` acquires a strong lock (`SHARE` or `ACCESS EXCLUSIVE`) that blocks concurrent reads/writes for minutes or hours.
- **Go Deeper:**
  - Use online/non-blocking DDL: `CREATE INDEX CONCURRENTLY` (PostgreSQL) or online DDL (`ALGORITHM=INPLACE, LOCK=NONE` in MySQL).
  - For schema changes, use expand-and-contract: add nullable column -> backfill in small throttled batches -> add `NOT VALID` constraint -> `VALIDATE CONSTRAINT`.
  - Set `lock_timeout` on migrations so a queued DDL statement fails fast instead of piling up all subsequent `SELECT`s behind it.
- **Likely Follow-Up:** *Why does a queued `ACCESS EXCLUSIVE` lock block even `SELECT` queries that arrived after it?* -> Lock queues preserve fairness (FIFO) to prevent writer starvation.
- **Common Trap:** Testing migrations only on a 1,000-row staging DB where locks last 5 ms instead of 20 minutes.
</details>

<details>
<summary>4. [Intermediate] Read replicas are returning stale data, causing users to not see items they just created.</summary>

- **Concise Answer:** Asynchronous replication lag means the newly written row has not yet replayed on the replica; enforce read-your-own-writes routing for recent writers.
- **Go Deeper:**
  - Measure replica lag (WAL/binlog replay delay in ms or bytes).
  - Mitigate by: (a) pinning the user's reads to the primary for a short window (e.g., 5–10 s after a write), (b) returning the created object directly in the write response, or (c) passing an LSN/GTID watermark so the replica waits until it catches up.
- **Likely Follow-Up:** *Why not just switch to synchronous replication across all replicas?* -> It adds cross-AZ/region write latency and reduces availability if a replica stalls.
- **Common Trap:** Assuming replication lag is always <10 ms; heavy batch writes or vacuum/checkpoint spikes can push lag to seconds.
</details>

<details>
<summary>5. [Intermediate] A batch job deleting 10 million old rows causes primary DB latency to spike and disk I/O to saturate.</summary>

- **Concise Answer:** A single huge `DELETE` generates massive undo/WAL logs, holds locks, and creates dead tuples/page fragmentation; delete in small, throttled batches or drop partitions instead.
- **Go Deeper:**
  - Break into chunks of 1,000–5,000 rows by primary key with a brief sleep between batches to let replication and I/O breathe.
  - Long-term: use time-based table partitioning (`DROP TABLE` / `DETACH PARTITION` is O(1) metadata vs scanning and logging millions of rows).
- **Likely Follow-Up:** *Why does disk space not shrink immediately after `DELETE`?* -> MVCC marks rows dead without returning pages to the OS until `VACUUM` / compaction runs.
- **Common Trap:** Running `VACUUM FULL` during peak traffic, which takes an exclusive table lock.
</details>

<details>
<summary>6. [Basic] Two concurrent transactions updating the same two rows in opposite orders fail with deadlock errors.</summary>

- **Concise Answer:** Transaction A locks Row 1 then waits for Row 2 while Transaction B locks Row 2 then waits for Row 1; enforce a consistent global lock acquisition order (e.g., sort IDs ascending) and retry deadlocked transactions.
- **Go Deeper:**
  - Most RDBMS engines detect the wait-for cycle automatically and abort the cheaper victim transaction.
  - Keep transactions short, acquire row locks in deterministic ID order, and wrap idempotent DB operations in bounded retry-with-backoff logic.
- **Likely Follow-Up:** *How is a DB deadlock different from a simple lock timeout?* -> Deadlock is a cyclic wait detected immediately by the lock graph; a timeout is waiting too long on a non-cyclic blocker.
- **Common Trap:** Catching deadlock exceptions and returning HTTP 500 without retrying or fixing lock ordering.
</details>

---

## 3. Operating System & Runtime Scenarios (7–12)

<details>
<summary>7. [Intermediate] A service shows 95% CPU utilization, yet request throughput is very low and latency is terrible.</summary>

- **Concise Answer:** High CPU with low useful work usually points to lock/mutex contention, excessive context switching, GC thrashing, or a tight retry/spin loop.
- **Go Deeper:**
  - Check `vmstat` / `pidstat -w`: huge voluntary/involuntary context switches (`cs`) indicate thread contention or oversubscription.
  - Check user vs system (`%usr` vs `%sys`) CPU: high `%sys` suggests heavy syscalls, spinlocks, or memory allocation/page-fault storms.
  - Profile with `perf` / flamegraphs or runtime GC logs to see whether threads are stuck in `malloc`, GC stop-the-world, or regex backtracking.
- **Likely Follow-Up:** *What happens if you run 500 CPU-bound threads on an 8-core machine?* -> Heavy context-switching overhead and cache thrashing reduce net throughput.
- **Common Trap:** Assuming high CPU always means "add more threads" or "we're doing lots of useful business logic."
</details>

<details>
<summary>8. [Intermediate] A container or Linux process abruptly dies with exit code `137` and no application stack trace.</summary>

- **Concise Answer:** Exit code `137` (`128 + 9`, `SIGKILL`) typically means the Linux OOM (Out-Of-Memory) killer terminated the process for exceeding host RAM or its cgroup memory limit.
- **Go Deeper:**
  - Verify via `dmesg -T | grep -i oom` or Kubernetes pod `OOMKilled` status.
  - Distinguish a genuine memory leak (RSS growing monotonically over time) from a traffic/payload spike or misconfigured JVM/runtime heap limit exceeding the container cgroup limit.
  - Capture heap profiles before the limit is hit and set runtime memory caps slightly below the cgroup limit.
- **Likely Follow-Up:** *Why didn't the process catch the signal and shut down gracefully?* -> `SIGKILL` (`kill -9`) cannot be caught, blocked, or ignored by user-space code.
- **Common Trap:** Doubling the container memory limit forever without checking for an unbounded in-memory cache or leak.
</details>

<details>
<summary>9. [Intermediate] Disk usage reports only 60% used via `df -h`, yet writes fail with `No space left on device` (`ENOSPC`).</summary>

- **Concise Answer:** Either the filesystem has exhausted all **inodes** (millions of tiny files) or deleted files are still held open by a running process.
- **Go Deeper:**
  - Run `df -i` to check inode usage (`IUse% = 100%`).
  - Run `lsof +L1` to find unlinked-but-open files (e.g., rotated log files still held by an un-reloaded daemon) whose blocks are not freed until the file descriptor closes.
- **Likely Follow-Up:** *Why doesn't `rm` free the space if a process still holds the file descriptor?* -> `rm` removes the directory link, but the kernel keeps the inode and data blocks alive until the open count drops to zero.
- **Common Trap:** Hunting only for large files with `du -sh` (which misses unlinked open files and ignores inode exhaustion).
</details>

<details>
<summary>10. [Advanced] System load average is 40 on an 8-core machine, yet CPU idle is 80%.</summary>

- **Concise Answer:** Load average on Linux counts both runnable (`R`) and **uninterruptible sleep (`D`)** tasks; high load with high CPU idle means processes are stalled waiting on slow disk I/O or NFS.
- **Go Deeper:**
  - Check `iostat -xz 1` for `%util` near 100% and high `await` (I/O latency).
  - Check `ps aux` or `top` for processes in state `D`.
  - Common culprits: failing disk, saturated EBS IOPS burst credits, or an unreachable NFS mount.
- **Likely Follow-Up:** *Why can't you `kill -9` a process stuck in `D` state?* -> Signals are delivered when a process returns from kernel mode; a task blocked inside an uninterruptible kernel I/O wait will only process `SIGKILL` once the I/O returns or times out.
- **Common Trap:** Treating load average as a pure CPU utilization metric.
</details>

<details>
<summary>11. [Intermediate] After running for several days, a service fails with `Too many open files` (`EMFILE`).</summary>

- **Concise Answer:** The process is leaking file descriptors (unclosed sockets, files, or pipes) or its `RLIMIT_NOFILE` (`ulimit -n`) limit is too low for concurrent connections.
- **Go Deeper:**
  - Inspect `/proc/<pid>/fd` or `lsof -p <pid>` to see what type of FDs are accumulating (e.g., `CLOSE_WAIT` sockets vs open log/temp files).
  - Fix the resource leak (ensure `close()` in `finally`/`defer`/RAII blocks) and configure appropriate `LimitNOFILE` in systemd/container specs.
- **Likely Follow-Up:** *Why are network sockets counted under "open files"?* -> In Unix, "everything is a file"—sockets, pipes, and regular files all share the per-process file descriptor table.
- **Common Trap:** Only raising `ulimit -n` to 1,000,000 when a leak is growing linearly—that just delays the crash.
</details>

<details>
<summary>12. [Basic] A server's child processes finish their work, yet `ps` shows thousands of `<defunct>` processes until the parent restarts.</summary>

- **Concise Answer:** Those are **zombie processes**—children that exited, but the parent process never called `wait()`/`waitpid()` (or ignored `SIGCHLD`) to reap their exit status.
- **Go Deeper:**
  - Zombies consume negligible RAM (no user memory), only a PID and process-table entry, until the PID table fills up (`fork` fails).
  - Fix the parent to reap children asynchronously on `SIGCHLD` or set `SIGCHLD` disposition to `SIG_IGN` (POSIX/Linux auto-reap).
- **Likely Follow-Up:** *What happens if the parent dies before reaping?* -> `init` (PID 1) adopts the orphaned processes and reaps them.
- **Common Trap:** Trying to `kill -9` a zombie—it is already dead! You must fix or restart the parent.
</details>

---

## 4. Networking & TLS Scenarios (13–18)

<details>
<summary>13. [Intermediate] `ss -tan` shows thousands of TCP sockets on the application server stuck in `CLOSE_WAIT`.</summary>

- **Concise Answer:** `CLOSE_WAIT` means the **remote peer closed** its side (sent `FIN`), and the **local application** has not called `close()` on the socket—almost always an application socket/HTTP-client leak.
- **Go Deeper:**
  - Contrast with `TIME_WAIT` (normal post-close cleanup after local side closed first).
  - Common bug: reading an HTTP response body conditionally or forgetting to close response streams/connections in error paths.
  - Inspect which PID owns the `CLOSE_WAIT` sockets (`ss -tanp`) and audit connection-pool / `try-with-resources` handling.
- **Likely Follow-Up:** *Will tuning `tcp_fin_timeout` fix `CLOSE_WAIT`?* -> No; the kernel is waiting on the *local user-space process* to close the FD.
- **Common Trap:** Confusing `CLOSE_WAIT` (local app bug) with `TIME_WAIT` (normal TCP state after active close).
</details>

<details>
<summary>14. [Intermediate] A high-churn microservice making thousands of outbound HTTP calls per second fails with `EADDRNOTAVAIL` (ephemeral port exhaustion).</summary>

- **Concise Answer:** Opening a fresh TCP connection per outbound request leaves closed sockets in `TIME_WAIT` for ~60s, exhausting the ~28,000 ephemeral source ports to a single destination IP:port.
- **Go Deeper:**
  - Fix at the application layer first: enable **HTTP keep-alive / connection pooling** so connections are reused instead of torn down per request.
  - Secondary OS tuning: widen `ip_local_port_range` or add multiple destination IPs/VIPs if truly needed.
- **Likely Follow-Up:** *Why is `tcp_tw_recycle` dangerous and removed in modern Linux?* -> It breaks NATed clients behind a shared IP with differing PAWS timestamps.
- **Common Trap:** Disabling `TIME_WAIT` instead of fixing missing connection reuse.
</details>

<details>
<summary>15. [Intermediate] Users report intermittent `TLS handshake failed` or `ERR_CERT_AUTHORITY_INVALID` errors on a newly deployed HTTPS endpoint.</summary>

- **Concise Answer:** Common causes are a missing intermediate CA certificate in the server's chain, clock skew on client/server, SNI mismatch, or expired certificates.
- **Go Deeper:**
  - Test with `openssl s_client -connect host:443 -servername host` to inspect the full presented certificate chain, expiry dates, and SANs (Subject Alternative Names).
  - Desktop browsers sometimes cache intermediates, hiding a missing intermediate chain that breaks `curl`, mobile apps, or backend clients.
- **Likely Follow-Up:** *Why does SNI (Server Name Indication) matter when multiple domains share one IP?* -> The client sends the target hostname in `ClientHello` so the server selects the right certificate before encryption begins.
- **Common Trap:** Testing only in a local browser that already cached the intermediate cert, missing the broken chain for API clients.
</details>

<details>
<summary>16. [Basic] A service can `curl` an internal IP directly, but `curl https://service.internal` hangs or fails with `Could not resolve host`.</summary>

- **Concise Answer:** The failure is at **DNS resolution**, not L3/L4 network reachability—check `/etc/resolv.conf`, CoreDNS/kube-dns health, search domains, and UDP/TCP port 53 firewall rules.
- **Go Deeper:**
  - Test with `dig` or `nslookup` against the configured resolver vs a known-good resolver.
  - Watch for DNS `ndots:5` amplification in Kubernetes causing 4–5 failed search-domain lookups before resolving external names, or conntrack UDP table drops.
- **Likely Follow-Up:** *Why can DNS still fail if UDP port 53 is open?* -> Large DNS responses (DNSSEC, many TXT/SRV records) fall back to **TCP port 53**.
- **Common Trap:** Debugging application TLS/HTTP settings when DNS never returned an IP.
</details>

<details>
<summary>17. [Advanced] Small HTTP responses work fine, but large payloads hang or stall indefinitely over a VPN or tunnel.</summary>

- **Concise Answer:** This is classic **Path MTU Discovery (PMTUD) blackholing**—packets larger than the tunnel's reduced MTU are dropped, and a firewall drops the `ICMP Fragmentation Needed` (`Type 3 Code 4`) messages.
- **Go Deeper:**
  - VPN/GRE/VXLAN encapsulation adds headers, shrinking effective MTU below 1500 bytes (e.g., 1400–1420).
  - Verify with `ping -M do -s 1472 <host>` (Linux) to find the exact max unfragmented payload.
  - Fix by enabling **TCP MSS clamping** at the tunnel/gateway or allowing ICMP `Packet Too Big` / `Fragmentation Needed`.
- **Likely Follow-Up:** *Why do small packets succeed while large ones fail?* -> Small packets (like TCP handshake or tiny JSON) fit inside the smaller tunnel MTU.
- **Common Trap:** Blocking *all* ICMP in firewall rules under the mistaken belief that "ICMP is only for ping."
</details>

<details>
<summary>18. [Intermediate] After a failover to a new IP, some clients still hit the old dead server for 20+ minutes.</summary>

- **Concise Answer:** DNS records are cached up to their **TTL** by recursive resolvers, OS stubs, and JVM/runtime caches (some runtimes cache DNS forever by default unless configured).
- **Go Deeper:**
  - Lower DNS TTLs *before* planned migrations (e.g., 60s), or use a stable load-balancer/anycast VIP so backend IP changes don't require DNS changes.
  - Check application-level HTTP client pools—persistent keep-alive connections also stay pinned to the old IP until closed or recycled.
- **Likely Follow-Up:** *Why not set DNS TTL to `0` or `1` second everywhere?* -> It floods authoritative DNS servers and adds DNS lookup latency to every request.
- **Common Trap:** Forgetting that long-lived TCP connection pools ignore DNS TTL updates until connections reconnect.
</details>

---

## 5. Caching, Queues & Distributed Systems Scenarios (19–23)

<details>
<summary>19. [Intermediate] Every hour at `:00`, database CPU spikes to 100% for 30 seconds and then recovers.</summary>

- **Concise Answer:** A **cache stampede** (or synchronized cron job): many hot keys expire at the exact same TTL boundary, causing thousands of concurrent requests to miss cache and hit the DB simultaneously.
- **Go Deeper:**
  - **Fixes:** Add random **jitter** to TTLs (e.g., `3600s ± 300s`), use **request coalescing / singleflight** (only one worker recomputes a missing key while others wait), or refresh hot keys asynchronously before expiry.
  - Also check for hourly cron jobs across all app servers firing at `:00`.
- **Likely Follow-Up:** *What happens if a key doesn't exist in the DB at all and attackers keep requesting it?* -> Cache penetration; mitigate with short-TTL negative caching or a Bloom filter.
- **Common Trap:** Increasing Redis memory when the issue is synchronized expiry, not capacity.
</details>

<details>
<summary>20. [Intermediate] A Redis cache hit rate drops from 98% to 40%, and eviction metrics shoot up.</summary>

- **Concise Answer:** The working set exceeded `maxmemory`, triggering the eviction policy (e.g., `allkeys-lru`), or a new feature started caching large/unbounded keys without TTLs.
- **Go Deeper:**
  - Inspect `INFO memory`, `INFO stats` (`evicted_keys`), and run `redis-cli --bigkeys` / `--memkeys` (or key-prefix sampling).
  - Ensure non-essential cache entries have explicit TTLs and compress or trim oversized cached blobs.
- **Likely Follow-Up:** *What happens if `maxmemory-policy` is set to `noeviction`?* -> All new writes (`SET`) fail with OOM errors once full.
- **Common Trap:** Leaving cache keys with infinite TTL (`-1`) so stale one-off keys crowd out hot keys.
</details>

<details>
<summary>21. [Intermediate] A message queue consumer lag grows continuously, even though consumers have spare CPU and memory.</summary>

- **Concise Answer:** Either concurrency is capped by **partition/shard count** (more consumers than partitions leave extra consumers idle), or each message blocks synchronously on a slow downstream API/DB call.
- **Go Deeper:**
  - Check consumer-group assignment: in Kafka, max parallel consumers per group = number of partitions.
  - Check per-message processing time: a 200 ms downstream call caps a single-threaded consumer at 5 msg/s.
  - Also check for **poison-pill messages** causing crash-and-redeliver loops on one partition.
- **Likely Follow-Up:** *How do you handle a poison-pill message without blocking the whole partition?* -> Bounded retries followed by routing the failed message to a Dead Letter Queue (DLQ) with alerting.
- **Common Trap:** Spinning up 50 consumer pods when the topic only has 6 partitions.
</details>

<details>
<summary>22. [Advanced] Downstream service B slows down from 20 ms to 5 seconds, and within 2 minutes upstream service A (and unrelated endpoints) goes completely down.</summary>

- **Concise Answer:** **Cascading failure** caused by missing timeouts, unbounded thread pools/retries—service A's worker threads block waiting on B, exhausting A's pool for all endpoints.
- **Go Deeper:**
  - **Fix:** Enforce strict connect/read **timeouts**, wrap calls in a **circuit breaker** (fail fast when B's error rate spikes), isolate pools with **bulkheads**, and use **exponential backoff with jitter** on retries (never immediate tight retries, which amplify load 3x–10x).
- **Likely Follow-Up:** *Why is jitter essential in retry backoff?* -> Without jitter, all failed clients retry at the exact same second, creating synchronized retry storms.
- **Common Trap:** Adding automatic retries *without* a circuit breaker or retry budget, turning a partial slowdown into a self-inflicted DDoS.
</details>

<details>
<summary>23. [Intermediate] An email/payment webhook consumer occasionally processes the same event twice, charging a user or sending duplicate emails.</summary>

- **Concise Answer:** Distributed queues and networks provide **at-least-once delivery**; consumers must be **idempotent** using an idempotency key stored atomically with the side effect.
- **Go Deeper:**
  - Store `event_id` / `idempotency_key` in a DB table with a `UNIQUE` constraint inside the same transaction as the state update (or check-and-set in Redis with TTL for external calls).
  - On duplicate delivery, catch the unique-key violation and return `200 OK` / ack the message cleanly.
- **Likely Follow-Up:** *Can a distributed system guarantee true "exactly-once delivery" over an unreliable network?* -> No; you achieve *effectively-once processing* by combining at-least-once delivery with idempotent consumers.
- **Common Trap:** Relying on an in-memory `Set` of seen IDs, which resets on pod restart and fails across multiple replicas.
</details>

---

## 6. Security & ML Production Scenarios (24–26)

<details>
<summary>24. [Intermediate] An application stores user session state in signed JWTs, and a user reports their account was compromised—yet "Log out everywhere" doesn't invalidate the attacker's token.</summary>

- **Concise Answer:** Stateless JWTs remain valid until their `exp` timestamp because the server does not check a session store; mitigation requires short-lived access tokens plus revocable refresh tokens (or a token revocation list / version check).
- **Go Deeper:**
  - Keep access JWTs short-lived (e.g., 5–15 minutes) and store refresh tokens server-side (hashed) so they can be revoked immediately.
  - Optionally store a `token_version` per user in a fast cache/DB and reject tokens with an older version on sensitive actions.
- **Likely Follow-Up:** *What is the difference between a signed JWT (JWS) and an encrypted JWT (JWE)?* -> JWS is base64-encoded and readable by anyone (integrity only); JWE encrypts the payload for confidentiality.
- **Common Trap:** Storing sensitive secrets inside a standard signed JWT payload assuming signing hides it.
</details>

<details>
<summary>25. [Intermediate] A fraud-detection ML model achieved 99.4% accuracy in offline validation, yet misses 80% of real fraud in production.</summary>

- **Concise Answer:** Two classic culprits: (1) **accuracy on an imbalanced dataset** (0.5% fraud means predicting "not fraud" gets 99.5% accuracy), and (2) **data leakage or train-serve skew**.
- **Go Deeper:**
  - Evaluate with **PR-AUC, recall at fixed precision, and F1** instead of raw accuracy.
  - Audit features for **target leakage** (e.g., a post-transaction `chargeback_flag` or future aggregate) and verify that feature transformations in serving match training identically.
- **Likely Follow-Up:** *How do you detect feature drift once the model is live?* -> Monitor input feature distributions (PSI/KS test) and prediction score distributions against the training baseline.
- **Common Trap:** Optimizing accuracy on rare-event classification or splitting time-series fraud data randomly instead of chronologically.
</details>

<details>
<summary>26. [Basic] A web API returns `403` / `CORS error` in the browser, even though the exact same `curl` command succeeds with `200 OK`.</summary>

- **Concise Answer:** CORS is enforced **only by browsers** (Same-Origin Policy), not `curl`; the server is missing the required `Access-Control-Allow-Origin` / `Access-Control-Allow-Headers` response headers or failing the `OPTIONS` preflight request.
- **Go Deeper:**
  - Inspect the browser Network tab for the `OPTIONS` preflight status and headers.
  - Ensure the server explicitly whitelists allowed origins (never reflect arbitrary `Origin` headers blindly alongside `Access-Control-Allow-Credentials: true`).
- **Likely Follow-Up:** *Does CORS protect an API from `curl` or malicious backend scripts?* -> No; CORS only relaxes browser cross-origin restrictions—authentication and authorization must still be enforced server-side.
- **Common Trap:** Setting `Access-Control-Allow-Origin: *` with `Allow-Credentials: true` (invalid per spec) or reflecting any `Origin` without validation.
</details>

---

**Navigation:** [Previous: Rapid-Fire One-Liners by Subject](./rapid-fire-one-liners-by-subject.md) | [Interview Bank Index](./README.md) | [Next: Behavioural & HR Basics](./behavioural-and-hr-basics.md)
