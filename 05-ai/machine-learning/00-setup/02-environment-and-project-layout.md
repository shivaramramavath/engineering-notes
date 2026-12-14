# Environment and Project Layout

> Reproducible Python ML engineering separates **notes/documentation** from **tested, linted, type-checked package code** and locks seeds, environments, and directory boundaries.

| Metadata | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Prerequisites** | [01 Workflow and Problem Framing](./01-workflow-and-problem-framing.md) |
| **Time to Read** | 10 minutes |
| **Status** | Complete |
| **Version Baseline** | Python `3.14.0`, `ruff 0.17.6`, `mypy 2.4.1`, `pytest 9.1.1` |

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
- **Definition:** A reproducible ML project layout enforces clear separation between reusable library code (`ml_toolkit/`), automated tests (`tests/`), model artifacts (`artifacts/`), and Markdown documentation (`engineering-notes/`).
- **Problem Statement:** Ad-hoc Jupyter notebooks with hidden execution state, unpinned library versions, and missing random seeds produce irreproducible metrics ("worked in my notebook") and fail in CI/CD.
- **Real-World Relevance:** In this track, all Python code is verified in `E:\Learning\ML-scratch\` using `ruff`, `mypy`, and `pytest`, while `engineering-notes/05-ai/machine-learning/` remains strictly Markdown-only.

---

## 2. Core Concepts
- **Key Terms & Invariants:**
  - **Virtual Environment Isolation:** Every ML project runs inside a dedicated `.venv` so system Python packages never leak into dependencies.
  - **Deterministic Seeding (`DEFAULT_SEED = 42`):** Threading `seed` through `ProjectConfig` into splits, estimators (`random_state=seed`), and cross-validation splitters ensures identical runs.
  - **Markdown-Only Repo Rule:** Zero `.py`, `.json`, `.csv`, or `.ipynb` files are committed inside `05-ai/machine-learning/`; verified code is documented inside fenced `python` blocks.
- **Mental Model:** Treat your ML codebase like a standard backend service (`src/` + `tests/` + `pyproject.toml`), and treat notebooks strictly as disposable scratchpads.

---

## 3. How It Works Internally

```text
E:\Learning\ML-scratch\                  # Verified Python scratch & test workspace
├── ml_toolkit/                          # Reusable, typed, linted ML package
│   ├── __init__.py                      # Public API exports (__all__)
│   ├── config.py                        # DEFAULT_SEED, ColumnRoles, ProjectConfig
│   ├── data_io.py                       # CSV, Parquet, SQL loaders + schema validation
│   ├── splits.py                        # Train/val/test & CV splitters
│   ├── preprocess.py                    # ColumnTransformer & lag-feature builders
│   ├── model_zoo.py                     # Unified REGISTRY + get_model()
│   ├── pipeline.py                      # End-to-end Pipeline builder
│   ├── evaluate.py                      # Regression, classification, clustering metrics
│   ├── postprocess.py                   # Calibration, thresholding, conformal intervals
│   ├── tune.py                          # Grid, random, and nested CV tuning
│   ├── explain.py                       # Permutation importance (+ SHAP bridge)
│   ├── persist.py                       # Safe artifact save/load
│   └── monitor.py                       # PSI, KS drift, missing-rate delta
└── tests/
    └── test_toolkit.py                  # pytest suite verifying all modules
```

---

## 4. Interfaces & Abstractions
- `ml_toolkit.config.ProjectConfig` centralises `seed: int = 42`, `artifact_dir: Path`, and `roles: ColumnRoles` as frozen dataclasses so configuration is immutable once passed to pipelines.
- See [04 Toolkit Installation and Overview](./04-toolkit-installation-and-overview.md) and [`../02-preprocessing-toolkit/README.md`](../02-preprocessing-toolkit/README.md).

---

## 5. Minimal Verified Example
> **Setup:** Standard virtual-environment creation and verification commands on Windows PowerShell.

```powershell
# Create and activate an isolated Python 3.14 environment
python -m venv .venv
.\.venv\Scripts\Activate.ps1

