# Saving and Loading Models Safely

> Serialize trained ML pipelines with versioned metadata (`ml_toolkit/persist.py`), understand `pickle`/`joblib` remote code execution (RCE) risks, and evaluate `skops` for safer untrusted loading.

| Metadata | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [Module 02: Preprocessing Toolkit](../02-preprocessing-toolkit/README.md), [Module 03: Model Registry](../03-model-registry/README.md) |
| **Time to Read** | 15 minutes |
| **Status** | Complete (`ml_toolkit/persist.py` scratch-verified; `skops 0.16.0` unverified locally) |
| **Version Baseline** | Python 3.14.0, scikit-learn 1.9.1, joblib (bundled), `skops 0.16.0` (unverified: not installed in local scratch env) |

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
- **Definition:** Model persistence is the process of serializing a fitted preprocessing + estimator `Pipeline` alongside immutable provenance metadata (model name, semantic version, UTC timestamp, validation metrics, and library versions) so it can be reloaded deterministically in an inference environment.
- **Problem Statement:** Saving only raw model weights or dumping an unversioned `model.pkl` causes silent training-serving skew (missing scalers/encoders), untraceable production incidents (no metric or version record), and severe security vulnerabilities if untrusted `pickle` files are loaded.
- **Real-World Relevance:** Every production ML service—whether a FastAPI microservice or a nightly batch job—depends on immutable, versioned artifacts stored in object storage (S3/GCS/Azure Blob) or a model registry.

---

## 2. Core Concepts
- **Key Terms & Invariants:**
  - **Whole-Pipeline Persistence:** Always serialize the entire `sklearn.pipeline.Pipeline` (preprocessing + estimator), never the bare estimator alone, so raw inputs undergo identical transformations at inference time.
  - **Sidecar Metadata (`ModelMetadata`):** A plain JSON file (`<name>-<version>.meta.json`) stored beside the binary artifact so CI/CD gates and monitoring dashboards can inspect metrics and timestamps without deserializing Python objects.
  - **Pickle RCE Risk:** Python's `pickle` (and `joblib`, which wraps `pickle` with efficient NumPy array compression) executes arbitrary bytecode via `__reduce__` during `load()`. Never load a `.pkl` or `.joblib` file from an untrusted source.
  - **`skops` (`0.16.0`, unverified locally):** A safer persistence format for scikit-learn estimators that inspects all serialized types against an explicit allowlist (`get_untrusted_types` / `load(..., trusted=...)`) before instantiating objects.
- **Mental Model:** Think of `joblib` as a sealed shipping crate that automatically runs an embedded setup script on arrival (`__reduce__`), whereas `skops` is a customs inspector that lists every component inside before allowing assembly, and ONNX is a blueprint in a non-executable language.

---

## 3. How It Works Internally
`ml_toolkit/persist.py` writes two synchronized files per release: the `joblib`-compressed pipeline binary and a UTF-8 JSON metadata sidecar.

```mermaid
flowchart LR
    P["Fitted Pipeline + Metrics"] --> SA["save_artifact()"]
    SA --> JB["<name>-<version>.joblib"]
    SA --> MJ["<name>-<version>.meta.json"]
    JB --> LA["load_artifact() (trusted internal store only)"]
    MJ --> REG["Registry / CI Gate (inspect without unpickling)"]
```

1. `save_artifact` creates the target directory if missing, builds deterministic filenames `<model_name>-<version>.joblib` and `<model_name>-<version>.meta.json`, and dumps the estimator with `joblib.dump`.
2. It constructs a frozen `ModelMetadata` dataclass with `datetime.now(UTC).isoformat()` and writes it as formatted JSON.
3. `load_artifact` wraps `joblib.load(model_path)` for trusted internal artifacts.

---

