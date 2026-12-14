# ONNX Export and `onnxruntime` Inference

> Compile trained ML pipelines into portable, non-executable ONNX computation graphs and run low-latency, cross-platform inference via `onnxruntime 1.31.1`.

| Metadata | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [00: Saving and Loading Safely](./00-saving-and-loading-safely.md) |
| **Time to Read** | 15 minutes |
| **Status** | Complete (`onnxruntime 1.31.1` verified locally; `skl2onnx` unverified locally) |
| **Version Baseline** | Python 3.14.0, `onnxruntime 1.31.1`, `skl2onnx` (unverified: not installed in local scratch env) |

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
- **Definition:** **ONNX (Open Neural Network Exchange)** is an open, protobuf-based intermediate representation (IR) for ML computation graphs—covering both deep neural networks and classical operators (`ai.onnx.ml` for trees, scalers, and linear models). **ONNX Runtime (`onnxruntime`)** is a C++ inference engine that executes `.onnx` graphs with graph optimizations and hardware execution providers.
- **Problem Statement:** `joblib` artifacts couple your serving container to exact `scikit-learn` / `numpy` Python versions and expose `pickle` RCE risks, while pure-Python `predict()` loops on single rows suffer from Python interpreter overhead.
- **Real-World Relevance:** Exporting to ONNX decouples training (Python/scikit-learn/PyTorch) from serving (C++, Rust, Go, Java, or slim Python `onnxruntime` containers) and routinely cuts single-row tabular inference latency from milliseconds to tens of microseconds.

---

## 2. Core Concepts
- **Key Terms & Invariants:**
  - **Opset Version (`opset` & `ai.onnx.ml`):** Every ONNX graph pins operator-set versions so operator semantics remain stable across runtime upgrades.
  - **Dynamic Axes (`[None, n_features]`):** Exporting with `None` as the batch dimension allows the same `.onnx` file to score 1 row online or 10,000 rows in a batch.
  - **`InferenceSession`:** The core `onnxruntime` object that loads the `.onnx` graph once at startup, runs graph-level optimizations (constant folding, operator fusion), and exposes thread-safe `.run(output_names, input_feed)`.
  - **Execution Providers (EPs):** Pluggable backends (`CPUExecutionProvider`, `CUDAExecutionProvider`, `TensorrtExecutionProvider`) selected at session creation.
  - **`zipmap=False` (scikit-learn classifiers):** By default `skl2onnx` wraps class probabilities in a list of Python dicts (`ZipMap` operator); disabling it (`options={id(clf): {"zipmap": False}}`) outputs a clean 2D `float32` NumPy array `(n_samples, n_classes)` that is much faster and easier to consume.
- **Mental Model:** Exporting to ONNX is like compiling source code into a standalone binary IR: training-time Python libraries are no longer needed at inference time, and the runtime can fuse and optimize the graph before serving a single request.

---

## 3. How It Works Internally
Export happens offline in CI/training; inference happens inside a long-lived `InferenceSession`.

```mermaid
flowchart LR
    SK["Fitted sklearn Pipeline"] -->|"skl2onnx.convert_sklearn() (offline)"| ONNX["model.onnx (Protobuf Graph)"]
    ONNX -->|"ort.InferenceSession() (startup)"| OPT["Graph Optimization + EP Binding"]
    X["float32 NumPy Batch"] -->|"session.run()"| OPT
    OPT --> Y["Labels + Probabilities"]
```

1. **Conversion (`skl2onnx` — unverified locally):** Traverses each step of the `Pipeline`, maps transformers/estimators to `ai.onnx` / `ai.onnx.ml` operators, and validates tensor shapes against `initial_types`.
2. **Session Initialization (`onnxruntime 1.31.1`):** Parses the protobuf graph, applies graph optimizations (`ORT_ENABLE_ALL`), allocates memory arenas, and binds thread pools (`intra_op_num_threads`, `inter_op_num_threads`).
3. **Execution:** `session.run(None, {input_name: X_float32})` copies/binds the input buffer into C++, executes the fused graph without acquiring the Python GIL for core compute, and returns NumPy arrays.

---

## 4. Interfaces & Abstractions
- **Artifact Boundary:** Training emits `model.onnx` + `model.meta.json` (input schema, feature order, expected `dtype`, and parity tolerances).
- **Serving Boundary:** The serving process imports *only* `onnxruntime` and `numpy`—zero dependency on `scikit-learn`, `xgboost`, or `joblib`.
- **Conversion Interface (`skl2onnx` — unverified locally):** `convert_sklearn(model, initial_types=[("float_input", FloatTensorType([None, n_features]))])`.

