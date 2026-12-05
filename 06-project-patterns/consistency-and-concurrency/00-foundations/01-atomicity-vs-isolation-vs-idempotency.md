# Atomicity vs Isolation vs Idempotency

- **Atomicity:** All steps in a unit succeed or none do (e.g. `BEGIN; debit; credit; COMMIT;`).
- **Isolation:** Concurrent transactions do not corrupt each other's intermediate view (`READ COMMITTED` vs `SERIALIZABLE`).
- **Idempotency:** Executing the **same** logical request $N$ times produces the same final state as executing it once (RFC 9110; `Idempotency-Key`).
- **Key insight:** An atomic `SERIALIZABLE` transaction still creates **2 orders** if the client retries a `POST /orders` without an `Idempotency-Key`!
