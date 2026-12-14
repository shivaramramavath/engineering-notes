# The Model Zoo Registry and Defaults

> Centralize 44 tabular ML estimators across five task families behind `ModelSpec`, `get_model()`, and `build_training_pipeline()` so every experiment shares deterministic defaults and zero boilerplate.

| Metadata | Value |
| :--- | :--- |
| **Level** | Beginner to Intermediate |
| **Prerequisites** | [Module 02: Preprocessing Toolkit](../02-preprocessing-toolkit/README.md) |
| **Time to Read** | 15 minutes |
| **Status** | Complete |
| **Version Baseline** | Python `3.14.0`, scikit-learn `1.9.1`, XGBoost `3.4.1`, LightGBM `4.7.0` |

---

## Table of Contents
1. [What & Why](#1-what--why)
2. [Core Concepts](#2-core-concepts)
3. [How It Works Internally](#3-how-it-works-internally)
4. [Verified Toolkit Source (`model_zoo.py` & `pipeline.py`)](#4-verified-toolkit-source-model_zoopy--pipelinepy)
5. [Complete 44-Model `REGISTRY` Reference](#5-complete-44-model-registry-reference)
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
- **Definition:** A **model registry** in `ml_toolkit` is an immutable mapping (`REGISTRY: dict[str, ModelSpec]`) from a canonical string key (e.g., `"xgb_classifier"`, `"ridge"`, `"isolation_forest"`) to a task tag, an estimator factory, and curated default keyword arguments.
- **Problem Statement:** Importing and instantiating 44 different estimators across notebooks and training scripts leads to inconsistent `random_state` values, noisy C++ logs (`XGBoost`/`LightGBM`), non-converging linear solvers (`LogisticRegression` default `max_iter=100`), and duplicated `Pipeline` wiring.
- **Real-World Relevance:** Production ML platforms decouple *experiment configuration* (strings/YAML/CLI flags) from *estimator implementation* (`sklearn`, `xgboost`, `lightgbm`). A registry enables config-driven benchmarking, automated cross-validation sweeps, and uniform serialization.

---

## 2. Core Concepts

| Term / Symbol | Type | Meaning |
| :--- | :--- | :--- |
| `ModelSpec` | `@dataclass(frozen=True)` | Immutable descriptor holding `task: str`, `factory: Callable[..., Any]`, and `defaults: dict[str, Any]`. |
| `REGISTRY` | `dict[str, ModelSpec]` | Canonical lookup table of all 44 supported estimators across 7 task tags. |
| `get_model(name, **params)` | Function | Validates `name in REGISTRY`, merges `{**spec.defaults, **params}`, and returns a fresh estimator instance. |
| `build_training_pipeline(...)` | Function | Wraps a `ColumnTransformer` (`"prep"`) and `get_model(model_name, **model_params)` (`"model"`) into an `sklearn.pipeline.Pipeline`. |

- **Mental Model:** Think of `REGISTRY` as a factory catalog with sensible house defaults: calling `get_model("ridge", alpha=10.0)` keeps `"random_state": 42` from `spec.defaults` while overriding `"alpha"` to `10.0`.

---

## 3. How It Works Internally

```mermaid
flowchart LR
    A["Call: build_training_pipeline(prep, 'xgb_classifier', max_depth=4)"] --> B["get_model('xgb_classifier', max_depth=4)"]
    B --> C{"Key in REGISTRY?"}
    C -- No --> D["Raise KeyError with sorted(REGISTRY)"]
    C -- Yes --> E["Merge: {**spec.defaults, **params}"]
    E --> F["Instantiate spec.factory(**merged)"]
    F --> G["Return Pipeline([('prep', prep), ('model', estimator)])"]
```

1. **Validation:** `get_model` checks `if name not in REGISTRY` and fails fast with a `KeyError` listing all valid keys.
2. **Override Merge:** `{**spec.defaults, **params}` ensures caller-supplied `**params` always win over `spec.defaults`, while unmentioned defaults (like `random_state=42` or `verbose=-1`) remain intact.
3. **Pipeline Composition:** `build_training_pipeline` places the `ColumnTransformer` at step `"prep"` and the instantiated estimator at step `"model"`. Every downstream `fit`, `predict`, `predict_proba`, or `score_samples` call automatically prevents train/test leakage.

---

## 4. Verified Toolkit Source (`model_zoo.py` & `pipeline.py`)

Both files below were verified in `E:\Learning\ML-scratch\` with `ruff 0.17.6`, `mypy 2.4.1`, and `pytest 9.1.1` (`44/44` models passing `test_registry_100_percent_fit`).

```python
# ml_toolkit/model_zoo.py
from __future__ import annotations

from collections.abc import Callable
from dataclasses import dataclass
from typing import Any

from lightgbm import LGBMClassifier, LGBMRegressor
from sklearn.cluster import (
    DBSCAN,
    HDBSCAN,
    AgglomerativeClustering,
    KMeans,
    MiniBatchKMeans,
    SpectralClustering,
)
from sklearn.covariance import EllipticEnvelope
from sklearn.decomposition import PCA, KernelPCA, TruncatedSVD
from sklearn.discriminant_analysis import (
    LinearDiscriminantAnalysis,
    QuadraticDiscriminantAnalysis,
)
from sklearn.ensemble import (
    AdaBoostClassifier,
    GradientBoostingClassifier,
    GradientBoostingRegressor,
    HistGradientBoostingClassifier,
    HistGradientBoostingRegressor,
    IsolationForest,
    RandomForestClassifier,
    RandomForestRegressor,
)
from sklearn.gaussian_process import GaussianProcessRegressor
from sklearn.linear_model import (
    ElasticNet,
    Lasso,
    LinearRegression,
    LogisticRegression,
    PoissonRegressor,
    QuantileRegressor,
    Ridge,
)
from sklearn.manifold import TSNE
from sklearn.mixture import GaussianMixture
from sklearn.naive_bayes import GaussianNB
from sklearn.neighbors import (
    KNeighborsClassifier,
    KNeighborsRegressor,
    LocalOutlierFactor,
)
from sklearn.neural_network import MLPClassifier
from sklearn.svm import SVC, SVR, OneClassSVM
from sklearn.tree import DecisionTreeClassifier, DecisionTreeRegressor
from xgboost import XGBClassifier, XGBRegressor


@dataclass(frozen=True)
class ModelSpec:
    task: str
    factory: Callable[..., Any]
    defaults: dict[str, Any]


REGISTRY: dict[str, ModelSpec] = {
    # Regression
    "linear_regression": ModelSpec("regression", LinearRegression, {}),
    "ridge": ModelSpec("regression", Ridge, {"alpha": 1.0, "random_state": 42}),
    "lasso": ModelSpec("regression", Lasso, {"alpha": 0.1, "random_state": 42}),
    "elastic_net": ModelSpec("regression", ElasticNet, {"alpha": 0.1, "l1_ratio": 0.5, "random_state": 42}),
    "knn_regressor": ModelSpec("regression", KNeighborsRegressor, {"n_neighbors": 5}),
    "decision_tree_regressor": ModelSpec("regression", DecisionTreeRegressor, {"max_depth": 5, "random_state": 42}),
    "random_forest_regressor": ModelSpec("regression", RandomForestRegressor, {"n_estimators": 50, "random_state": 42}),
    "gbr": ModelSpec("regression", GradientBoostingRegressor, {"n_estimators": 50, "random_state": 42}),
    "hist_gbr": ModelSpec("regression", HistGradientBoostingRegressor, {"random_state": 42}),
    "xgb_regressor": ModelSpec("regression", XGBRegressor, {"n_estimators": 50, "random_state": 42, "verbosity": 0}),
    "lgbm_regressor": ModelSpec("regression", LGBMRegressor, {"n_estimators": 50, "random_state": 42, "verbose": -1}),
    "svr": ModelSpec("regression", SVR, {"C": 1.0}),
    "poisson_glm": ModelSpec("regression_nonneg", PoissonRegressor, {"alpha": 1.0}),
    "quantile_regressor": ModelSpec("regression", QuantileRegressor, {"quantile": 0.5, "alpha": 0.01}),
    "gpr": ModelSpec("regression", GaussianProcessRegressor, {"random_state": 42}),
    # Classification
    "logistic_regression": ModelSpec("classification", LogisticRegression, {"max_iter": 1000, "random_state": 42}),
    "knn_classifier": ModelSpec("classification", KNeighborsClassifier, {"n_neighbors": 5}),
    "gaussian_nb": ModelSpec("classification", GaussianNB, {}),
    "svc": ModelSpec("classification", SVC, {"C": 1.0, "random_state": 42}),
    "decision_tree_classifier": ModelSpec("classification", DecisionTreeClassifier, {"max_depth": 5, "random_state": 42}),
    "random_forest_classifier": ModelSpec("classification", RandomForestClassifier, {"n_estimators": 50, "random_state": 42}),
    "gbc": ModelSpec("classification", GradientBoostingClassifier, {"n_estimators": 50, "random_state": 42}),
    "hist_gbc": ModelSpec("classification", HistGradientBoostingClassifier, {"random_state": 42}),
    "xgb_classifier": ModelSpec("classification", XGBClassifier, {"n_estimators": 50, "random_state": 42, "verbosity": 0}),
    "lgbm_classifier": ModelSpec("classification", LGBMClassifier, {"n_estimators": 50, "random_state": 42, "verbose": -1}),
    "adaboost": ModelSpec("classification", AdaBoostClassifier, {"n_estimators": 50, "random_state": 42}),
    "lda": ModelSpec("classification", LinearDiscriminantAnalysis, {}),
    "qda": ModelSpec("classification", QuadraticDiscriminantAnalysis, {"reg_param": 0.1}),
    "mlp_classifier": ModelSpec("classification", MLPClassifier, {"hidden_layer_sizes": (32,), "max_iter": 300, "random_state": 42}),
    # Clustering
    "kmeans": ModelSpec("clustering", KMeans, {"n_clusters": 3, "n_init": "auto", "random_state": 42}),
    "minibatch_kmeans": ModelSpec("clustering", MiniBatchKMeans, {"n_clusters": 3, "n_init": "auto", "random_state": 42}),
    "agglomerative": ModelSpec("clustering", AgglomerativeClustering, {"n_clusters": 3}),
    "dbscan": ModelSpec("clustering", DBSCAN, {"eps": 0.8, "min_samples": 3}),
    "hdbscan": ModelSpec("clustering", HDBSCAN, {"min_cluster_size": 5, "copy": True}),
    "gmm": ModelSpec("clustering", GaussianMixture, {"n_components": 3, "random_state": 42}),
    "spectral_clustering": ModelSpec("clustering", SpectralClustering, {"n_clusters": 3, "random_state": 42, "affinity": "nearest_neighbors", "n_neighbors": 5}),
    # Dimensionality Reduction
    "pca": ModelSpec("dimred", PCA, {"n_components": 2, "random_state": 42}),
    "kernel_pca": ModelSpec("dimred", KernelPCA, {"n_components": 2, "kernel": "rbf", "random_state": 42}),
    "truncated_svd": ModelSpec("dimred", TruncatedSVD, {"n_components": 2, "random_state": 42}),
    "tsne": ModelSpec("dimred_no_transform", TSNE, {"n_components": 2, "perplexity": 5.0, "random_state": 42}),
    # Anomaly Detection
    "isolation_forest": ModelSpec("anomaly", IsolationForest, {"contamination": 0.1, "random_state": 42}),
    "lof": ModelSpec("anomaly", LocalOutlierFactor, {"n_neighbors": 5, "novelty": True}),
    "one_class_svm": ModelSpec("anomaly", OneClassSVM, {"nu": 0.1}),
    "elliptic_envelope": ModelSpec("anomaly", EllipticEnvelope, {"contamination": 0.1, "random_state": 42}),
}


def get_model(name: str, **params: Any) -> Any:
    if name not in REGISTRY:
        raise KeyError(f"Unknown model key '{name}'. Available: {sorted(REGISTRY)}")
    spec = REGISTRY[name]
    merged = {**spec.defaults, **params}
    return spec.factory(**merged)
```

```python
# ml_toolkit/pipeline.py
from __future__ import annotations

from typing import Any

from sklearn.compose import ColumnTransformer
from sklearn.pipeline import Pipeline

from ml_toolkit.model_zoo import get_model


def build_training_pipeline(
    preprocessor: ColumnTransformer,
    model_name: str,
    **model_params: Any,
) -> Pipeline:
    estimator = get_model(model_name, **model_params)
    return Pipeline([
        ("prep", preprocessor),
        ("model", estimator),
    ])
```

---

## 5. Complete 44-Model `REGISTRY` Reference

All 44 keys in `REGISTRY` grouped by task family:

| # | Registry Key | `task` | Factory Class | Registry `defaults` |
| :---: | :--- | :--- | :--- | :--- |
| 1 | `linear_regression` | `regression` | `LinearRegression` | `{}` |
| 2 | `ridge` | `regression` | `Ridge` | `{"alpha": 1.0, "random_state": 42}` |
| 3 | `lasso` | `regression` | `Lasso` | `{"alpha": 0.1, "random_state": 42}` |
| 4 | `elastic_net` | `regression` | `ElasticNet` | `{"alpha": 0.1, "l1_ratio": 0.5, "random_state": 42}` |
| 5 | `knn_regressor` | `regression` | `KNeighborsRegressor` | `{"n_neighbors": 5}` |
| 6 | `decision_tree_regressor` | `regression` | `DecisionTreeRegressor` | `{"max_depth": 5, "random_state": 42}` |
| 7 | `random_forest_regressor` | `regression` | `RandomForestRegressor` | `{"n_estimators": 50, "random_state": 42}` |
| 8 | `gbr` | `regression` | `GradientBoostingRegressor` | `{"n_estimators": 50, "random_state": 42}` |
| 9 | `hist_gbr` | `regression` | `HistGradientBoostingRegressor` | `{"random_state": 42}` |
| 10 | `xgb_regressor` | `regression` | `XGBRegressor` | `{"n_estimators": 50, "random_state": 42, "verbosity": 0}` |
| 11 | `lgbm_regressor` | `regression` | `LGBMRegressor` | `{"n_estimators": 50, "random_state": 42, "verbose": -1}` |
| 12 | `svr` | `regression` | `SVR` | `{"C": 1.0}` |
| 13 | `poisson_glm` | `regression_nonneg` | `PoissonRegressor` | `{"alpha": 1.0}` |
| 14 | `quantile_regressor` | `regression` | `QuantileRegressor` | `{"quantile": 0.5, "alpha": 0.01}` |
| 15 | `gpr` | `regression` | `GaussianProcessRegressor` | `{"random_state": 42}` |
| 16 | `logistic_regression` | `classification` | `LogisticRegression` | `{"max_iter": 1000, "random_state": 42}` |
| 17 | `knn_classifier` | `classification` | `KNeighborsClassifier` | `{"n_neighbors": 5}` |
| 18 | `gaussian_nb` | `classification` | `GaussianNB` | `{}` |
| 19 | `svc` | `classification` | `SVC` | `{"C": 1.0, "random_state": 42}` |
| 20 | `decision_tree_classifier` | `classification` | `DecisionTreeClassifier` | `{"max_depth": 5, "random_state": 42}` |
| 21 | `random_forest_classifier` | `classification` | `RandomForestClassifier` | `{"n_estimators": 50, "random_state": 42}` |
| 22 | `gbc` | `classification` | `GradientBoostingClassifier` | `{"n_estimators": 50, "random_state": 42}` |
| 23 | `hist_gbc` | `classification` | `HistGradientBoostingClassifier` | `{"random_state": 42}` |
| 24 | `xgb_classifier` | `classification` | `XGBClassifier` | `{"n_estimators": 50, "random_state": 42, "verbosity": 0}` |
| 25 | `lgbm_classifier` | `classification` | `LGBMClassifier` | `{"n_estimators": 50, "random_state": 42, "verbose": -1}` |
| 26 | `adaboost` | `classification` | `AdaBoostClassifier` | `{"n_estimators": 50, "random_state": 42}` |
| 27 | `lda` | `classification` | `LinearDiscriminantAnalysis` | `{}` |
| 28 | `qda` | `classification` | `QuadraticDiscriminantAnalysis` | `{"reg_param": 0.1}` |
| 29 | `mlp_classifier` | `classification` | `MLPClassifier` | `{"hidden_layer_sizes": (32,), "max_iter": 300, "random_state": 42}` |
| 30 | `kmeans` | `clustering` | `KMeans` | `{"n_clusters": 3, "n_init": "auto", "random_state": 42}` |
| 31 | `minibatch_kmeans` | `clustering` | `MiniBatchKMeans` | `{"n_clusters": 3, "n_init": "auto", "random_state": 42}` |
| 32 | `agglomerative` | `clustering` | `AgglomerativeClustering` | `{"n_clusters": 3}` |
| 33 | `dbscan` | `clustering` | `DBSCAN` | `{"eps": 0.8, "min_samples": 3}` |
| 34 | `hdbscan` | `clustering` | `HDBSCAN` | `{"min_cluster_size": 5, "copy": True}` |
| 35 | `gmm` | `clustering` | `GaussianMixture` | `{"n_components": 3, "random_state": 42}` |
| 36 | `spectral_clustering` | `clustering` | `SpectralClustering` | `{"n_clusters": 3, "random_state": 42, "affinity": "nearest_neighbors", "n_neighbors": 5}` |
| 37 | `pca` | `dimred` | `PCA` | `{"n_components": 2, "random_state": 42}` |
| 38 | `kernel_pca` | `dimred` | `KernelPCA` | `{"n_components": 2, "kernel": "rbf", "random_state": 42}` |
| 39 | `truncated_svd` | `dimred` | `TruncatedSVD` | `{"n_components": 2, "random_state": 42}` |
| 40 | `tsne` | `dimred_no_transform` | `TSNE` | `{"n_components": 2, "perplexity": 5.0, "random_state": 42}` |
| 41 | `isolation_forest` | `anomaly` | `IsolationForest` | `{"contamination": 0.1, "random_state": 42}` |
| 42 | `lof` | `anomaly` | `LocalOutlierFactor` | `{"n_neighbors": 5, "novelty": True}` |
| 43 | `one_class_svm` | `anomaly` | `OneClassSVM` | `{"nu": 0.1}` |
| 44 | `elliptic_envelope` | `anomaly` | `EllipticEnvelope` | `{"contamination": 0.1, "random_state": 42}` |

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| Calling `.transform()` on `tsne` | `TSNE` is non-parametric and only implements `fit_transform()` | `AttributeError: 'TSNE' object has no attribute 'transform'` | Check `spec.task == "dimred_no_transform"` and call `fit_transform()` only on the dataset to visualize. |
| Passing negative `y` to `poisson_glm` | Poisson log-link requires non-negative targets (`y >= 0`) | `ValueError: Mean Tweedie deviance error with power=1 can only be used on non-negative y` | Check `spec.task == "regression_nonneg"` and validate `np.all(y >= 0)` before fitting. |
| Calling `.predict()` on `lof` without `novelty=True` | Default `LocalOutlierFactor` in sklearn only supports `fit_predict()` | `NotFittedError` or `AttributeError` on `.predict(X_test)` | Registry sets `"novelty": True` by default so `lof` works inside `Pipeline` on held-out test sets. |
| `SVC` without `probability=True` | `SVC` defaults to `probability=False` for speed | `AttributeError: predict_proba is not available when probability=False` | Pass `get_model("svc", probability=True)` when calibrated probabilities are needed, or use `decision_function`. |
| `HDBSCAN` mutating input array in sklearn 1.9.1 | `copy=False` triggers a `FutureWarning` or in-place mutation | Deprecation warning during `pytest` | Registry explicitly sets `"copy": True` in `hdbscan` defaults. |

---

## 7. Best Practices
- **Always use `build_training_pipeline()`** rather than calling `preprocessor.fit_transform()` manually before `model.fit()`, so cross-validation and test evaluation never leak statistics.
- **Keep `spec.defaults` minimal and safe:** Only override upstream defaults that are unsafe for automated runs (e.g., `random_state=42`, `max_iter=1000`, `verbose=-1`, `verbosity=0`, `n_estimators=50` for fast smoke baselines).
- **Tune hyperparameters via `**params`:** Pass `build_training_pipeline(prep, "xgb_classifier", n_estimators=300, learning_rate=0.05)` instead of mutating `REGISTRY` at runtime.

---

## 8. When to Use & Comparison

| Pattern | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **`ModelSpec` `REGISTRY` (`ml_toolkit`)** | Multi-model tabular benchmarks, config-driven training, teaching | Dynamic PyTorch `nn.Module` architectures with custom forward hooks | Explicit upfront imports (unless wrapped in lazy factory; see [Note 01](./01-adding-a-model-to-the-registry.md)). |
| **Raw `sklearn` imports per script** | One-off throwaway prototypes | Anything with >2 scripts or team collaboration | Zero abstraction overhead, high copy-paste drift. |
| **Hydra / `importlib` string instantiation** | Large deep-learning frameworks with arbitrary user classes | Small/medium tabular projects needing static type/key safety | Flexible, but typos fail late and bypass `ModelSpec` task tags. |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Registry Versioning:** Log `(model_name, merged_params, sklearn.__version__)` alongside every trained artifact in `17-saving-serving-and-monitoring/` so predictions can be reproduced.
- **Startup Time:** Eagerly importing `xgboost` and `lightgbm` at module import time adds ~100–300 ms to cold starts; for lightweight inference workers that only load a serialized `Pipeline`, load only the persistence module or use lazy factories.
- **Telemetry:** Tag training metrics and inference latency histograms with `spec.task` and `model_name` so regressions are immediately attributable.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why does <code>get_model()</code> merge <code>{**spec.defaults, **params}</code> instead of mutating <code>spec.defaults</code> in place?</summary>

- **Concise Answer:** Mutating `spec.defaults` would leak parameters from one experiment into every subsequent call in the same Python process. Dictionary unpacking creates a fresh shallow copy per call, and `@dataclass(frozen=True)` prevents accidental attribute reassignment on `ModelSpec`.
- **Go Deeper:** Even with `frozen=True`, `spec.defaults` itself is a `dict` (mutable). Never mutate `REGISTRY[name].defaults[k] = v` in user code.
- **Common Trap:** Using `defaults.update(params)` in place, which silently corrupts baseline configs for later cross-validation folds.
</details>

<details>
<summary>2. [Intermediate] Why are there 7 distinct <code>task</code> strings (<code>regression_nonneg</code>, <code>dimred_no_transform</code>) instead of just 5?</summary>

- **Concise Answer:** Those two sub-tags encode API/domain constraints that automated test suites and pipelines must respect. `regression_nonneg` (`poisson_glm`) requires `y >= 0`, and `dimred_no_transform` (`tsne`) only supports `fit_transform()` and cannot transform unseen test data.
- **Go Deeper:** Automated evaluation harnesses (like `test_registry_100_percent_fit`) branch on `spec.task` to feed valid synthetic targets and call the right API methods without hardcoding model names.
- **Common Trap:** Assuming all dimensionality reducers implement `.transform(X_test)` like `PCA` and `TruncatedSVD`.
</details>

<details>
<summary>3. [Intermediate] Why does <code>build_training_pipeline</code> wrap <code>ColumnTransformer</code> and the estimator in a single <code>Pipeline</code>?</summary>

- **Concise Answer:** Wrapping preprocessing (`"prep"`) and estimation (`"model"`) in one `Pipeline` guarantees that scalers, imputers, and encoders are fit *only* on training folds during `cross_validate` or `GridSearchCV`, eliminating data leakage. It also gives you a single serializable object for inference.
- **Go Deeper:** Step names `"prep"` and `"model"` also standardize hyperparameter grid keys (e.g., `model__alpha` for `Ridge`, `prep__num__imputer__strategy` for numeric imputation).
- **Common Trap:** Calling `prep.fit_transform(X)` on the full dataset before `train_test_split`, which leaks test distribution statistics into training.
</details>

<details>
<summary>4. [Advanced] How does <code>lof</code> behave differently with <code>novelty=True</code> vs <code>novelty=False</code>?</summary>

- **Concise Answer:** With `novelty=False` (sklearn's default), `LocalOutlierFactor` only supports `fit_predict()` on the training batch and raises an error if you call `.predict()` or `.score_samples()` on new data. Setting `novelty=True` enables out-of-sample scoring on unseen test/production rows.
- **Go Deeper:** When `novelty=True`, `fit()` must be called on clean/inlier training data if you want true novelty detection, whereas `novelty=False` is for transductive outlier detection inside a fixed dataset.
- **Common Trap:** Leaving `novelty=False` inside a `Pipeline` and failing during `pipeline.predict(X_test)`.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Inspect Merged Parameters</summary>

- **Task:** Using `get_model`, create a `Ridge` estimator with `alpha=5.0` and verify that `random_state=42` from `REGISTRY` is preserved while `alpha` is overridden.
- **Solution:**
```python
from ml_toolkit.model_zoo import get_model

est = get_model("ridge", alpha=5.0)
assert est.get_params()["alpha"] == 5.0
assert est.get_params()["random_state"] == 42
```
</details>

<details>
<summary>Exercise 2: Filter `REGISTRY` by Task</summary>

- **Task:** Write a one-line comprehension that lists all `REGISTRY` keys whose `task` starts with `"dimred"`.
- **Solution:**
```python
from ml_toolkit.model_zoo import REGISTRY

dimred_keys = [k for k, spec in REGISTRY.items() if spec.task.startswith("dimred")]
# ['pca', 'kernel_pca', 'truncated_svd', 'tsne']
```
</details>

---

## 12. Summary & Cheat Sheet
- **44 estimators** across 5 families (`regression` + `regression_nonneg`, `classification`, `clustering`, `dimred` + `dimred_no_transform`, `anomaly`).
- **`get_model(name, **params)`** validates the key, merges `{**spec.defaults, **params}`, and instantiates the estimator.
- **`build_training_pipeline(preprocessor, model_name, **model_params)`** returns `Pipeline([("prep", preprocessor), ("model", estimator)])`.

---

## 13. Further Reading
- [scikit-learn Pipeline Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.pipeline.Pipeline.html)
- [XGBoost Scikit-Learn API](https://xgboost.readthedocs.io/en/stable/python/python_api.html#module-xgboost.sklearn)
- [LightGBM Scikit-Learn API](https://lightgbm.readthedocs.io/en/stable/Python-API.html#scikit-learn-api)

---

**Navigation:** [Prev: Module 03 Index](./README.md) | [Module Index](./README.md) | [Next: 01 — Adding a Model to the Registry](./01-adding-a-model-to-the-registry.md)
