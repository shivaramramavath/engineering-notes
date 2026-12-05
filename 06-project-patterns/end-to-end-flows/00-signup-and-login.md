# End-to-End Flow 00: Signup and Login

> **Intent:** Provision a new user in 1 DB hit with zero enumeration leaks, and log in with 1 DB `SELECT` + Redis write-behind `last_seen`.

## Sequence Diagram
```mermaid
sequenceDiagram
    participant B as Browser
    participant A as API
    participant D as Primary DB
    participant R as Redis
    participant Q as Queue

    B->>A: POST /signup (email, password)
    A->>A: Normalize + Argon2id hash
    A->>D: INSERT ... ON CONFLICT DO NOTHING RETURNING id
    A->>Q: ENQUEUE verification/notice email
    A-->>B: 202 Uniform Response
    B->>A: POST /login (email, password)
    A->>D: SELECT id, password_hash, failed_attempts, locked_until
    A->>A: Verify Argon2id (constant-time path)
    A->>R: HSET last_seen:<id> <ts> + SET session:<sid>
    A-->>B: 200 OK (HttpOnly Cookie)
```

## One-DB-Hit & Trade-Offs
- **Signup:** `INSERT ... ON CONFLICT DO NOTHING RETURNING` prevents duplicate accounts in 1 hit; **Login:** 1 `SELECT` + 0 synchronous DB writes on clean login (`last_seen` buffered in Redis; up to a few seconds of lag is acceptable).
- **Failure Matrix:** Duplicate signup → `202` uniform response; 5 wrong logins → atomic `failed_attempts = failed_attempts + 1` locks account.
