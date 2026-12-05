# Anti-Pattern: Locks Held Across Network Calls

- **Symptom:** `BEGIN; SELECT ... FOR UPDATE; CALL stripe.charge(); COMMIT;`.
- **Failure:** Slow HTTP stalls DB connection pool and holds row locks for seconds.
- **Fix:** Reserve/record `PENDING` in short TX → call Stripe outside TX → finalize in short TX.
