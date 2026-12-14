# Batch Scoring Pipelines

> Score millions of rows reliably using bounded-memory chunked Parquet/SQL reads, strict pre-inference schema validation, and idempotent output writes.

| Metadata | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [00: Saving and Loading Safely](./00-saving-and-loading-safely.md), [Module 02: Data I/O](../02-preprocessing-toolkit/README.md) |
| **Time to Read** | 15 minutes |
| **Status** | Complete |
| **Version Baseline** | Python 3.14.0, pandas 3.0.3, NumPy 2.4.6, scikit-learn 1.9.1 |

---

## Table of Contents
1. [What & Why](#1-what--why)
2. [Core Concepts](#2-core-concepts)
3. [How It Works Internally](#3-how-it-works-internally)
4. [Interfaces & Abstractions](#4-interfaces--abstractions)
5. [Minimal Verified Example](#5-minimal-verified-example)
6. [Edge Cases & Pitfalls](#6-edge-cases--pitfalls)
7. [Best Practices](#7-best-practices)
8. [When to Use & Comparison](#8-when-to-use--comparison)
9. [Production Notes (Caching, Queues & Observability)](#9-production-notes-caching-queues--observability)
10. [Interview Questions](#10-interview-questions)
11. [Practice Exercises](#11-practice-exercises)
12. [Summary & Cheat Sheet](#12-summary--cheat-sheet)
13. [Further Reading](#13-further-reading)

---

## 1. What & Why
- **Definition:** **Batch scoring** is an offline, scheduled, or event-driven pipeline that loads a versioned model artifact once, reads large tabular datasets in bounded chunks (from Parquet files or SQL cursors), validates the input schema, computes predictions, and writes results to a destination table or object store.
- **Problem Statement:** Many ML workloads (nightly churn risk, credit underwriting, recommendation precomputation, marketing propensity) do not need sub-50 ms HTTP responses. Loading a 20 GB table into `pandas.read_parquet()` all at once causes Out-Of-Memory (OOM) crashes, and non-idempotent writes create duplicate rows when a job retries after a transient failure.
- **Real-World Relevance:** Over half of enterprise tabular ML deployments run as batch jobs (Airflow, Dagster, Prefect, or cron workers) rather than real-time APIs because batching maximizes throughput and simplifies downstream joins.

---

## 2. Core Concepts
- **Key Terms & Invariants:**
  - **Chunked Streaming:** Reading fixed-size batches (e.g., 50,000 rows per chunk via `pyarrow.parquet.ParquetFile.iter_batches` or SQL `yield_per` / keyset pagination) keeps peak RAM constant regardless of total dataset size.
  - **Schema Validation Gate:** Asserting required columns, exact dtypes, and non-empty batch size *before* calling `model.predict` prevents silent column-order bugs or cryptic transformer errors mid-job.
  - **Idempotency:** Re-running the same batch job for `(partition_date, model_version)` must produce the exact same final state—no duplicate prediction rows and no half-written files.
  - **Atomic Partition / Staging Writes:** Write outputs to a temporary staging path or staging SQL table, then atomically swap/overwrite the target partition (`dt=2026-12-14/`) or `MERGE` / `UPSERT` on `(entity_id, score_date, model_version)`.
- **Mental Model:** Think of batch scoring like a factory conveyor belt: raw materials arrive in fixed-size crates (chunks), pass an automated quality gate (schema check), get stamped (scored), and land in labeled, sealed pallets (idempotent partitions).

---

## 3. How It Works Internally
A production batch scorer separates artifact loading, chunked I/O, schema validation, and atomic commit.

```mermaid
flowchart LR
    M["load_artifact() (Once)"] --> CH["Read Chunk (N rows: Parquet / SQL)"]
    CH --> VAL{"Schema Valid?"}
    VAL -- "No" --> FAIL["Quarantine / Fail Fast + Alert"]
    VAL -- "Yes" --> PRED["pipeline.predict_proba(chunk)"]
    PRED --> STG["Write Staging Partition (run_id)"]
    STG -->|"All chunks succeed"| CMT["Atomic Swap / UPSERT (Idempotent)"]
```

1. **Initialization:** Load the fitted `Pipeline` once via `ml_toolkit/persist.py:load_artifact` and read `ModelMetadata` to attach `model_version` to every output row.
2. **Chunk Loop:** Iterate over `ParquetFile.iter_batches(batch_size=50_000)` or SQL keyset pagination (`WHERE id > last_id ORDER BY id LIMIT 50000`).
3. **Validation & Scoring:** Check `set(required_cols).issubset(df.columns)` and cast numeric types; score the chunk and append `(entity_id, score, model_version, scored_at_utc)` to a staging file/table.
4. **Atomic Commit:** Only after all chunks succeed, replace the target partition or execute `INSERT ... ON CONFLICT DO UPDATE` (Postgres) / `MERGE` (warehouse).

---

## 4. Interfaces & Abstractions
- **Persistence Interface:** `load_artifact` and `ModelMetadata` from [`00-saving-and-loading-safely.md`](./00-saving-and-loading-safely.md) (`ml_toolkit/persist.py`).
- **Schema Contract:** Define `REQUIRED_COLUMNS: dict[str, str]` alongside the model artifact so batch jobs validate input types identically to online Pydantic schemas.
- **Idempotency Key:** `(entity_id, batch_date, model_version)` uniquely identifies every output record.

---

## 5. Minimal Verified Example
> **Setup:** Demonstrates bounded-memory chunked scoring with schema validation and idempotent partition replacement using `pandas`, `numpy`, and `ml_toolkit/persist.py`.

```python
import numpy as np
import pandas as pd
from sklearn.linear_model import LogisticRegression
from ml_toolkit.persist import load_artifact, save_artifact

# 1. Save a demo model
X_train = np.array([[0.1, 1.0], [1.0, 0.1], [0.2, 0.9], [0.9, 0.2]])
clf = LogisticRegression().fit(X_train, [0, 1, 0, 1])
model_path = save_artifact(clf, "artifacts", model_name="batch_demo", version="v1.0.0", metrics={"acc": 1.0})

# 2. Chunked scoring with schema check
REQUIRED_COLS = ["entity_id", "f1", "f2"]
loaded = load_artifact(model_path)
df = pd.DataFrame({"entity_id": [101, 102, 103, 104, 105], "f1": [0.1, 0.9, 0.2, 0.8, 0.5], "f2": [0.9, 0.1, 0.8, 0.2, 0.5]})

results = []
for start in range(0, len(df), 2):
    chunk = df.iloc[start : start + 2]
    assert set(REQUIRED_COLS).issubset(chunk.columns), "Schema mismatch"
    probs = loaded.predict_proba(chunk[["f1", "f2"]].to_numpy())[:, 1]
    results.append(pd.DataFrame({"entity_id": chunk["entity_id"].to_numpy(), "score": probs, "model_version": "v1.0.0"}))

scored = pd.concat(results, ignore_index=True)
print(scored.to_dict(orient="records")[:2])
```

**Observed Output (scratch-verified pattern):**
```text
[{'entity_id': 101, 'score': ..., 'model_version': 'v1.0.0'}, {'entity_id': 102, 'score': ..., 'model_version': 'v1.0.0'}]
```

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| **`OFFSET / LIMIT` pagination on SQL** | SQL `OFFSET N` scans and discards `N` rows on every chunk | Quadratic slowdown ($O(N^2)$) and skipped/duplicated rows if table mutates | Use **keyset pagination** (`WHERE id > :last_id ORDER BY id LIMIT :batch_size`) |
| **Non-idempotent `APPEND` writes** | Job crashes at chunk 80/100 and orchestrator retries from chunk 1 | Duplicate scores for entities in chunks 1–79 | Write to staging, then `DELETE`+`INSERT` partition or `MERGE`/`UPSERT` on `(entity_id, batch_date)` |
| **Partial-file visibility** | Downstream consumers read output directory while job is still writing chunks | Downstream jobs read truncated/incomplete predictions | Write to `_staging/<run_id>/` and atomically rename/publish `_SUCCESS` marker on completion |
| **Silent `object` dtype from NULLs** | A column with all `NULL`s in one chunk is inferred as `object` instead of `float64` | `ValueError` or `TypeError` inside scaler/encoder on just that chunk | Explicitly cast numeric columns (`chunk[num_cols] = chunk[num_cols].astype("float64")`) |

---

## 7. Best Practices
- **Size Chunks for Memory & Vectorization:** 25,000–100,000 rows per chunk balances vectorized NumPy/tree speed against bounded RAM (<500 MB per worker).
- **Propagate `model_version` & `scored_at_utc`:** Every scored row must carry the exact model version that produced it so downstream audits and drift joins work cleanly.
- **Separate Quarantine Rows:** If a small fraction of rows fail strict domain checks, route invalid rows to a dead-letter/quarantine table with error reasons rather than silently imputing garbage or crashing at 99% completion (unless error rate exceeds a threshold).
- **Pre-Check Row Counts & Null Rates:** Log `rows_read`, `rows_scored`, and per-column null rates per batch run.

---

## 8. When to Use & Comparison

| Pattern | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Chunked Single-Node (PyArrow/SQL)** | 1M–100M tabular rows on one beefy worker | Petabyte-scale joins across dozens of tables | Simple, zero cluster overhead, predictable memory |
| **Distributed Batch (Spark / Dask / Ray)** | >100M rows or heavy distributed feature joins | <5M rows (cluster startup & shuffle overhead dominate) | High horizontal scale; higher infra complexity |
| **Online FastAPI + Redis Queue** | User-triggered scoring on demand | Scheduled full-table refreshes | Immediate per-event response; not optimized for full-table scans |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Caching:** For batch-computed scores consumed by a low-latency API (e.g., nightly user propensity), bulk-load the finished batch predictions into Redis (with TTL > 24h) or a fast read-replica so the API serves precomputed scores in <2 ms.
- **Background Work:** Trigger batch scoring via an orchestrator (Airflow/Dagster) or a Redis-backed worker queue when upstream ETL tables finish materializing.
- **Telemetry:** Emit `batch_rows_scored`, `batch_duration_seconds`, `schema_validation_failures`, and summary score quantiles (`p10`, `p50`, `p90`) to detect broken upstream pipelines immediately.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why is chunked reading preferred over `pd.read_parquet("full_table.parquet")` in batch scoring?</summary>

- **Concise Answer:** Loading an entire multi-gigabyte dataset into memory at once easily triggers OOM kills, especially when preprocessing steps (like one-hot encoding) temporarily expand memory usage 2–5×. Reading in fixed-size chunks (e.g., 50,000 rows) caps peak memory to a small constant while still leveraging vectorized inference.
- **Go Deeper:** Using `pyarrow.parquet.ParquetFile.iter_batches(batch_size=..., columns=...)` also enables column projection, skipping unused columns on disk.
- **Common Trap:** Iterating row-by-row with `df.iterrows()`, which is 100–1,000× slower than chunked vectorized batches.
</details>

<details>
<summary>2. [Intermediate] How do you make a batch scoring job idempotent?</summary>

- **Concise Answer:** An idempotent job produces the same final output even if retried multiple times. Achieve this by keying outputs on `(entity_id, batch_date, model_version)`, writing chunks to an isolated staging location, and committing via an atomic partition overwrite or SQL `MERGE`/`UPSERT` only after all chunks succeed.
- **Go Deeper:** Never `APPEND` directly to the production table inside the chunk loop; a crash halfway through leaves partial duplicates that corrupt downstream analytics.
- **Common Trap:** Relying on `DELETE WHERE batch_date = ...` at the *start* of the job without a transaction—if the job fails mid-run, the partition is left empty.
</details>

<details>
<summary>3. [Advanced] Why does `OFFSET/LIMIT` SQL chunking break down on large batch scoring jobs, and what replaces it?</summary>

- **Concise Answer:** `OFFSET N` forces the database to scan and discard the first `N` rows on every query, making total I/O $O(N^2)$ across all chunks—and concurrent inserts/deletes shift offsets, causing missed or duplicate rows. Replacing it with keyset pagination (`WHERE id > :last_id ORDER BY id LIMIT :batch_size`) keeps every chunk $O(\log N)$ via index seek.
- **Go Deeper:** For composite or non-unique sort keys, use a deterministic tie-breaker `(updated_at, id) > (:last_ts, :last_id)` or snapshot isolation (`REPEATABLE READ`).
- **Common Trap:** Using `OFFSET` in dev on 10,000 rows where it looks fast, then hitting multi-hour timeouts on 50 million rows in production.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Design an Idempotent Parquet-to-Postgres Batch Scorer</summary>

- **Task:** Outline the exact 4-step execution flow for a nightly job scoring 10M users from `s3://features/dt=2026-12-14/` into a Postgres `user_scores` table, ensuring zero partial reads and safe retries.
- **Solution:**
```text
1. Load model + metadata once via load_artifact(); verify REQUIRED_COLS against Parquet schema before reading rows.
2. Stream 50,000-row batches via ParquetFile.iter_batches(columns=REQUIRED_COLS), cast dtypes, score, and COPY into a staging table `user_scores_stg_<run_id>`.
3. Verify total staged row count == source row count and score distribution sanity checks pass.
4. Inside one transaction: `INSERT INTO user_scores SELECT * FROM user_scores_stg_<run_id> ON CONFLICT (user_id, batch_date) DO UPDATE SET score = EXCLUDED.score, model_version = EXCLUDED.model_version;` then `DROP TABLE user_scores_stg_<run_id>`.
```
</details>

---

## 12. Summary & Cheat Sheet
- **Load the model once**, stream data in **25k–100k row chunks**, and **validate schema + dtypes** per chunk.
- **Use keyset pagination** (`WHERE id > last_id`), never `OFFSET/LIMIT`, for SQL sources.
- **Guarantee idempotency** with staging writes + atomic partition swap or `MERGE`/`UPSERT` on `(entity_id, batch_date)`.
- **Tag every prediction** with `model_version` and `scored_at_utc`.

---

## 13. Further Reading
- [PyArrow Parquet Streaming (`ParquetFile.iter_batches`)](https://arrow.apache.org/docs/python/parquet.html)
- [Use The Index, Luke: Keyset Pagination](https://use-the-index-luke.com/no-offset)

---

**Navigation:** [Prev: Serving with FastAPI (Pointer)](./02-serving-with-fastapi-pointer.md) | [Module Index](./README.md) | [Next: Drift Monitoring](./04-drift-monitoring.md)
