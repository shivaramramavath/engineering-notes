# System Design Track Decisions (`SD_DECISIONS.md`)

| ID | Decision | Rationale | Alternative Considered |
| :--- | :--- | :--- | :--- |
| SD-ADR-001 | Use `09-system-design/` as the top-level folder instead of `07-system-design/`. | `07-cs-fundamentals/` and `08-solid-design-patterns/` already occupy `07` and `08`. | Renumbering existing tracks. |
| SD-ADR-002 | Verify all capacity formulas, Zipf cache hit rates, request coalescing, queue growth/load shedding, retry storms with jitter, circuit breakers, token-vs-leaky bucket, Bloom filter, HyperLogLog, and consistent hashing via Python scripts in `E:\Learning\SD-scratch\`. | Produces exact, reproducible numerical tables without fabricating numbers. | Hand-computing estimates without script verification. |
| SD-ADR-003 | Label all simulation tables `"simulation, illustrative"` and strictly separate `DOCUMENTED` / `INFERRED` / `OUR DESIGN` in every real-world case study. | Enforces source discipline and avoids presenting deductions as company facts. | Mixing documented facts and guesses in prose. |
