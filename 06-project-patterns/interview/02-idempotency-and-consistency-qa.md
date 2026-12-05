# Idempotency & Consistency Q&A

<details><summary>1. What HTTP status codes does the `Idempotency-Key` draft use for in-flight conflicts and payload mismatches?</summary>
`409 Conflict` when a request with the same key is still in flight; `422 Unprocessable Content` when the same key is reused with a different request payload.
</details>

<details><summary>2. Why is a Redis `SET NX PX` lock alone insufficient for strict storage correctness?</summary>
If a worker pauses (GC/network) longer than `PX`, another worker acquires the lock; when the first wakes up, it can overwrite storage unless storage checks a monotonic **fencing token**.
</details>
