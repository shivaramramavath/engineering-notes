# Double-Submit Prevention with Idempotency Keys

1. **UI Guard (UX):** Transition form state `IDLE -> SUBMITTING` on click and disable the submit button.
2. **Protocol Guard (Correctness):** Generate **one UUID `idempotencyKey`** when the user initiates the action, attach `Idempotency-Key: <uuid>` on the initial `POST` **and** all automatic retries, and generate a fresh key only when the user starts a *new* distinct submission.
- **Backend Pair:** [Idempotency Keys End-to-End](../../consistency-and-concurrency/01-idempotency/00-idempotency-keys-end-to-end.md).
