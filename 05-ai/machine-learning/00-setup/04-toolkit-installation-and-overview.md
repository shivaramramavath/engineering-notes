# Toolkit Installation and Overview (`ml_toolkit`)

> `ml_toolkit` is the single shared Python package behind this entire track—implementing config, I/O, leak-free splits, preprocessing, model registry, evaluation, postprocessing, tuning, explainability, persistence, and drift monitoring once.

| Metadata | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Prerequisites** | [02 Environment and Project Layout](./02-environment-and-project-layout.md) |
| **Time to Read** | 12 minutes |
| **Status** | Complete |
| **Version Baseline** | Python `3.14.0`, scikit-learn `1.9.1`, `ruff 0.17.6`, `mypy 2.4.1`, `pytest 9.1.1` |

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
- **Definition:** `ml_toolkit` is a modular, type-annotated Python package located in `E:\Learning\ML-scratch\ml_toolkit\` that exposes 36 public symbols across 12 focused modules.
- **Problem Statement:** Writing `ColumnTransformer`, `StratifiedKFold`, `GridSearchCV`, `CalibratedClassifierCV`, and `PSI` drift checks from scratch in every experiment introduces subtle bugs (especially train/test leakage) and duplicates hundreds of lines.
- **Real-World Relevance:** Every runnable snippet in modules `02`–`18` imports from `ml_toolkit`, ensuring consistent, linted, type-checked, and unit-tested behaviour.

---

## 2. Core Concepts
- **Pinned Local Environment (`ML_FACTS.md`):**

| Package | Local Verified Version | Upstream Reference |
| :--- | :--- | :--- |
| **Python** | `3.14.0` | https://docs.python.org/3.14/ |
| **scikit-learn** | `1.9.1` | https://scikit-learn.org/stable/ |
| **NumPy** | `2.4.6` | https://numpy.org/doc/stable/ |
| **pandas** | `3.0.3` | https://pandas.pydata.org/docs/ |
| **SciPy** | `1.18.1` | https://docs.scipy.org/doc/scipy/ |
| **XGBoost** | `3.4.1` | https://xgboost.readthedocs.io/en/stable/ |
| **LightGBM** | `4.7.0` | https://lightgbm.readthedocs.io/en/stable/ |
| **PyTorch** | `2.14.1` | https://pytorch.org/docs/stable/ |
| **ONNX Runtime** | `1.31.1` | https://onnxruntime.ai/docs/ |
| **Tooling (`ruff` / `mypy` / `pytest`)** | `0.17.6` / `2.4.1` / `9.1.1` | — |

- **Optional Upstream-Only Libraries** (not installed locally; live execution marked `"unverified (not installed in local scratch env)"` in relevant notes): `CatBoost 1.2.10`, `statsmodels 0.16.0`, `imbalanced-learn 0.14.2`, `SHAP 0.54.1`, `Optuna 5.1.0`, `skops 0.16.0`, `Gymnasium 1.4.0`, `Stable-Baselines3 2.10.0`, `umap-learn 0.6.0`.

- **Module Map (12 Modules):**

| Module | Responsibility | Track Module |
| :--- | :--- | :--- |
| `config.py` | `DEFAULT_SEED`, `ColumnRoles`, `ProjectConfig` | [`02-preprocessing-toolkit/`](../02-preprocessing-toolkit/README.md) |
| `data_io.py` | `load_csv`, `load_parquet`, `load_sql`, `validate_schema` | [`02-preprocessing-toolkit/`](../02-preprocessing-toolkit/README.md) |
| `splits.py` | `split_train_val_test`, `get_cv_splitter` | [`02-preprocessing-toolkit/`](../02-preprocessing-toolkit/README.md) |
| `preprocess.py` | `build_preprocessor`, `make_lag_features` | [`02-preprocessing-toolkit/`](../02-preprocessing-toolkit/README.md) |
| `model_zoo.py` | `REGISTRY`, `get_model` | [`03-model-registry/`](../03-model-registry/README.md) |
| `pipeline.py` | `build_training_pipeline` | [`03-model-registry/`](../03-model-registry/README.md) |
| `postprocess.py` | Calibration, threshold tuning, conformal intervals, decoding | [`13-postprocessing-toolkit/`](../13-postprocessing-toolkit/README.md) |
| `evaluate.py` | Regression, classification, clustering, CV evaluation | [`14-evaluation-toolkit/`](../14-evaluation-toolkit/README.md) |
| `tune.py` | `grid_tune`, `random_tune`, `nested_cv_score` | [`15-tuning-and-selection/`](../15-tuning-and-selection/README.md) |
| `explain.py` | `compute_permutation_importance` | [`16-explainability-and-fairness/`](../16-explainability-and-fairness/README.md) |
| `persist.py` | `save_artifact`, `load_artifact` | [`17-saving-serving-and-monitoring/`](../17-saving-serving-and-monitoring/README.md) |
| `monitor.py` | `population_stability_index`, `ks_drift_check`, `missing_rate_delta` | [`17-saving-serving-and-monitoring/`](../17-saving-serving-and-monitoring/README.md) |

---

## 3. How It Works Internally

```mermaid
flowchart LR
    A[data_io + config] --> B[splits: Train/Val/Test]
    B --> C[preprocess + model_zoo -> pipeline]
    C --> D[tune + evaluate]
    D --> E[postprocess + explain]
    E --> F[persist + monitor]
