# Reconciliation and Acceptable Loss

- Document the exact **RPO (acceptable data loss window)** and **lag SLA** for every write-behind pipeline.
- Pair counter write-behind with an optional nightly reconciliation query (e.g., `COUNT(*)` from canonical `likes` table) if exact long-term totals matter.
