# Mock Interview Sets (45-Minute Timed Sessions)

> **Summary:** 6 complete 45-minute role-specific mock interview sets (Backend, Full-Stack, Systems/Infra, ML/Data, Security-Focused, New-Grad Generalist) with time budgets, scoring rubrics, and expected answers.

## Table of Contents
- [1. How to Run These Mock Sets](#1-how-to-run-these-mock-sets)
- [2. Universal 45-Minute Scoring Rubric](#2-universal-45-minute-scoring-rubric)
- [3. Set 1: Backend Engineer](#3-set-1-backend-engineer)
- [4. Set 2: Full-Stack Engineer](#4-set-2-full-stack-engineer)
- [5. Set 3: Systems & Infrastructure Engineer](#5-set-3-systems--infrastructure-engineer)
- [6. Set 4: ML / Data Engineer](#6-set-4-ml--data-engineer)
- [7. Set 5: Security-Focused Engineer](#7-set-5-security-focused-engineer)
- [8. Set 6: New-Grad / CS Generalist](#8-set-6-new-grad--cs-generalist)

---

## 1. How to Run These Mock Sets

1. Set a **45-minute timer**. Answer out loud (or record yourself) *before* expanding any `<details>` block.
2. Stick strictly to the **time budget** per section—running over on warm-ups steals time from design and debugging.
3. Score yourself honestly using the rubric below after completing the entire set.

---

## 2. Universal 45-Minute Scoring Rubric

| Dimension | 1 (Needs Work) | 2 (Developing) | 3 (Strong) | 4 (Hire-Ready) |
| :--- | :--- | :--- | :--- | :--- |
| **Core Accuracy** | Major factual gaps | Mostly right, misses key mechanism | Accurate, clear mechanism | Crisp, accurate, handles edge cases |
| **Trade-Off Reasoning** | One-size-fits-all answers | Names pros/cons when prompted | Proactively states trade-offs | Quantifies impact & decides clearly |
| **Debugging / Problem Solving** | Random guessing | Linear checklist, slow to isolate | Structured layer-by-layer isolation | Fast root-cause + safe mitigation |
| **Communication** | Rambling or silent | Understandable with nudges | Structured (5-step / STAR) | Concise, calm, drives the conversation |

**Target:** `12+/16` across the 4 dimensions with no `1`s.

---

## 3. Set 1: Backend Engineer

**Time Budget:**
- `00:00–05:00` — Rapid-Fire Warm-Up (DBMS & CN)
- `05:00–20:00` — Deep-Dive Technical Q&A (Transactions, Indexing, Concurrency)
- `20:00–35:00` — Production Scenario + Mini Design
- `35:00–45:00` — Behavioral + Wrap-Up

### Prompts & Expected Answers

<details>
<summary>Q1 (00:00–05:00) [Warm-Up] Explain the difference between `READ COMMITTED` and `REPEATABLE READ`, and when you'd care.</summary>

- **Expected Answer:** Under `READ COMMITTED`, each statement sees data committed before that statement starts (non-repeatable reads possible). Under `REPEATABLE READ`, the transaction sees a consistent snapshot from its start (or first query). Choose `REPEATABLE READ` for multi-query reports or balance checks that require a consistent point-in-time view.
</details>

<details>
<summary>Q2 (05:00–12:30) [Deep-Dive] How does a composite B+ tree index `(status, created_at)` behave for `WHERE created_at > ...` vs `WHERE status = 'OPEN' AND created_at > ...`?</summary>

- **Expected Answer:** Follows the **leftmost prefix rule**: `(status, created_at)` is sorted first by `status`, then by `created_at` within each `status`. `status = 'OPEN' AND created_at > ...` uses both columns efficiently (range scan within `'OPEN'`). `WHERE created_at > ...` alone cannot use the leading `status` prefix efficiently and typically falls back to a full scan or index-skip scan.
</details>

<details>
<summary>Q3 (12:30–20:00) [Deep-Dive] What is the difference between optimistic and pessimistic locking, and how do you implement each in SQL?</summary>

- **Expected Answer:** Pessimistic locking acquires DB row locks upfront (`SELECT ... FOR UPDATE`), preventing conflicts at the cost of blocking. Optimistic locking reads a `version` column without locking and updates with `WHERE id = ? AND version = ?`, retrying if `0` rows are affected. Use pessimistic under high contention; optimistic under low contention with long think-times.
</details>

<details>
<summary>Q4 (20:00–35:00) [Scenario & Mini Design] Design an idempotent `/orders` POST endpoint that charges a payment provider and writes to Postgres, and explain what happens if the client retries after a 5s timeout.</summary>

- **Expected Answer:** Require an `Idempotency-Key` header from the client. Store `(idempotency_key, request_hash, status, response_body)` in Postgres with a `UNIQUE` constraint. On retry: if the key exists and is `COMPLETED`, return the stored response without re-charging; if `IN_PROGRESS`, return `409` or wait; if `request_hash` differs, return `422`. Pass the same idempotency key to the external payment provider so network retries don't double-charge.
</details>

<details>
<summary>Q5 (35:00–45:00) [Behavioral] Tell me about a production bug or performance bottleneck you diagnosed and fixed.</summary>

- **Expected Answer:** STAR structure: 15s context, 15s your ownership, 45s concrete diagnostic steps (logs/profiler/`EXPLAIN`/metrics) and fix, 15s measurable result + prevention added.
</details>

---

## 4. Set 2: Full-Stack Engineer

**Time Budget:**
- `00:00–05:00` — Rapid-Fire Warm-Up (HTTP, Browser, APIs)
- `05:00–20:00` — Deep-Dive Technical Q&A (Auth, CORS, Caching, State)
- `20:00–35:00` — End-to-End Debugging Scenario
- `35:00–45:00` — Behavioral + Wrap-Up

### Prompts & Expected Answers

<details>
<summary>Q1 (00:00–05:00) [Warm-Up] What happens from the moment a user submits a URL in the browser until the first byte of HTML renders?</summary>

- **Expected Answer:** DNS lookup -> TCP 3-way handshake -> TLS handshake -> HTTP `GET` request -> Server/CDN processes and returns HTML -> Browser parses HTML, builds DOM/CSSOM, executes JS, and paints.
</details>

<details>
<summary>Q2 (05:00–12:30) [Deep-Dive] Compare storing auth tokens in `localStorage` vs `HttpOnly; Secure; SameSite=Lax` cookies.</summary>

- **Expected Answer:** `localStorage` is readable by any JavaScript on the page, making tokens trivially stealable via XSS. `HttpOnly` cookies cannot be read by JS (mitigating XSS token theft), `Secure` requires HTTPS, and `SameSite=Lax` mitigates CSRF on cross-site POSTs—pair with CSRF tokens for state-changing endpoints if cross-origin requests are needed.
</details>

<details>
<summary>Q3 (12:30–20:00) [Deep-Dive] How do HTTP `ETag` and `Cache-Control` work together to reduce bandwidth and latency?</summary>

- **Expected Answer:** `Cache-Control: max-age=60` lets the browser reuse a cached response without contacting the server for 60s. Once stale, the browser sends `If-None-Match: <ETag>`; if unchanged, the server returns `304 Not Modified` with no body, saving bandwidth. For hashed static assets (`app.a1b2c3.js`), use `Cache-Control: public, max-age=31536000, immutable`.
</details>

<details>
<summary>Q4 (20:00–35:00) [Scenario] A React/SPA page loads slowly (4.5s LCP) and triggers 12 sequential API calls on mount. How do you diagnose and fix it?</summary>

- **Expected Answer:** Inspect browser DevTools Network waterfall & Lighthouse/Performance tab: separate bundle download/parse time from API waterfall. Fix API waterfall by batching or parallelizing requests (`Promise.all`), adding a BFF/aggregated endpoint or pagination, enabling HTTP/2 multiplexing, gzip/brotli compression, code-splitting heavy routes, and caching static assets on a CDN.
</details>

<details>
<summary>Q5 (35:00–45:00) [Behavioral] Tell me about a time you collaborated closely with product/design or another team to ship a user-facing feature with ambiguous requirements.</summary>

- **Expected Answer:** STAR structure emphasizing early alignment, clarifying edge cases (loading/error/empty states), incremental validation, and measurable user/team impact.
</details>

---

## 5. Set 3: Systems & Infrastructure Engineer

**Time Budget:**
- `00:00–05:00` — Rapid-Fire Warm-Up (OS & Architecture)
- `05:00–20:00` — Deep-Dive Technical Q&A (Virtual Memory, Scheduling, Containers)
- `20:00–35:00` — Live Linux/Networking Incident Triage
- `35:00–45:00` — Behavioral + Wrap-Up

### Prompts & Expected Answers

<details>
<summary>Q1 (00:00–05:00) [Warm-Up] What is the difference between a system call and a regular library function call?</summary>

- **Expected Answer:** A library call runs entirely in user space; a system call traps into kernel mode (via `syscall` instruction), switches privilege ring, validates arguments, executes kernel code, and returns to user space—incurring higher overhead.
</details>

<details>
<summary>Q2 (05:00–12:30) [Deep-Dive] Walk through what happens when a process accesses a virtual address that is not in the TLB and not yet mapped in RAM.</summary>

- **Expected Answer:** CPU checks TLB (miss) -> hardware/OS walks multi-level page table -> PTE marked invalid/not-present -> raises page fault -> OS checks VMA permissions (if illegal, `SIGSEGV`) -> allocates a physical frame (evicting a clean/dirty page if RAM is full) -> loads page from disk/zero-fills -> updates PTE and TLB -> retries the faulting instruction.
</details>

<details>
<summary>Q3 (12:30–20:00) [Deep-Dive] How do Linux containers isolate processes without running a separate guest kernel?</summary>

- **Expected Answer:** **Namespaces** isolate visibility (PID, net, mnt, ipc, uts, user), **cgroups** enforce resource quotas (CPU, memory, I/O), and **seccomp / capabilities** restrict syscalls. Unlike VMs, containers share the host Linux kernel, giving near-native startup and low overhead at the cost of a shared kernel attack surface.
</details>

<details>
<summary>Q4 (20:00–35:00) [Incident Triage] A fleet of nodes experiences packet drops, high `CLOSE_WAIT` sockets, and periodic OOM kills after a kernel/runtime upgrade. How do you triage?</summary>

- **Expected Answer:** Triage in parallel: (1) `dmesg -T` and cgroup metrics for OOM killer target and RSS growth; (2) `ss -tanp` to identify which process leaks `CLOSE_WAIT` sockets; (3) `netstat -s` / `ethtool -S` / `conntrack` counts for packet drops. Mitigate by draining/rolling back affected nodes, then isolate the FD/memory leak with heap/FD profiling.
</details>

<details>
<summary>Q5 (35:00–45:00) [Behavioral] Tell me about a time you automated a toil-heavy operational task or improved system reliability.</summary>

- **Expected Answer:** STAR structure highlighting baseline toil/risk, automation/observability built, safety checks (dry-run/rollback), and time or incident reduction.
</details>

---

## 6. Set 4: ML / Data Engineer

**Time Budget:**
- `00:00–05:00` — Rapid-Fire Warm-Up (Bias-Variance, Metrics)
- `05:00–20:00` — Deep-Dive Technical Q&A (Trees, Regularization, Leakage)
- `20:00–35:00` — Modeling & Pipeline Scenario
- `35:00–45:00` — Behavioral + Wrap-Up

### Prompts & Expected Answers

<details>
<summary>Q1 (00:00–05:00) [Warm-Up] Why do we split data into train, validation, and test sets instead of just train and test?</summary>

- **Expected Answer:** The validation set tunes hyperparameters and selects models; tuning on the test set leaks test information into model selection and produces an optimistically biased final estimate.
</details>

<details>
<summary>Q2 (05:00–12:30) [Deep-Dive] Compare Random Forest and Gradient Boosted Decision Trees (XGBoost/LightGBM) on bias, variance, and sensitivity to noise.</summary>

- **Expected Answer:** Random Forest bags deep, low-bias trees in parallel to cut **variance** and is robust to noisy labels/outliers. GBDT trains shallow trees sequentially on residuals to cut **bias**, often achieving higher accuracy on tabular data, but is more sensitive to noisy labels and requires careful regularization/early stopping to avoid overfitting.
</details>

<details>
<summary>Q3 (12:30–20:00) [Deep-Dive] How does scaling features (StandardScaler) before `train_test_split` cause data leakage, and how do you prevent it?</summary>

- **Expected Answer:** Computing global mean and variance across the whole dataset leaks test-set distribution statistics into training. Prevent it by wrapping preprocessing and modeling inside a `Pipeline` fit *only* on each training fold.
</details>

<details>
<summary>Q4 (20:00–35:00) [Scenario] You are building a churn prediction model (2% monthly churn). Offline AUC is 0.88, but business stakeholders ask how to choose a threshold and monitor it in production.</summary>

- **Expected Answer:** Tie threshold to business cost/capacity: e.g., if retention team can contact top 5% of users, evaluate precision@5% and expected value (`TP * saved_value - FP * outreach_cost`). Use time-based validation splits. In production, monitor feature drift (PSI), prediction score drift, and delayed ground-truth precision/recall.
</details>

<details>
<summary>Q5 (35:00–45:00) [Behavioral] Tell me about a time your initial technical hypothesis or model/pipeline approach didn't work, and how you pivoted.</summary>

- **Expected Answer:** STAR structure showing data-driven diagnosis, dropping a flawed assumption early, and delivering a simpler or more reliable solution.
</details>

---

## 7. Set 5: Security-Focused Engineer

**Time Budget:**
- `00:00–05:00` — Rapid-Fire Warm-Up (CIA, AuthN/AuthZ, Hashing)
- `05:00–20:00` — Deep-Dive Technical Q&A (Crypto, Web Defenses, Least Privilege)
- `20:00–35:00` — Defensive Threat Modeling Scenario
- `35:00–45:00` — Behavioral + Wrap-Up

### Prompts & Expected Answers

<details>
<summary>Q1 (00:00–05:00) [Warm-Up] Why is encryption not a substitute for hashing for password storage?</summary>

- **Expected Answer:** Encryption is reversible—anyone who compromises the decryption key (or DB + key) recovers all plaintext passwords. Salted, slow, memory-hard hashing (Argon2id) is one-way so passwords cannot be decrypted.
</details>

<details>
<summary>Q2 (05:00–12:30) [Deep-Dive] Explain how TLS 1.3 establishes a secure channel and what Forward Secrecy provides.</summary>

- **Expected Answer:** Client and server exchange ephemeral Diffie-Hellman (ECDHE) key shares in 1-RTT, authenticate the server via its certificate signature, and derive symmetric AEAD session keys. Forward Secrecy ensures that even if the server's long-term private key is compromised later, past recorded traffic cannot be decrypted because ephemeral keys were discarded.
</details>

<details>
<summary>Q3 (12:30–20:00) [Deep-Dive] How do you defend a multi-tenant web application against IDOR (Insecure Direct Object Reference), SQLi, and XSS simultaneously?</summary>

- **Expected Answer:** Enforce server-side object-level authorization checks (`WHERE id = ? AND tenant_id = ?`) on every request for IDOR; use parameterized queries/prepared statements everywhere for SQLi; apply context-aware output encoding plus a strict CSP (and `HttpOnly` cookies) for XSS.
</details>

<details>
<summary>Q4 (20:00–35:00) [Defensive Scenario] You are reviewing a new file-upload microservice that accepts user PDFs/images, stores them in object storage, and triggers an async parser. What threats and controls do you design?</summary>

- **Expected Answer:** Validate file size limits, magic-byte/MIME verification (don't trust `Content-Type`), generate random UUID keys (prevent path traversal/overwrites), serve downloads from a separate sandboxed domain with `Content-Disposition: attachment` and `X-Content-Type-Options: nosniff`, run the parser in an unprivileged, network-isolated sandbox (least privilege + seccomp), and scan/log anomalies.
</details>

<details>
<summary>Q5 (35:00–45:00) [Behavioral] Tell me about a time you pushed back on a feature or shortcut because of security, privacy, or reliability risk.</summary>

- **Expected Answer:** STAR structure showing risk quantified calmly, proposing a pragmatic safe alternative rather than just saying "no," and winning stakeholder buy-in.
</details>

---

## 8. Set 6: New-Grad / CS Generalist

**Time Budget:**
- `00:00–05:00` — Rapid-Fire Warm-Up (DSA & OOP)
- `05:00–20:00` — Core CS Breadth (OS + DBMS + CN)
- `20:00–35:00` — Problem-Solving & System Reasoning
- `35:00–45:00` — Behavioral + Wrap-Up

### Prompts & Expected Answers

<details>
<summary>Q1 (00:00–05:00) [Warm-Up] When would you choose a Hash Map vs a Balanced BST (`TreeMap`) vs a Trie?</summary>

- **Expected Answer:** Hash Map for $O(1)$ average exact-key lookup; Balanced BST for $O(\log N)$ sorted order and range queries (`floor`/`ceiling`); Trie for $O(L)$ prefix searches and autocomplete on strings.
</details>

<details>
<summary>Q2 (05:00–12:30) [Core Breadth] Explain the difference between a process, a thread, and a deadlock—and how you prevent deadlocks in code.</summary>

- **Expected Answer:** Processes isolate virtual memory; threads share process memory. Deadlock requires mutual exclusion, hold-and-wait, no preemption, and circular wait. Prevent it in code most practically by breaking circular wait—always acquire multiple locks in a fixed global order.
</details>

<details>
<summary>Q3 (12:30–20:00) [Core Breadth] Why do databases use B+ trees for indexes, and why does TCP use a 3-way handshake instead of 2-way?</summary>

- **Expected Answer:** B+ trees minimize disk I/O with high fan-out (3–4 levels) and link leaf nodes for fast range scans. TCP uses 3-way handshake so *both* sides confirm sequence numbers and reachability (2-way leaves the server unable to distinguish stale duplicate `SYN`s from fresh connections).
</details>

<details>
<summary>Q4 (20:00–35:00) [Problem-Solving] Design a basic URL shortener (like `short.ly/abc123`)—cover API, DB schema, encoding, and how you handle 10:1 read-heavy traffic.</summary>

- **Expected Answer:** API: `POST /shorten` (returns short code) and `GET /{code}` (`301`/`302` redirect). Schema: `(id, short_code UNIQUE, long_url, created_at)`. Encode unique auto-increment/Snowflake ID in Base62 (7 chars = $62^7 \approx 3.5\text{T}$ URLs). Handle 10:1 read traffic with a Redis cache-aside layer for hot codes and read replicas for DB reads.
</details>

<details>
<summary>Q5 (35:00–45:00) [Behavioral] Tell me about a challenging university/personal/internship project where you had to learn a new stack quickly.</summary>

- **Expected Answer:** STAR structure highlighting how you structured your learning, overcame a concrete technical hurdle, and what you delivered.
</details>

---

**Navigation:** [Previous: Behavioural & HR Basics](./behavioural-and-hr-basics.md) | [Interview Bank Index](./README.md) | [Root CS Fundamentals Index](../README.md)