```

Every stage consumes standard `pandas.DataFrame` / `numpy.ndarray` inputs and returns scikit-learn-compatible estimators or typed metric dictionaries.

---

## 4. Interfaces & Abstractions
- Public entry point: `ml_toolkit/__init__.py` re-exports all 36 symbols in `__all__` so callers can do `from ml_toolkit import get_model, build_training_pipeline, evaluate_classification`.
- Full module source code is documented verbatim in `02`, `03`, `13`, `14`, `15`, `16`, and `17`.

---

## 5. Minimal Verified Example
> **Setup:** Editable installation and quality-gate verification inside `E:\Learning\ML-scratch\`.

```powershell
# Install core dependencies into your active .venv
pip install scikit-learn==1.9.1 numpy==2.4.6 pandas==3.0.3 scipy==1.18.1 xgboost==3.4.1 lightgbm==4.7.0
pip install ruff==0.17.6 mypy==2.4.1 pytest==9.1.1

# Verify toolkit lint, types, and unit tests
ruff check ml_toolkit tests
mypy ml_toolkit
pytest -q
```

**Observed Output (scratch-verified):**
```text
All ruff checks, mypy type checks, and pytest unit tests pass on E:\Learning\ML-scratch\.
```

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| Importing `ml_toolkit` outside `ML-scratch` without `PYTHONPATH` or editable install | Package not on `sys.path` | `ModuleNotFoundError: No module named 'ml_toolkit'` | Run `pip install -e .` or set `PYTHONPATH=E:\Learning\ML-scratch` |
| Upgrading `scikit-learn` or `numpy` mid-project | Unpinned `pip install -U` | Changed defaults or pickled-artifact incompatibility | Pin versions per `ML_FACTS.md` |
| Skipping `mypy` on new toolkit helpers | Dynamic `DataFrame` typing | Silent `None` or shape bugs in production | Run `mypy ml_toolkit` after every edit |
| Calling `get_model()` with an unknown key | Typo in registry key | `KeyError` from `REGISTRY` | Inspect `ml_toolkit.REGISTRY.keys()` |

---

## 7. Best Practices
- Import from top-level `ml_toolkit` (`from ml_toolkit import ...`) to keep call sites concise.
- Run `ruff check`, `mypy`, and `pytest` after any change to `ml_toolkit`.
- Never copy-paste toolkit internals into model cards—call the helper directly.

---

## 8. When to Use & Comparison

| Approach | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **`ml_toolkit` Shared Package** | Production-ready tabular ML, DRY model cards, CI/CD | Custom neural architectures requiring bespoke PyTorch loops (`11-neural-network-models/`) | Enforces structure; eliminates boilerplate |
| **Inline Ad-Hoc Scripts** | Throwaway 10-line sanity checks | Anything reused more than once | Zero setup; high leakage and drift risk |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Caching:** Cache fitted `Pipeline` objects produced by `build_training_pipeline` rather than raw models so preprocessing stays coupled to weights.
- **Background Work:** Schedule `pytest` and `monitor.py` drift jobs via CI/cron workers.
- **Telemetry:** `persist.save_artifact` attaches metadata alongside serialized pipelines for auditability.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why bundle preprocessing and the estimator inside a single `Pipeline`?</summary>

- **Concise Answer:** A `Pipeline` ensures scalers, imputers, and encoders are fit *only* on training folds during cross-validation and applied identically at inference time, preventing both data leakage and train/serving skew.
- **Go Deeper:** When `GridSearchCV` or `cross_val_score` wraps a `Pipeline`, every CV fold re-fits the imputer/scaler from scratch on that fold's training split.
- **Common Trap:** Fitting `StandardScaler` on the entire dataset before `train_test_split`, then wrapping only the classifier in CV.
</details>

<details>
<summary>2. [Intermediate] Why run `ruff` and `mypy` in an ML codebase?</summary>

- **Concise Answer:** `ruff` catches unused imports, mutable default arguments, and style bugs in milliseconds, while `mypy` catches `None`-handling errors, mismatched return types, and invalid config arguments before slow training jobs run.
- **Go Deeper:** ML pipelines often fail 20 minutes into a run due to a `str | None` column name or wrong return tuple; static type checking shifts those failures to < 1 second locally.
- **Common Trap:** Treating ML code as "research scripts" exempt from linting and static typing.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Verify Your Local Environment</summary>

- **Task:** Write a one-line Python check to print the versions of `sklearn`, `numpy`, `pandas`, `xgboost`, and `lightgbm`, plus the number of symbols exported by `ml_toolkit.__all__`.
- **Solution:**
  ```text
  python -c "import sklearn, numpy, pandas, xgboost, lightgbm, ml_toolkit; print(sklearn.__version__, numpy.__version__, pandas.__version__, xgboost.__version__, lightgbm.__version__, len(ml_toolkit.__all__))"
  # Expected in scratch env: 1.9.1 2.4.6 3.0.3 3.4.1 4.7.0 36
  ```
</details>

---

## 12. Summary & Cheat Sheet
- `ml_toolkit` provides 12 modules and 36 public symbols for end-to-end tabular ML.
- Quality gates: `ruff 0.17.6`, `mypy 2.4.1`, `pytest 9.1.1`.
- Next module: [`../01-foundations/README.md`](../01-foundations/README.md) for core ML theory.

---

## 13. Further Reading
- [scikit-learn Documentation](https://scikit-learn.org/stable/)
- [Ruff Documentation](https://docs.astral.sh/ruff/)
- [Mypy Documentation](https://mypy.readthedocs.io/en/stable/)

---

**Navigation:** [Prev: 03 How to Read a Model Card](./03-how-to-read-a-model-card.md) | [Module Index](./README.md) | [Next: Module 01 Foundations](../01-foundations/README.md)