---

## 5. Minimal Verified Example
> **Setup:** `onnxruntime 1.31.1` is verified locally in `E:\Learning\ML-scratch\`. Because `skl2onnx` is **unverified (not installed in local scratch env)**, the conversion step below is shown as reference syntax, while `InferenceSession` usage reflects `onnxruntime 1.31.1`.

```python
# Reference conversion (skl2onnx: unverified locally)
# from skl2onnx import convert_sklearn
# from skl2onnx.common.data_types import FloatTensorType
# onnx_model = convert_sklearn(pipe, initial_types=[("X", FloatTensorType([None, n_features]))])
# Path("model.onnx").write_bytes(onnx_model.SerializeToString())

import numpy as np
import onnxruntime as ort

# Session initialization & inference (onnxruntime 1.31.1 API)
opts = ort.SessionOptions()
opts.intra_op_num_threads = 1  # Avoid thread contention under multi-worker FastAPI
session = ort.InferenceSession("model.onnx", sess_options=opts, providers=["CPUExecutionProvider"])
input_name = session.get_inputs()[0].name
outputs = session.run(None, {input_name: np.zeros((1, 4), dtype=np.float32)})
```

**Observed Status:**
```text
onnxruntime 1.31.1 import verified locally; skl2onnx conversion unverified (not installed in local scratch env).
```

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| **`float64` vs `float32` mismatch** | Pandas/NumPy default to `float64`, while most ONNX graphs expect `float32` | `InvalidArgument: Unexpected input data type. Actual: (tensor(double)) , expected: (tensor(float))` | Cast numeric inputs explicitly with `.astype(np.float32)` before `session.run()` |
| **Default `ZipMap` output on classifiers** | `skl2onnx` enables `zipmap=True` by default, returning `list[dict[int, float]]` | Downstream NumPy/JSON code crashes expecting a `(N, C)` array | Pass `options={id(clf): {"zipmap": False}}` during conversion |
| **Thread oversubscription in FastAPI/Gunicorn** | `onnxruntime` defaults to using all CPU cores per session | Severe tail-latency spikes when 4–8 Gunicorn workers run concurrently | Set `opts.intra_op_num_threads = 1` and `opts.inter_op_num_threads = 1` per worker |
| **Unsupported custom Python transformers** | `FunctionTransformer` or custom classes lack ONNX operator converters | `MissingShapeCalculator` / `MissingConverter` error during export | Replace custom Python logic with standard `sklearn` transformers or register a custom converter |

---

## 7. Best Practices
- **Mandatory Numerical Parity Test:** Before promoting `model.onnx`, assert `np.allclose(sklearn_pipe.predict_proba(X_val), ort_probs, atol=1e-5)` on a held-out validation slice (and check `argmax` agreement >= 99.99% for tree ensembles where `float32` split boundaries can occasionally tie-break differently).
- **Explicit Input Names & Shapes:** Log `[(i.name, i.shape, i.type) for i in session.get_inputs()]` at startup and validate incoming request tensors against it.
- **Pin `SessionOptions` for Containers:** Explicitly configure `intra_op_num_threads` based on container CPU limits (`nproc` / cgroup quota) rather than host core count.

---

## 8. When to Use & Comparison

| Option | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **ONNX + `onnxruntime`** | Low-latency online serving, polyglot stacks, decoupled training/serving containers | Heavy custom Python preprocessing inside `FunctionTransformer` | Fast, safe, and portable, but requires conversion + parity testing |
| **`joblib` (`ml_toolkit/persist.py`)** | Rapid Python-only internal pipelines & batch jobs with pinned environments | Untrusted artifacts or non-Python microservices | Zero conversion effort, but version-coupled and RCE-unsafe on untrusted files |
| **`skops` (`0.16.0`, unverified locally)** | Python scikit-learn sharing where `pickle` security is a concern | Non-Python runtimes or C++ latency requirements | Safer Python loading, but still requires matching `scikit-learn` versions |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Caching:** Instantiate `ort.InferenceSession` **once** per worker process during FastAPI `lifespan` startup; never create a session per HTTP request. Cache deterministic feature-vector predictions in Redis with a key including the ONNX model version hash.
- **Background Work:** Run offline `skl2onnx` export + numerical parity verification in CI/CD or a background build worker before pushing the `.onnx` artifact to object storage.
- **Telemetry:** Track `ort` inference duration (`p50`, `p95`, `p99`), execution provider active (`CPUExecutionProvider` vs `CUDAExecutionProvider`), and `float32` cast/validation errors.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] What problem does ONNX solve compared to saving a model with joblib?</summary>

- **Concise Answer:** ONNX decouples the trained model from Python and `scikit-learn` version internals by compiling the computation graph into a standardized, non-executable protobuf format. Any language with an ONNX Runtime binding can execute it without `pickle` RCE risks or Python version lock-in.
- **Go Deeper:** `onnxruntime` also performs C++-level graph optimizations (operator fusion, constant folding) that eliminate Python interpreter overhead on small batches.
- **Common Trap:** Assuming ONNX conversion is automatic for arbitrary Python code—custom `FunctionTransformer` lambdas or pandas string logic cannot be exported without standardizing into supported operators.
</details>

<details>
<summary>2. [Intermediate] Why can a scikit-learn tree ensemble and its ONNX export disagree on a tiny fraction of predictions?</summary>

- **Concise Answer:** scikit-learn trains and evaluates tree thresholds in `float64` (or `float32` depending on implementation), whereas ONNX tabular graphs typically execute in `float32`. Values sitting within `1e-7` of a split threshold can fall on opposite sides after `float64` → `float32` rounding.
- **Go Deeper:** Always run a parity suite comparing `predict_proba` (e.g., `atol=1e-5`) and predicted class agreement on validation data as a CI gate before deploying the `.onnx` file.
- **Common Trap:** Only checking `predict()` on 5 synthetic rows and missing boundary-rounding disagreements in production.
</details>

<details>
<summary>3. [Advanced] Why should you tune `intra_op_num_threads` on `ort.SessionOptions` when deploying behind Gunicorn/Uvicorn workers?</summary>

- **Concise Answer:** By default, `onnxruntime` may spawn a thread pool sized to all visible host cores. If you run 8 Uvicorn worker processes on an 8-core machine, 8 × 8 = 64 threads compete for CPU time, causing severe context-switching and tail-latency spikes.
- **Go Deeper:** Setting `intra_op_num_threads=1` and `inter_op_num_threads=1` per worker lets the process-level concurrency handle request parallelism cleanly, especially for small tabular batches.
- **Common Trap:** Benchmarking a single `InferenceSession` in isolation on a laptop and assuming the same thread settings scale under multi-worker HTTP load.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Parity & Thread-Pool Checklist</summary>

- **Task:** Design a CI validation gate for an exported `churn_v2.onnx` pipeline that (a) verifies input tensor names and `float32` dtype, (b) checks numerical parity against `scikit-learn`, and (c) configures `SessionOptions` for a 4-worker FastAPI container.
- **Solution:**
```text
1. Inspect session.get_inputs()[0]: assert name == "float_input" and type == "tensor(float)".
2. Cast X_val.astype(np.float32) and run session.run(None, {"float_input": X_val_f32}).
3. Assert np.allclose(sk_probs, ort_probs, atol=1e-5) and (sk_preds == ort_preds).mean() >= 0.9999.
4. In serving config, set opts = ort.SessionOptions(); opts.intra_op_num_threads = 1; opts.inter_op_num_threads = 1.
```
</details>

---

## 12. Summary & Cheat Sheet
- **ONNX** = portable, non-executable protobuf graph; **`onnxruntime 1.31.1`** = C++ inference engine.
- **Export the full pipeline** (preprocessing + estimator) and disable `zipmap` on classifiers so probabilities return as `(N, C)` `float32` arrays.
- **Always run a parity gate** (`np.allclose` on probabilities) before shipping `.onnx` artifacts.
- **Tune `SessionOptions` threads** (`intra_op_num_threads=1`) when running multiple HTTP worker processes.

---

## 13. Further Reading
- [ONNX Runtime Documentation](https://onnxruntime.ai/docs/)
- [sklearn-onnx (`skl2onnx`) Documentation](https://onnx.ai/sklearn-onnx/)
- [ONNX Runtime Performance Tuning](https://onnxruntime.ai/docs/performance/tune-performance/)

---

**Navigation:** [Prev: Saving and Loading Safely](./00-saving-and-loading-safely.md) | [Module Index](./README.md) | [Next: Serving with FastAPI (Pointer)](./02-serving-with-fastapi-pointer.md)
