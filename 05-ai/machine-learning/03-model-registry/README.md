# Module 03: Model Registry & Pipelines (`03-model-registry/`)

> Centralize estimator instantiation, deterministic defaults, and preprocessing-to-model wiring behind a single `ModelSpec` registry (`ml_toolkit.model_zoo` and `ml_toolkit.pipeline`).

| Metadata | Value |
| :--- | :--- |
| **Level** | Beginner to Intermediate |
| **Prerequisites** | [Module 02: Preprocessing Toolkit](../02-preprocessing-toolkit/README.md) |
| **Time to Read** | ~35 minutes total |
| **Status** | Complete (verified against `E:\Learning\ML-scratch\`) |
| **Version Baseline** | Python `3.14.0`, scikit-learn `1.9.1`, XGBoost `3.4.1`, LightGBM `4.7.0` |

---

## Why This Module Exists

In real ML codebases, scattering `RandomForestClassifier(n_estimators=100, random_state=42)` and `Pipeline([("prep", ...), ("model", ...)])` across dozens of scripts causes silent drift in random seeds, verbosity flags, and hyperparameter defaults. `03-model-registry/` solves this with two small, strictly typed modules:

1. **`ml_toolkit/model_zoo.py`** — Defines `ModelSpec`, the 44-model `REGISTRY` dictionary, and `get_model(name, **params)`.
2. **`ml_toolkit/pipeline.py`** — Defines `build_training_pipeline(preprocessor, model_name, **model_params)` so every model runs inside a leak-free `sklearn.pipeline.Pipeline`.

---

## Notes in This Module

| Order | Note | Focus |
| :--- | :--- | :--- |
| 00 | [The Model Zoo Registry and Defaults](./00-the-model-zoo-registry-and-defaults.md) | Verified `model_zoo.py` & `pipeline.py` source, `ModelSpec`, and all 44 `REGISTRY` keys |
| 01 | [Adding a Model to the Registry](./01-adding-a-model-to-the-registry.md) | Extending `REGISTRY` cleanly, lazy optional-dependency adapters (e.g., CatBoost), and test gates |
| 02 | [Model Selection Guide and Algorithm Chooser](./02-model-selection-guide-and-algorithm-chooser.md) | Mermaid decision tree and family-by-family comparison linking to `04`–`08` model cards |

---

## Downstream Model Card Modules

- [04 — Regression Models](../04-regression-models/README.md)
- [05 — Classification Models](../05-classification-models/README.md)
- [06 — Clustering Models](../06-clustering-models/README.md)
- [07 — Dimensionality Reduction Models](../07-dimensionality-reduction-models/README.md)
- [08 — Anomaly Detection Models](../08-anomaly-detection-models/README.md)

---

**Navigation:** [Prev: Module 02 — Preprocessing Toolkit](../02-preprocessing-toolkit/README.md) | [Track Root](../README.md) | [Next: 00 — The Model Zoo Registry and Defaults](./00-the-model-zoo-registry-and-defaults.md)
