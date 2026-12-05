# Compensation and Undo

- A **compensation** is a new forward business action (e.g., `issueRefund`, `releaseInventory`), not a database rollback.
- Every compensating action **must be idempotent** (safe to retry if the orchestrator crashes mid-compensation) and **retriable** (never fail permanently without alerting/DLQ).