## 4. Interfaces & Abstractions
- Toolkit module: `ml_toolkit/persist.py` (verified in `E:\Learning\ML-scratch\`).

```python
# ml_toolkit/persist.py
from __future__ import annotations

import json
from dataclasses import asdict, dataclass
from datetime import UTC, datetime
from pathlib import Path
from typing import Any

import joblib


@dataclass(frozen=True)
class ModelMetadata:
    model_name: str
    version: str
    created_utc: str
    metrics: dict[str, float]


def save_artifact(
    estimator: Any,
    out_dir: str | Path,
    *,
    model_name: str,
    version: str,
    metrics: dict[str, float],
) -> Path:
    target = Path(out_dir)
    target.mkdir(parents=True, exist_ok=True)
    model_path = target / f"{model_name}-{version}.joblib"
    meta_path = target / f"{model_name}-{version}.meta.json"
    joblib.dump(estimator, model_path)
    meta = ModelMetadata(
        model_name=model_name,
        version=version,
        created_utc=datetime.now(UTC).isoformat(),
        metrics=metrics,
    )
    meta_path.write_text(json.dumps(asdict(meta), indent=2), encoding="utf-8")
    return model_path


def load_artifact(model_path: str | Path) -> Any:
    return joblib.load(model_path)
```

---

## 5. Minimal Verified Example
> **Setup:** Uses `save_artifact` and `load_artifact` from `ml_toolkit/persist.py`.

```python
from sklearn.linear_model import LogisticRegression
from ml_toolkit.persist import load_artifact, save_artifact

clf = LogisticRegression().fit([[0.0, 1.0], [1.0, 0.0]], [0, 1])
path = save_artifact(clf, "artifacts", model_name="logreg_demo", version="v1.0.0", metrics={"roc_auc": 1.0})
reloaded = load_artifact(path)
print(path.name, reloaded.predict([[0.2, 0.8]]).tolist())
```

**Observed Output (scratch-verified pattern):**
```text
logreg_demo-v1.0.0.joblib [0]
```

> **Note on `skops 0.16.0`:** `skops.io.dump` / `skops.io.get_untrusted_types` / `skops.io.load` are **unverified (not installed in local scratch env)**. In environments with `skops 0.16.0`, inspect `untrusted = sio.get_untrusted_types(file=...)` and pass only explicitly audited types to `sio.load(..., trusted=untrusted)`.

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| **Unpickling untrusted files** | `pickle`/`joblib` execute `__reduce__` opcodes on load | Arbitrary code execution (RCE) on inference server | Only load `joblib` from signed, internal artifact stores; use `skops` or ONNX for external models |
| **Cross-version `scikit-learn` drift** | Internal estimator attributes (`_tree`, `__dict__`) change across minor releases | `InconsistentVersionWarning`, `AttributeError`, or silent wrong predictions | Pin exact `scikit-learn`, `numpy`, and `scipy` versions in container image & metadata; or export to ONNX |
| **Saving bare estimator without preprocessor** | `ColumnTransformer` / `StandardScaler` left in notebook scope | Inference receives unscaled/unencoded features → silent garbage predictions | Always wrap preprocessing + estimator in one `Pipeline` before calling `save_artifact` |
| **Custom `FunctionTransformer` lambdas** | `pickle` stores module+qualname references, not lambda bytecode across modules | `AttributeError: Can't get attribute ... on <module '__main__'>` at serve time | Define named functions in an importable package (`ml_toolkit`) rather than `__main__` or `lambda` |

---

## 7. Best Practices
- **Immutable Semantic Versioning:** Never overwrite `model-v1.0.0.joblib` in place; publish `v1.0.1` so rollbacks are instant and reproducible.
- **Record Environment Fingerprint:** Alongside `metrics`, log `sklearn.__version__`, `numpy.__version__`, and Python version in deployment manifests or extended metadata.
- **Checksum Verification:** Store a SHA-256 digest of the `.joblib` artifact in your registry and verify it before calling `load_artifact`.
- **Smoke Test After Load:** Run a deterministic golden-input assertion immediately after loading at startup to catch version mismatches before serving traffic.

---

## 8. When to Use & Comparison

| Format | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **`joblib` (`ml_toolkit/persist.py`)** | Trusted internal Python-to-Python pipelines with large NumPy arrays | Loading third-party/user-uploaded files or non-Python runtimes | Fast & zero-loss for scikit-learn, but RCE-unsafe on untrusted inputs and version-coupled |
| **`skops` (`0.16.0`, unverified locally)** | Sharing scikit-learn models across teams with type-allowlist auditing | Non-Python inference or custom Cython extensions not in allowlist | Safer than `pickle`/`joblib`; still requires matching Python/scikit-learn versions |
| **ONNX (`.onnx`)** | Cross-language serving, strict latency SLAs, decoupled runtime versions | Unsupported custom transformers without ONNX operators | Runtime-decoupled & non-executable, but conversion can be non-trivial |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Caching:** Cache loaded model objects in process memory (e.g., FastAPI `lifespan` state) rather than calling `load_artifact` per request; cache *predictions* in Redis when inputs repeat.
- **Background Work:** Artifact publishing, SHA-256 signing, and registry promotion checks run in CI/CD or async worker queues, never on the request path.
- **Telemetry:** Emit `model_name`, `model_version`, and `created_utc` from `ModelMetadata` as structured log fields and Prometheus labels on every prediction.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why should you save a full scikit-learn Pipeline instead of just the trained model?</summary>

- **Concise Answer:** A `Pipeline` bundles all stateful preprocessing steps (imputers, scalers, encoders) together with the estimator. Saving only the estimator risks applying different scaling parameters or category mappings at inference time, causing silent training-serving skew.
- **Go Deeper:** Even stateless-looking steps like `OneHotEncoder(handle_unknown="ignore")` learn exact column ordering and category vocabularies during `fit()`.
- **Common Trap:** Fitting a `StandardScaler` on the full dataset in a notebook and forgetting to save its `mean_` and `scale_` arrays.
</details>

<details>
<summary>2. [Intermediate] Why is loading an untrusted `.pkl` or `.joblib` file a critical security vulnerability?</summary>

- **Concise Answer:** Python's `pickle` protocol is a stack-based virtual machine that supports the `__reduce__` method, allowing serialized payloads to invoke arbitrary Python callables (such as `os.system` or `subprocess.Popen`) during deserialization. Because `joblib.load` delegates to `pickle`, loading an untrusted artifact results in Remote Code Execution (RCE).
- **Go Deeper:** Static scanning alone is hard to make airtight; safer alternatives are `skops` (which builds an explicit type allowlist before instantiation) or non-executable formats like ONNX / `safetensors`.
- **Common Trap:** Assuming `joblib` is safe because it is "just NumPy arrays"—`joblib` still uses `pickle` for the object graph.
</details>

<details>
<summary>3. [Advanced] What happens if you train a model with scikit-learn 1.8 and load the `.joblib` file in an inference container running scikit-learn 1.9?</summary>

- **Concise Answer:** scikit-learn does not guarantee pickle compatibility across minor or major versions because private attributes and Cython struct layouts (`Tree._tree`) can change. Loading across versions raises `InconsistentVersionWarning` and can fail with `AttributeError` or produce corrupted predictions.
- **Go Deeper:** To decouple training and serving environments, either pin identical wheel lockfiles (`uv.lock`/`poetry.lock`) in both training and serving images, or export the pipeline to ONNX.
- **Common Trap:** Ignoring `InconsistentVersionWarning` in production logs because `predict()` happened not to crash on a small test input.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Versioned Artifact Round-Trip</summary>

- **Task:** Using `ml_toolkit/persist.py`, save a fitted `Pipeline` (`StandardScaler` + `LogisticRegression`) under `artifacts/` with `version="v1.0.0"` and `metrics={"roc_auc": 0.94}`. Inspect the generated `.meta.json` file and verify that `load_artifact` reproduces identical `predict_proba` outputs.
- **Solution:**
```text
1. Call save_artifact(pipe, "artifacts", model_name="churn_clf", version="v1.0.0", metrics={"roc_auc": 0.94}).
2. Read artifacts/churn_clf-v1.0.0.meta.json and confirm model_name, version, created_utc, and metrics keys exist.
3. Reload with loaded = load_artifact("artifacts/churn_clf-v1.0.0.joblib") and assert np.allclose(pipe.predict_proba(X_test), loaded.predict_proba(X_test)).
```
</details>

---

## 12. Summary & Cheat Sheet
- **Always persist the full `Pipeline`**, never a bare estimator.
- **Use `ml_toolkit/persist.py`** (`save_artifact`, `load_artifact`, `ModelMetadata`) to pair every `.joblib` binary with an immutable `.meta.json` sidecar.
- **Treat `pickle`/`joblib` as executable code:** load only from trusted, checksum-verified internal stores.
- **Use `skops` (`0.16.0`, unverified locally)** when you need type-allowlist inspection for Python scikit-learn artifacts, or **ONNX** when you need runtime independence.

---

## 13. Further Reading
- [scikit-learn: Model Persistence & Security Limitations](https://scikit-learn.org/stable/model_persistence.html)
- [skops Documentation (`0.16.0`)](https://skops.readthedocs.io/en/stable/)
- [joblib Documentation](https://joblib.readthedocs.io/en/latest/persistence.html)

---

**Navigation:** [Prev: Module Index](./README.md) | [Module Index](./README.md) | [Next: ONNX Export & Runtime](./01-onnx-export.md)