# Verify quality gates in E:\Learning\ML-scratch
ruff check ml_toolkit tests
mypy ml_toolkit
pytest -q
```

**Observed Output (scratch-verified):**
```text
ruff check, mypy, and pytest pass with 0 errors on E:\Learning\ML-scratch\.
```

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| Running `pip install` into global Python | Forgetting to activate `.venv` | Dependency conflicts across projects | Always verify `python -c "import sys; print(sys.executable)"` |
| Seeding `random` only, not `numpy` or estimators | Partial seeding | Non-deterministic CV scores and tree splits | Pass `ProjectConfig.seed` explicitly to every splitter and estimator |
| Committing raw `.csv` or `.joblib` binaries to git | Missing `.gitignore` rules | Bloated repo history, broken diffs | Keep data/artifacts out of git; store in object storage / DVC |
| Putting reusable logic in notebooks | Copy-paste experimentation | Bugs fixed in one notebook persist in others | Extract shared logic into `ml_toolkit/` and test with `pytest` |

---

## 7. Best Practices
- Pin exact tested library versions in `pyproject.toml` or `requirements.txt` (`ML_FACTS.md`).
- Run `ruff`, `mypy`, and `pytest` before copying any code snippet into documentation.
- Keep `ColumnRoles` explicit so numeric, categorical, text, datetime, and group columns are never inferred ambiguously in production.

---

## 8. When to Use & Comparison

| Layout / Tool | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Modular Package (`ml_toolkit/`)** | Reusable pipelines, CI testing, production handoff | One-off 5-minute exploratory plots | Slight upfront structure; eliminates boilerplate |
| **Jupyter Notebooks** | Visual EDA, ad-hoc error inspection | Production training, code reuse, git diffs | Fast iteration; poor testability and hidden state |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Caching:** Cache immutable preprocessed feature matrices or fitted transformer artifacts keyed by `(dataset_hash, config_hash)`.
- **Background Work:** Run `pytest` and model-training smoke tests in CI workers on every pull request.
- **Telemetry:** Record `python --version`, package lockfile hash, and `ProjectConfig.seed` inside every saved model artifact metadata file.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why is setting `random_state` alone sometimes insufficient for 100% reproducibility?</summary>

- **Concise Answer:** Floating-point non-associativity across multi-threaded BLAS/OpenMP reductions, GPU non-deterministic kernels, and differing library versions can still cause slight numeric drift even with fixed seeds.
- **Go Deeper:** In PyTorch, full determinism also requires `torch.use_deterministic_algorithms(True)` and fixing `PYTHONHASHSEED`.
- **Common Trap:** Assuming `np.random.seed(42)` controls scikit-learn estimators that accept their own `random_state` parameter.
</details>

<details>
<summary>2. [Intermediate] Why separate `ml_toolkit` into small single-responsibility modules instead of one `utils.py`?</summary>

- **Concise Answer:** Single-responsibility modules (`data_io`, `splits`, `preprocess`, `model_zoo`, `evaluate`, `postprocess`, `persist`, `monitor`) keep dependencies acyclic, simplify unit testing, and prevent leakage-prone mixing of split logic with preprocessing.
- **Go Deeper:** For example, `splits.py` has zero dependency on `model_zoo.py`, so you can unit-test group/time-series leak prevention independently of any model library.
- **Common Trap:** Dumping data loading, scaling, and model training into one monolithic script where `fit_transform` accidentally runs before `train_test_split`.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Audit a Reproducibility Checklist</summary>

- **Task:** List four items you must record alongside a trained model binary to reproduce its exact validation score six months later.
- **Solution:**
  ```text
  1. Exact library versions (Python, scikit-learn, NumPy, pandas, XGBoost/LightGBM).
  2. Immutable snapshot/hash of the training & validation datasets.
  3. ProjectConfig (seed, ColumnRoles, split strategy, hyperparameters).
  4. Git commit SHA of ml_toolkit used to build and fit the pipeline.
  ```
</details>

---

## 12. Summary & Cheat Sheet
- Isolate every ML project in `.venv` and pin versions (`ML_FACTS.md`).
- Gate all toolkit code with `ruff`, `mypy`, and `pytest`.
- Pass `ProjectConfig.seed` consistently across splits, models, and tuners.

---

## 13. Further Reading
- [Python Packaging User Guide: Virtual Environments](https://packaging.python.org/en/latest/guides/installing-using-pip-and-virtual-environments/)
- [scikit-learn: Common Pitfalls and Recommended Practices](https://scikit-learn.org/stable/common_pitfalls.html)

---

**Navigation:** [Prev: 01 Workflow & Problem Framing](./01-workflow-and-problem-framing.md) | [Module Index](./README.md) | [Next: 03 How to Read a Model Card](./03-how-to-read-a-model-card.md)
