# Constraints as the Source of Truth

> **Intent:** Enforce uniqueness, non-negativity, and referential integrity in the **database schema** rather than trusting application-level `if` checks.

## Essential Constraints
- **`UNIQUE` Indexes** (including functional/partial indexes like `UNIQUE (LOWER(email))` or `WHERE deleted_at IS NULL`): Prevent duplicates across all app instances, workers, and admin scripts.
- **`CHECK` Constraints** (`CHECK (balance >= 0)`): Guarantee a bug can never drive stock or wallet balance negative.
- **`FOREIGN KEY` Constraints**: Prevent orphaned child rows.
- **`NOT NULL` Constraints**: Eliminate unexpected null-handling branches.
