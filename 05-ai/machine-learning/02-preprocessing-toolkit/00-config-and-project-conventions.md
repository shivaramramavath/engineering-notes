# 00 — Config & Project Conventions

> Centralize seeds, artifact paths, and column roles in immutable dataclasses so every split, preprocessor, and model run is reproducible and schema-driven.

| Metadata | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Prerequisites** | [Module 02 Index](./README.md) |
| **Time to Read** | 10 minutes |
| **Status** | Complete |
| **Version Baseline** | Python `3.14.0` |

---

## Table of Contents
1. [What & Why](#1-what--why)
2. [Core Concepts](#2-core-concepts)
3. [How It Works Internally](#3-how-it-works-internally)
4. [Interfaces & Abstractions (`ml_toolkit/config.py`)](#4-interfaces--abstractions-ml_toolkitconfigpy)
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
- **Definition:** A configuration module defines the single source of truth for random seeds, filesystem artifact paths, and semantic column roles (`numeric`, `categorical`, `text`, `datetime_col`, `target`, `group_col`).
- **Problem Statement:** Hardcoding column lists (`["age", "income"]`) and random seeds (`42`) across notebooks causes silent drift when a column is renamed, a seed is forgotten, or a feature is accidentally treated as both numeric and target.
- **Real-World Relevance:** Production ML pipelines separate *configuration* (what columns exist and where artifacts live) from *transformation logic* (how those columns are imputed, scaled, or encoded).

---

## 2. Core Concepts
- **Key Terms & Invariants:**
  - `DEFAULT_SEED = 42`: Standardizes stochastic operations (splitting, CV shuffling, model initialization).
  - `ColumnRoles`: Frozen dataclass declaring column names by semantic role using immutable `tuple[str, ...]` for collections and `str | None` for optional single columns.
  - `ProjectConfig`: Frozen dataclass binding `seed`, `artifact_dir`, and `roles` into one passable object.
- **Mental Model:** `ColumnRoles` is a **contract** between your raw DataFrame and `build_preprocessor()`. Instead of rewriting `ColumnTransformer` definitions per script, you declare roles once and let recipes consume them.

---

## 3. How It Works Internally
`ColumnRoles` and `ProjectConfig` use `@dataclass(frozen=True)` so instances cannot be mutated mid-pipeline, preventing accidental side effects between cross-validation folds.

```mermaid
flowchart LR
    A[Raw DataFrame] --> B[ColumnRoles]
    B --> C[validate_schema]
    B --> D[build_preprocessor]
    B --> E[split_train_val_test]
    F[ProjectConfig] --> B
    F --> G[Artifact Persistence]
```

---

## 4. Interfaces & Abstractions (`ml_toolkit/config.py`)
All reusable configuration primitives live in `ml_toolkit/config.py` and are imported across `data_io.py`, `splits.py`, `preprocess.py`, and downstream modules.

```python
# ml_toolkit/config.py
from __future__ import annotations

from dataclasses import dataclass, field
from pathlib import Path

DEFAULT_SEED = 42


@dataclass(frozen=True)
class ColumnRoles:
    numeric: tuple[str, ...] = ()
    categorical: tuple[str, ...] = ()
    text: str | None = None
    datetime_col: str | None = None
    target: str = "target"
    group_col: str | None = None


@dataclass(frozen=True)
class ProjectConfig:
    seed: int = DEFAULT_SEED
    artifact_dir: Path = Path("artifacts")
    roles: ColumnRoles = field(default_factory=ColumnRoles)
```

---

## 5. Minimal Verified Example
> **Setup:** Uses `ColumnRoles` and `ProjectConfig` from `ml_toolkit/config.py`, verified in `E:\Learning\ML-scratch\tests\test_toolkit.py`.

```python
from ml_toolkit import ColumnRoles, ProjectConfig

roles = ColumnRoles(numeric=("n1", "n2"), categorical=("c1",), text="txt", datetime_col="dt")
cfg = ProjectConfig(roles=roles)
print(cfg.seed, cfg.roles.numeric, cfg.roles.target)
```

**Observed Output (scratch-verified):**
```text
42 ('n1', 'n2') target
```

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| Using mutable `list` defaults in dataclasses | `list` is shared or mutated across runs | `ValueError` at class definition or cross-run mutation | Use `tuple[str, ...] = ()` and `field(default_factory=...)` |
| Including `target` inside `numeric` | Copy-pasting all numeric `df.columns` | Target leakage (perfect train score, crash at inference) | Explicitly exclude `roles.target` from `roles.numeric` |
| Passing `list[str]` instead of `tuple[str, ...]` | Habit from pandas indexing | Breaks hashability if `ColumnRoles` is used as cache key | Convert to `tuple(...)` when constructing `ColumnRoles` |
| Relative `artifact_dir` across working directories | Running scripts from different CWDs | Artifacts saved in unexpected folders | Resolve `Path(...).resolve()` at CLI/entrypoint boundary |

---

## 7. Best Practices
- Keep `ColumnRoles` strictly declarative—never store fitted statistics (means, medians, category lists) inside config objects.
- Always declare `group_col` and `datetime_col` in `ColumnRoles` up front so splitting logic cannot accidentally fall back to random `KFold`.
- Use `Path` objects rather than raw strings for cross-platform Windows/Linux path handling.

---

## 8. When to Use & Comparison

| Option | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **`@dataclass(frozen=True)` (`ProjectConfig`)** | Zero-dependency, typed, immutable Python configs | Complex YAML/CLI overrides with schema coercion | Lightweight & fast, but no built-in env-var parsing |
| **Pydantic `BaseModel`** | External API/YAML validation with runtime type coercion | Simple internal library contracts | Rich validation, adds external dependency |
| **Plain `dict`** | Quick ad-hoc scripts | Multi-stage ML pipelines | Zero IDE autocomplete or immutability guarantees |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Caching:** Because `ColumnRoles` and `ProjectConfig` are frozen and composed of hashable fields (`tuple`, `str`, `int`, `Path`), they can serve directly as deterministic cache keys for preprocessed feature caches in Redis.
- **Background Work:** Serialize `ProjectConfig` metadata alongside queued training jobs so workers reproduce identical splits and feature sets.
- **Telemetry:** Log `cfg.seed` and `roles` field counts with every experiment run so schema drift is immediately visible.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why does ColumnRoles use tuples instead of lists for numeric and categorical columns?</summary>

- **Concise Answer:** Tuples are immutable and hashable, whereas lists are mutable. Using tuples inside a `frozen=True` dataclass prevents accidental in-place edits (`roles.numeric.append(...)`) and avoids Python's mutable-default-argument error.
- **Go Deeper:** Hashability lets you use `ColumnRoles` as a dictionary key or in `@lru_cache`. When `ColumnTransformer` needs a list, `build_preprocessor` converts `list(roles.numeric)` locally.
- **Common Trap:** Assuming `frozen=True` makes a `list` field immutable—`frozen=True` only prevents rebinding the attribute, not mutating a list inside it.
</details>

<details>
<summary>2. [Intermediate] How does separating ColumnRoles from build_preprocessor prevent data leakage?</summary>

- **Concise Answer:** `ColumnRoles` only names columns and their semantic types; it contains no data-derived statistics. The actual statistics (medians, means, vocabulary, category encodings) are computed only when `ColumnTransformer.fit()` runs on the training fold.
- **Go Deeper:** By keeping config purely symbolic, the same `ProjectConfig` can be passed safely into nested CV, holdout evaluation, and production inference without carrying training-set state.
- **Common Trap:** Putting precomputed `min`/`max` bounds or category lists into config files computed from the full dataset before splitting.
</details>

<details>
<summary>3. [Intermediate] What happens if you forget to set DEFAULT_SEED consistently across splitters and models?</summary>

- **Concise Answer:** Different runs will produce different train/validation splits and different random initializations, making metric comparisons across experiments invalid because you cannot tell if a gain came from a better model or an easier split.
- **Go Deeper:** Even with a fixed `DEFAULT_SEED`, hardware/BLAS parallelism can introduce minor floating-point non-determinism in some algorithms, so seed discipline is necessary but not always sufficient for bit-exact GPU reproducibility.
- **Common Trap:** Fixing the model's `random_state` while leaving `train_test_split` unseeded.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Define a ColumnRoles contract for a churn dataset</summary>

- **Task:** Given columns `["customer_id", "tenure_months", "monthly_charges", "contract_type", "signup_date", "churned"]`, construct a `ColumnRoles` instance that avoids leaking `customer_id` or `churned` as features.
- **Solution:**
```python
from ml_toolkit import ColumnRoles

roles = ColumnRoles(
    numeric=("tenure_months", "monthly_charges"),
    categorical=("contract_type",),
    datetime_col="signup_date",
    target="churned",
    group_col="customer_id",
)
```
</details>

---

## 12. Summary & Cheat Sheet
- `DEFAULT_SEED = 42` anchors reproducibility across splits, CV, and estimators.
- `ColumnRoles` declares `numeric`, `categorical`, `text`, `datetime_col`, `target`, and `group_col` as immutable fields.
- `ProjectConfig` bundles `seed`, `artifact_dir`, and `roles` into a single passable object.

---

## 13. Further Reading
- [Python `dataclasses` Documentation](https://docs.python.org/3/library/dataclasses.html)
- [scikit-learn Common Pitfalls & Reproducibility](https://scikit-learn.org/stable/common_pitfalls.html)

---

**Navigation:** [Prev: Module 02 Index](./README.md) | [Module Index](./README.md) | [Next: 01 — Loading & Validating Data](./01-loading-and-validating-data.md)
