# Adding a Model to the Registry

> Extend `REGISTRY` cleanly behind `ModelSpec`—and integrate optional third-party libraries like CatBoost or UMAP via lazy factories without breaking core dependencies.

| Metadata | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [00 — The Model Zoo Registry and Defaults](./00-the-model-zoo-registry-and-defaults.md) |
| **Time to Read** | 10 minutes |
| **Status** | Complete (optional-package examples marked unverified where not installed locally) |
| **Version Baseline** | Python `3.14.0`, scikit-learn `1.9.1`, `ruff 0.17.6`, `mypy 2.4.1`, `pytest 9.1.1` |

---

## Table of Contents
1. [What & Why](#1-what--why)
2. [Core Concepts](#2-core-concepts)
3. [How It Works Internally](#3-how-it-works-internally)
4. [Interfaces & Abstractions](#4-interfaces--abstractions)
5. [Pattern: Adding a Core vs. Optional Estimator](#5-pattern-adding-a-core-vs-optional-estimator)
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
- **Definition:** Extending the model registry means registering a new `ModelSpec(task, factory, defaults)` entry in `REGISTRY` so `get_model()` and `build_training_pipeline()` support the new estimator without changing any downstream training, tuning, or evaluation code.
- **Problem Statement:** Adding a top-level `from catboost import CatBoostClassifier` directly in `model_zoo.py` crashes the entire toolkit with `ModuleNotFoundError` in environments where `catboost` is not installed—breaking all 44 existing models.
- **Real-World Relevance:** Production ML platforms support optional model backends (CatBoost, UMAP, TabNet, custom in-house estimators) as pluggable adapters while keeping the base environment lean and fast.

---

## 2. Core Concepts

| Requirement | Why It Matters |
| :--- | :--- |
| **Valid `task` tag** | Must match an existing `task` (`regression`, `regression_nonneg`, `classification`, `clustering`, `dimred`, `dimred_no_transform`, `anomaly`) so `evaluate` and `pytest` know how to test it. |
| **Scikit-Learn Estimator API** | `factory(**merged)` must return an object implementing `.fit(X, y)` (or `.fit(X)`), `.get_params()`, and `.set_params()` so `Pipeline`, `cross_validate`, and `tune.py` work seamlessly. |
| **Lazy Factory for Optional Deps** | Instead of importing an optional package at module top-level, pass a small wrapper function that imports the class inside the call and raises a helpful `ImportError` if missing. |

---

## 3. How It Works Internally

```mermaid
flowchart TD
    A["get_model('catboost_classifier', iterations=200)"] --> B["Merge defaults + params"]
    B --> C["Call lazy factory: _catboost_classifier(**merged)"]
    C --> D{"import catboost succeeds?"}
    D -- Yes --> E["Return CatBoostClassifier(**merged)"]
    D -- No --> F["Raise ImportError: pip install catboost"]
```

Because `ModelSpec.factory` is typed as `Callable[..., Any]` rather than `type[BaseEstimator]`, `model_zoo.py` accepts **both** a class constructor (`Ridge`) and a factory function (`_catboost_classifier`) identically.

---

## 4. Interfaces & Abstractions
- **Registry Contract:** [00 — The Model Zoo Registry and Defaults](./00-the-model-zoo-registry-and-defaults.md) defines `ModelSpec(task: str, factory: Callable[..., Any], defaults: dict[str, Any])`.
- **Pipeline Contract:** `build_training_pipeline()` expects the returned estimator to be compatible with `sklearn.pipeline.Pipeline` (i.e., implement `fit` and the appropriate prediction/transformation method).
- **Verification Gate:** Every new entry must pass `ruff`, `mypy`, and the `pytest` registry smoke suite (`test_registry_100_percent_fit`).

---

## 5. Pattern: Adding a Core vs. Optional Estimator

### A. Core Estimator (already in `scikit-learn` / `xgboost` / `lightgbm`)
1. Import the estimator class at the top of `ml_toolkit/model_zoo.py`.
2. Add an entry to `REGISTRY` with deterministic defaults (`random_state=42` if supported, quiet verbosity, fast baseline `n_estimators`).
3. Run `ruff check`, `mypy`, and `pytest` in `E:\Learning\ML-scratch\`.

### B. Optional Dependency Adapter (e.g., CatBoost)
> **Note:** `catboost` (`1.2.10` upstream) is **not installed in the local scratch environment**; live execution of the CatBoost factory below is **unverified (not installed in local scratch env)**.

```python
# Conceptual extension for ml_toolkit/model_zoo.py (do not add top-level catboost import)
from typing import Any


def _catboost_classifier(**params: Any) -> Any:
    try:
        from catboost import CatBoostClassifier
    except ImportError as exc:
        raise ImportError(
            "catboost_classifier requires 'catboost'. Install with: pip install catboost"
        ) from exc
    return CatBoostClassifier(**params)


# Inside REGISTRY:
# "catboost_classifier": ModelSpec(
#     "classification",
#     _catboost_classifier,
#     {"iterations": 100, "random_seed": 42, "verbose": 0},
# ),
```

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| Top-level `import` of optional package | `model_zoo.py` executes all top-level imports when imported | `ModuleNotFoundError` breaks all 44 core models | Wrap the import inside a lazy factory function. |
| Wrong seed parameter name | CatBoost uses `random_seed` (or `random_state` alias), LightGBM uses `random_state`, PyTorch uses `torch.manual_seed` | `TypeError: __init__() got an unexpected keyword argument` | Verify parameter names via `est.get_params()` before setting `spec.defaults`. |
| Estimator lacks `get_params()` / `set_params()` | Custom class doesn't inherit `sklearn.base.BaseEstimator` | `GridSearchCV` / `RandomizedSearchCV` / `clone()` fails | Inherit `(BaseEstimator, ClassifierMixin)` or `(BaseEstimator, RegressorMixin)`. |
| Unbounded verbosity in C++/Rust backends | Libraries like CatBoost write `learn/` training logs or files to disk | Cluttered CI logs and unexpected `catboost_info/` directory | Set `"verbose": 0` and `"allow_writing_files": False` in `spec.defaults`. |

---

## 7. Best Practices
- **Use `snake_case` keys matching the family convention:** e.g., `<algo>_regressor` and `<algo>_classifier` when an algorithm has both tasks.
- **Keep `spec.defaults` focused on reproducibility and safety:** Always pin `random_state=42` (if supported) and suppress noisy stdout/file side effects.
- **Test in isolation and in `Pipeline`:** Ensure the new estimator works inside `build_training_pipeline(prep, "new_key")` with both dense and sparse `ColumnTransformer` outputs (or document sparse incompatibility).

---

## 8. When to Use & Comparison

| Approach | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Lazy factory in `REGISTRY`** | Optional pip packages (`catboost`, `umap-learn`) | Core `scikit-learn` classes already installed | Slight indirection, but zero impact on base installs. |
| **Direct class in `REGISTRY`** | Core dependencies (`sklearn`, `xgboost`, `lightgbm`) | Optional heavy dependencies (GPU/C++ packages) | Simplest and fastest to read; fails at import time if missing. |
| **Separate plugin entry-points** | Multi-repo enterprise ML platforms | Single-repo learning/production toolkits | High flexibility, unnecessary packaging complexity here. |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Dependency Pinning:** Any optional adapter added to `REGISTRY` should be declared under `[project.optional-dependencies]` in `pyproject.toml` (e.g., `pip install -e ".[catboost]"`).
- **CI Matrix:** Run core `pytest` without optional extras *and* a separate CI job with optional extras installed so lazy-import `ImportError` paths are both tested.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why is <code>ModelSpec.factory</code> typed as <code>Callable[..., Any]</code> instead of <code>type[BaseEstimator]</code>?</summary>

- **Concise Answer:** Typing `factory` as `Callable[..., Any]` allows both class constructors (`Ridge`) and wrapper functions (`_catboost_classifier`) to be stored uniformly in `REGISTRY`. It also accommodates third-party wrappers like `XGBClassifier` or `LGBMClassifier` cleanly under `mypy`.
- **Go Deeper:** In Python, a class is itself a `Callable`, so `Callable[..., Any]` is the minimal structural interface needed by `spec.factory(**merged)`.
- **Common Trap:** Restricting the type to `type[BaseEstimator]`, which blocks lazy-import factory functions.
</details>

<details>
<summary>2. [Intermediate] What steps must a custom Python estimator implement to work inside <code>build_training_pipeline()</code> and <code>GridSearchCV</code>?</summary>

- **Concise Answer:** It must implement `.fit(X, y)` (returning `self`), `.predict(X)` (or `.transform(X)` for transformers), plus `.get_params(deep=True)` and `.set_params(**params)`. Inheriting from `sklearn.base.BaseEstimator` and the appropriate mixin (`ClassifierMixin`, `RegressorMixin`, `TransformerMixin`) provides `get_params`/`set_params` and `score` automatically.
- **Go Deeper:** `sklearn.base.clone()` inspects `__init__` parameter names and calls `get_params(deep=False)`; storing modified parameters or `*args`/`**kwargs` in `__init__` breaks `clone()`.
- **Common Trap:** Using `**kwargs` in a custom `BaseEstimator.__init__`, which causes `RuntimeError` during `sklearn.base.clone()`.
</details>

<details>
<summary>3. [Advanced] How do you prevent a newly added optional model from breaking CI when the optional package isn't installed?</summary>

- **Concise Answer:** Keep the `import` inside a lazy factory function so importing `ml_toolkit.model_zoo` never triggers `ModuleNotFoundError`. In `pytest`, either skip tests for optional keys via `pytest.importorskip("catboost")` or explicitly assert that `get_model("catboost_classifier")` raises a clear `ImportError` when absent.
- **Go Deeper:** Separating `CORE_REGISTRY` and `OPTIONAL_REGISTRY` (or tagging `ModelSpec`) lets `test_registry_100_percent_fit` validate all core models unconditionally while testing optional ones conditionally.
- **Common Trap:** Putting `import catboost` at the top of `model_zoo.py` and wondering why unrelated unit tests fail on `import ml_toolkit`.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Design a Lazy Factory for UMAP</summary>

- **Task:** Write a lazy factory `_umap(**params)` and `ModelSpec` entry for `umap.UMAP` (`task="dimred"`, `n_components=2`, `random_state=42`) that raises an actionable `ImportError` if `umap-learn` is not installed. *(Note: `umap-learn` is not installed in the local scratch env—unverified for live execution.)*
- **Solution:**
```python
from typing import Any
from ml_toolkit.model_zoo import ModelSpec

def _umap(**params: Any) -> Any:
    try:
        from umap import UMAP
    except ImportError as exc:
        raise ImportError(
            "umap requires 'umap-learn'. Install with: pip install umap-learn"
        ) from exc
    return UMAP(**params)

spec = ModelSpec("dimred", _umap, {"n_components": 2, "random_state": 42})
```
</details>

---

## 12. Summary & Cheat Sheet
- **Add core model:** Import class → add `ModelSpec(task, Class, defaults)` to `REGISTRY` → run `ruff`, `mypy`, `pytest`.
- **Add optional model:** Wrap import in a lazy factory function → raise actionable `ImportError` → never import optional packages at module top level.
- **Verify API:** Confirm `fit`, `predict`/`transform`, `get_params`/`set_params`, and quiet/deterministic defaults.

---

## 13. Further Reading
- [scikit-learn Rolling Your Own Estimator](https://scikit-learn.org/stable/developers/develop.html)
- [CatBoost Python Package Docs](https://catboost.ai/docs/concepts/python-quickstart.html)
- [UMAP Documentation](https://umap-learn.readthedocs.io/en/latest/)

---

**Navigation:** [Prev: 00 — The Model Zoo Registry and Defaults](./00-the-model-zoo-registry-and-defaults.md) | [Module Index](./README.md) | [Next: 02 — Model Selection Guide and Algorithm Chooser](./02-model-selection-guide-and-algorithm-chooser.md)
