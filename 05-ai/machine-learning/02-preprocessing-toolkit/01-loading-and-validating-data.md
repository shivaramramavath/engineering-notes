# 01 — Loading & Validating Data

> Load tabular datasets cleanly from CSV, Parquet, or SQLite and enforce fail-fast schema contracts before any splitting or modeling begins.

| Metadata | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Prerequisites** | [00 — Config & Project Conventions](./00-config-and-project-conventions.md) |
| **Time to Read** | 12 minutes |
| **Status** | Complete |
| **Version Baseline** | Python `3.14.0`, pandas `3.0.3` |

---

## Table of Contents
1. [What & Why](#1-what--why)
2. [Core Concepts](#2-core-concepts)
3. [How It Works Internally](#3-how-it-works-internally)
4. [Interfaces & Abstractions (`ml_toolkit/data_io.py`)](#4-interfaces--abstractions-ml_toolkitdata_iopy)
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
- **Definition:** Data ingestion and schema validation wrap raw storage readers (`read_csv`, `read_parquet`, `read_sql_query`) with explicit structural checks (`validate_schema`) that verify required columns exist and the dataset is non-empty.
- **Problem Statement:** Silent upstream schema changes—a renamed column, an empty SQL query result, or a truncated CSV—often surface deep inside a `ColumnTransformer` with cryptic `KeyError` or shape-mismatch errors.
- **Real-World Relevance:** Production ML systems treat data loading as a **data contract boundary**: fail fast at ingestion with actionable error messages rather than corrupting downstream training or inference.

---

## 2. Core Concepts
- **Key Terms & Invariants:**
  - **CSV (`load_csv`):** Human-readable text format; slower to parse and loses strict dtypes (e.g., dates become `str`/`object`).
  - **Parquet (`load_parquet`):** Columnar binary format; preserves dtypes, compresses well, and supports fast column projection.
  - **SQLite (`load_sql`):** Context-managed SQL query execution (`with sqlite3.connect(db_path) as conn:`) so connections are always closed.
  - **Schema Validation (`validate_schema`):** Checks `required_cols` presence and non-empty invariant (`allow_empty=False` by default), returning the validated `pd.DataFrame` for fluent chaining.

---

## 3. How It Works Internally
`validate_schema` acts as a gatekeeper between raw I/O and `split_train_val_test()`.

```mermaid
flowchart LR
    A[CSV / Parquet / SQLite] --> B[load_csv / load_parquet / load_sql]
    B --> C{validate_schema}
    C -->|Missing cols or empty| D[Raise ValueError]
    C -->|Valid| E[Return DataFrame to Splits]
```

---

## 4. Interfaces & Abstractions (`ml_toolkit/data_io.py`)
All I/O and schema validation helpers live in `ml_toolkit/data_io.py`.

```python
# ml_toolkit/data_io.py
from __future__ import annotations

import sqlite3
from collections.abc import Iterable
from pathlib import Path

import pandas as pd


def load_csv(path: str | Path) -> pd.DataFrame:
    return pd.read_csv(path)


def load_parquet(path: str | Path) -> pd.DataFrame:
    return pd.read_parquet(path)


def load_sql(query: str, db_path: str | Path) -> pd.DataFrame:
    with sqlite3.connect(db_path) as conn:
        return pd.read_sql_query(query, conn)


def validate_schema(
    df: pd.DataFrame,
    required_cols: Iterable[str],
    *,
    allow_empty: bool = False,
) -> pd.DataFrame:
    missing = [c for c in required_cols if c not in df.columns]
    if missing:
        raise ValueError(f"Missing required columns: {missing}")
    if not allow_empty and df.empty:
        raise ValueError("DataFrame is empty")
    return df
```

---

## 5. Minimal Verified Example
> **Setup:** Uses `load_csv`, `load_sql`, and `validate_schema` from `ml_toolkit/data_io.py`, verified in `E:\Learning\ML-scratch\tests\test_toolkit.py`.

```python
from ml_toolkit import load_csv, validate_schema

df = validate_schema(load_csv("data.csv"), ["num", "cat", "target"])
print(len(df), list(df.columns))
```

**Observed Output (scratch-verified in `test_io_and_splits`):**
```text
10 ['num', 'cat', 'target']
```

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| Loading large CSVs without dtype control | `pd.read_csv` infers mixed types per chunk | `DtypeWarning` or `int` silently cast to `object` | Prefer Parquet for typed storage or pass `dtype=`/`parse_dates=` |
| Passing a single string to `required_cols` | `str` is an `Iterable[str]` | Checks for single-character column names (`'n'`, `'u'`, `'m'`) | Always pass a list or tuple: `["col"]` or `("col",)` |
| Forgetting to close SQL connections | Calling `sqlite3.connect` without `with` | File locks on Windows (`PermissionError`) | Use `with sqlite3.connect(db_path) as conn:` (handled in `load_sql`) |
| Allowing empty DataFrames through | Empty query or filtered export | Downstream `train_test_split` crashes with obscure shape error | Keep `allow_empty=False` (default) at ingestion |

---

## 7. Best Practices
- Validate immediately after loading (`validate_schema(load_csv(path), required)`), before any feature engineering or splitting.
- Store intermediate and production tabular datasets in **Parquet** rather than CSV to preserve numeric/datetime types and reduce disk I/O.
- Derive `required_cols` directly from `ColumnRoles` (`list(roles.numeric) + list(roles.categorical) + [roles.target]`) so schema checks never drift from preprocessing.

---

## 8. When to Use & Comparison

| Format / Loader | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **`load_csv`** | Small datasets, human inspection, universal export | >100 MB tables or strict datetime/categorical schemas | Simple & universal, but slow and typeless |
| **`load_parquet`** | Production ML tables, large datasets, typed columns | Manual editing in text editors/Excel | Fast columnar reads & preserved dtypes; binary format |
| **`load_sql`** | Relational joins, filtered extracts from local DBs | Analytical scans over millions of rows | Expressive filtering via SQL; row-oriented I/O |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Caching:** Cache expensive SQL extraction results as Parquet snapshots keyed by query hash + date partition.
- **Background Work:** Run heavy ingestion and schema validation in scheduled ETL workers before enqueueing model training jobs.
- **Telemetry:** Record row count, column count, and missing-column validation failures as structured metrics on every ingestion run.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why is Parquet generally preferred over CSV for ML pipelines?</summary>

- **Concise Answer:** Parquet is a columnar binary format that preserves exact column dtypes (ints, floats, datetimes, categories), compresses data much smaller than CSV, and allows reading only needed columns without scanning the entire file.
- **Go Deeper:** In CSV, `"00123"` (a zip code) can be parsed as integer `123`, losing leading zeros, and timestamps must be re-parsed on every load. Parquet eliminates this ambiguity.
- **Common Trap:** Assuming Parquet is always smaller for tiny (<1 KB) files where metadata overhead dominates.
</details>

<details>
<summary>2. [Intermediate] What subtle bug occurs if someone calls validate_schema(df, "target") instead of validate_schema(df, ["target"])?</summary>

- **Concise Answer:** Because `str` is an `Iterable[str]` in Python, iterating over `"target"` checks for columns `'t'`, `'a'`, `'r'`, `'g'`, `'e'`, `'t'` instead of `"target"`.
- **Go Deeper:** This is a classic Python typing pitfall when accepting `Iterable[str]`. In strict APIs, callers should pass `Sequence[str]`/`tuple`/`list`, or the validator can guard `isinstance(required_cols, str)`.
- **Common Trap:** Relying on type hints alone without checking runtime behavior when an untyped caller passes a bare string.
</details>

<details>
<summary>3. [Intermediate] Why should schema validation happen before train/test splitting?</summary>

- **Concise Answer:** Failing fast at ingestion prevents wasting compute on splitting or partial transformations and gives a clear error (`Missing required columns: [...]`) rather than a downstream crash inside `ColumnTransformer`.
- **Go Deeper:** At inference time, validating incoming request payloads against the same `ColumnRoles` contract prevents silent NaN propagation or misaligned feature columns.
- **Common Trap:** Checking schema only during training and skipping validation on batch or online inference inputs.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Chain loading and schema validation from ColumnRoles</summary>

- **Task:** Write a 4-line snippet using `ColumnRoles`, `load_csv`, and `validate_schema` to load `"churn.csv"` and verify all numeric, categorical, and target columns are present.
- **Solution:**
```python
from ml_toolkit import ColumnRoles, load_csv, validate_schema

roles = ColumnRoles(numeric=("tenure",), categorical=("plan",), target="churn")
required = [*roles.numeric, *roles.categorical, roles.target]
df = validate_schema(load_csv("churn.csv"), required)
```
</details>

---

## 12. Summary & Cheat Sheet
- `load_csv`, `load_parquet`, and `load_sql` standardize tabular ingestion.
- `validate_schema(df, required_cols, allow_empty=False)` enforces fail-fast column and non-empty checks.
- Always pass a collection (`list`/`tuple`) to `required_cols`, never a bare string.

---

## 13. Further Reading
- [pandas I/O Tools Documentation](https://pandas.pydata.org/docs/user_guide/io.html)
- [Apache Parquet Format Overview](https://parquet.apache.org/docs/)

---

**Navigation:** [Prev: 00 — Config & Project Conventions](./00-config-and-project-conventions.md) | [Module Index](./README.md) | [Next: 02 — Splitting Strategies](./02-splitting-strategies.md)
