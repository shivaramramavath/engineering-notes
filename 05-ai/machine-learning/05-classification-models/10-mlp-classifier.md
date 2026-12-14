# MLP Classifier (Model Card)

> A feedforward Multi-Layer Perceptron neural network trained with backpropagation and Adam/L-BFGS to learn smooth, non-linear decision boundaries on dense tabular or embedding features.

| Metadata | Value |
| :--- | :--- |
| **Category** | Supervised (Classification — Neural Network) |
| **Level** | Intermediate |
| **Prerequisites** | [`00-logistic-regression.md`](./00-logistic-regression.md), [`../02-preprocessing-toolkit/05-scaling-and-transforms.md`](../02-preprocessing-toolkit/05-scaling-and-transforms.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete (verified against `scikit-learn 1.9.1`) |
| **Library Baseline** | `scikit-learn 1.9.1` (`sklearn.neural_network.MLPClassifier`) |

---

## Table of Contents
1. [What It Is](#1-what-it-is)
2. [When to Use (and When NOT to Use)](#2-when-to-use-and-when-not-to-use)
3. [Data It Needs (Inputs & Preprocessing)](#3-data-it-needs-inputs--preprocessing)
4. [How to Use It (Toolkit Call)](#4-how-to-use-it-toolkit-call)
5. [What It Produces (Outputs & Artifacts)](#5-what-it-produces-outputs--artifacts)
6. [Key Hyperparameters](#6-key-hyperparameters)
7. [Evaluation & Diagnostics](#7-evaluation--diagnostics)
8. [Pitfalls & Failure Modes](#8-pitfalls--failure-modes)
9. [Comparison with Nearest Alternatives](#9-comparison-with-nearest-alternatives)
10. [Interview Questions](#10-interview-questions)
11. [Further Reading](#11-further-reading)

---

## 1. What It Is
- **Core Idea:** `MLPClassifier` stacks one or more hidden layers of linear transformations followed by non-linear activations (default ReLU: $\max(0, z)$), ending in a sigmoid (binary) or softmax (multiclass) output layer minimizing L2-regularized cross-entropy loss:
  $$\mathbf{h}^{(1)} = \text{ReLU}(\mathbf{W}^{(1)}\mathbf{x} + \mathbf{b}^{(1)}), \quad \hat{\mathbf{p}} = \text{softmax}(\mathbf{W}^{(2)}\mathbf{h}^{(1)} + \mathbf{b}^{(2)})$$
  Note: For deep architectures, GPU acceleration, dropout, or batch normalization, use PyTorch (`11-neural-network-models/`); `MLPClassifier` is a convenient CPU-based scikit-learn estimator for small-to-medium dense datasets.
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    X["Scaled Features X"] --> H["Hidden Layer(s) + ReLU"]
    H --> O["Sigmoid / Softmax Output"]
    O --> L["Cross-Entropy + L2 Alpha Loss"]
    L -->|"Backprop + Adam"| H
```

- **Hand-Worked Numeric Example (1 Hidden Layer, 2 ReLU Units):** Suppose $\mathbf{x} = [1.0, -2.0]^\top$, $\mathbf{W}^{(1)} = \begin{bmatrix} 1 & 1 \\ -1 & 0 \end{bmatrix}, \mathbf{b}^{(1)} = [0, 0]^\top$:
  1. Hidden pre-activations: $z_1 = 1(1) + 1(-2) = -1$, $z_2 = -1(1) + 0(-2) = -1$.
  2. Wait—suppose instead $\mathbf{x} = [2.0, -1.0]^\top$: $z_1 = 2 - 1 = +1$, $z_2 = -2$.
  3. After ReLU: $h_1 = \max(0, 1) = 1.0$, $h_2 = \max(0, -2) = 0.0$.
  4. Output weights $\mathbf{w}^{(2)} = [1.5, -0.5]^\top, b^{(2)} = 0$: logit $= 1.5(1.0) + (-0.5)(0.0) = 1.5 \implies \hat{p} = \sigma(1.5) \approx 0.818$.
- **Complexity:** Training $O(\text{epochs} \cdot N \cdot \sum_{\ell} d_{\ell-1} d_{\ell})$, Inference $O(\sum_{\ell} d_{\ell-1} d_{\ell})$ (fast matrix multiplies).

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - Smooth non-linear boundaries on dense continuous features or precomputed embeddings (e.g., audio/vision/text embeddings) inside a `scikit-learn` `Pipeline`.
  - Dataset is medium-sized ($1\text{k}\text{–}100\text{k}$ rows) and you want a neural baseline without writing a PyTorch training loop.
- **Avoid When:**
  - Standard heterogeneous tabular data with missing values and categoricals — `hist_gbc` / `lgbm_classifier` usually win with less tuning.
  - Large datasets ($N > 200\text{k}$) or unstructured images/text from scratch — use PyTorch (`11-neural-network-models/`) with GPU support.

---

## 3. Data It Needs (Inputs & Preprocessing)
> Preprocessing pipelines live in [`../02-preprocessing-toolkit/`](../02-preprocessing-toolkit/README.md).

| Requirement | Detail | Toolkit Helper |
| :--- | :--- | :--- |
| **Task Type** | Binary, multiclass, and multilabel classification | `get_model("mlp_classifier")` |
| **Feature Types** | Dense continuous numeric or scaled OHE/embeddings | `build_preprocessor(...)` |
| **Min Data Size + Reason** | Prefer $N \ge 500\text{–}1{,}000$; small $N$ overfits unless `alpha` is large | — |
| **Scaling** | **Strictly required** — unscaled inputs saturate activations and break Adam gradients | `numeric_scaled` |
| **Native NaN** | Not supported — must impute | `SimpleImputer` in recipe |
| **Native Categoricals** | Not supported — one-hot encode | `categorical_onehot` |
| **Outlier Sensitivity** | High (large unclipped values cause huge gradient updates) | Outlier clipping + `numeric_scaled` |
| **Class Imbalance Sensitivity** | Moderate (no `class_weight` parameter in `MLPClassifier` — use resampling or threshold tuning) | Threshold tuning / resampling |
| **Multicollinearity Sensitivity** | Low–Moderate (L2 `alpha` stabilizes weights) | `alpha` |
| **High-Dim Behavior** | Good on dense embeddings; slow first layer if $d > 10\text{k}$ | — |
| **Needs Labels** | Yes | — |
| **Toolkit Recipe Name** | `numeric_scaled` or `categorical_onehot` | `build_preprocessor` |
| **Common Data Mistakes** | Forgetting `StandardScaler`; leaving `max_iter=200` (causes `ConvergenceWarning`); omitting `early_stopping=True` | `numeric_scaled` + `early_stopping=True` |

---

## 4. How to Use It (Toolkit Call)

1. Always scale features with `numeric_scaled` (or `categorical_onehot`).
2. Build the pipeline with `"mlp_classifier"` (`ml_toolkit` sets `hidden_layer_sizes=(32,), max_iter=300, random_state=42`). Enable `early_stopping=True` on $N \ge 1{,}000$.
3. Fit, inspect `loss_curve_`, and evaluate with `evaluate_classification`.

```python
from ml_toolkit import build_preprocessor, build_training_pipeline, evaluate_classification
prep = build_preprocessor("numeric_scaled", roles)
pipe = build_training_pipeline(prep, "mlp_classifier", hidden_layer_sizes=(64, 32), early_stopping=True)
pipe.fit(X_train, y_train)
metrics = evaluate_classification(y_test, pipe.predict(X_test), pipe.predict_proba(X_test))
```

---

## 5. What It Produces (Outputs & Artifacts)
- **Predictions:** `predict(X)` returns `(N,)` class labels; `predict_proba(X)` returns `(N, K)` probabilities.
- **Learned Artifacts:** `coefs_` (list of weight matrices), `intercepts_`, `loss_curve_`, `validation_scores_` (if `early_stopping=True`), `n_iter_`, `classes_`.
- **Calibration / Uncertainty:** Neural networks trained with cross-entropy are reasonably calibrated when regularized (`alpha`, `early_stopping=True`), though over-parameterized MLPs can become overconfident; check [`../13-postprocessing-toolkit/02-probability-calibration.md`](../13-postprocessing-toolkit/02-probability-calibration.md).

---

## 6. Key Hyperparameters
> Defaults verified from `scikit-learn 1.9.1` (`registry_params.json`). Note: `ml_toolkit` sets `hidden_layer_sizes=(32,), max_iter=300, random_state=42`.

| Parameter | Meaning | Default | Typical Range | Effect When Increased | Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `hidden_layer_sizes` | Neurons per hidden layer | `(100,)` | `(32,)`, `(64, 32)`, `(128, 64)` | More capacity for non-linearities, higher overfitting risk | **Tune first** |
| `alpha` | L2 weight regularization penalty | `0.0001` | `1e-4` to `1e-1` (log scale) | Stronger shrinkage, smoother boundary, lower variance | **Tune first** |
| `learning_rate_init` | Initial step size (for `adam`/`sgd`) | `0.001` | `1e-4` to `1e-2` | Faster initial descent, can diverge/oscillate if too high | Medium |
| `early_stopping` | Hold out 10% (`validation_fraction`) to stop early | `False` | `True` (recommended for $N \ge 1\text{k}$) | Prevents overfitting and speeds up training | **Tune first** |
| `max_iter` | Maximum training epochs | `200` | `300`–`1000` | Allows full convergence | Low (set $\ge 300$) |
| `activation` | Hidden layer non-linearity | `'relu'` | `'relu'`, `'tanh'`, `'logistic'` | `'relu'` avoids vanishing gradients | Low |

---

## 7. Evaluation & Diagnostics
- **Primary Metrics:** Log-loss, ROC-AUC, Accuracy/F1; see [`../14-evaluation-toolkit/00-metrics-by-task.md`](../14-evaluation-toolkit/00-metrics-by-task.md).
- **Diagnostic Checks:** Plot `loss_curve_` (should decrease smoothly) and `validation_scores_` (when `early_stopping=True`) to verify convergence without `ConvergenceWarning`.

---

## 8. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| `ConvergenceWarning` | Training hits `max_iter` before `tol` | Unscaled features or `max_iter=200` too small | Use `numeric_scaled` and `max_iter=500` + `early_stopping=True` |
| Overfitting small $N$ | High train acc, poor val acc | Too many hidden units + tiny `alpha=1e-4` | Shrink `hidden_layer_sizes`, increase `alpha`, or use `logistic_regression` |
| Variance across seeds | Different accuracy on different runs | Non-convex loss surface | Fix `random_state` or average multiple seeds |
| Imbalanced class ignored | Low minority recall | `MLPClassifier` lacks `class_weight` | Tune decision threshold ([`../13-postprocessing-toolkit/03-threshold-selection.md`](../13-postprocessing-toolkit/03-threshold-selection.md)) or resample |

---

## 9. Comparison with Nearest Alternatives

| Dimension | `MLPClassifier` | `HistGradientBoosting` (`hist_gbc`) | RBF `SVC` (`svc`) |
| :--- | :--- | :--- | :--- |
| **Scaling Needed** | Yes | No | Yes |
| **Tabular Performance** | Good on smooth continuous | Usually best on mixed tabular | Good on small/medium $N$ |
| **Native Missing/Cat** | No | Yes | No |
| **Training Determinism** | Non-convex (seed-dependent) | Deterministic given seed | Convex (unique global optimum) |

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why must input features be scaled before training an MLP?</summary>

- **Concise Answer:** Unscaled features with large magnitudes cause huge initial pre-activations (saturating `tanh`/`sigmoid` or blowing up `relu` gradients), and create elongated loss contours where gradient descent / Adam oscillates and converges poorly.
- **Go Deeper:** Weight initialization (Glorot/He) assumes unit-variance inputs.
- **Common Trap:** Scaling `X_train` and `X_test` together before splitting.
</details>

<details>
<summary>2. [Basic] Why do MLPs need non-linear activation functions like ReLU?</summary>

- **Concise Answer:** Without a non-linear activation, stacking multiple linear layers $\mathbf{W}^{(2)}(\mathbf{W}^{(1)}\mathbf{x})$ collapses algebraically into a single linear transformation $\mathbf{W}_{\text{eff}}\mathbf{x}$, which has no more expressive power than Logistic Regression.
- **Go Deeper:** ReLU ($\max(0, z)$) is piecewise linear, non-saturating for $z > 0$, and cheap to differentiate.
- **Common Trap:** Thinking deeper linear layers learn non-linear features.
</details>

<details>
<summary>3. [Intermediate] How does `alpha` differ from `early_stopping=True` for regularizing `MLPClassifier`?</summary>

- **Concise Answer:** `alpha` adds an explicit L2 penalty $\frac{\alpha}{2}\|\mathbf{W}\|_F^2$ to keep weights small throughout training, while `early_stopping=True` monitors a 10% internal validation split and halts training when validation score stops improving for `n_iter_no_change=10` epochs.
- **Go Deeper:** Using both together provides strong protection against overfitting on tabular data.
- **Common Trap:** Enabling `early_stopping=True` on a tiny dataset ($N < 200$) where holding out 10% leaves too little data.
</details>

<details>
<summary>4. [Intermediate] Why is `MLPClassifier` non-convex while Logistic Regression is convex?</summary>

- **Concise Answer:** Hidden layers introduce symmetry (permuting hidden neurons gives identical functions) and products of weights across layers, creating multiple local minima and saddle points, whereas Logistic Regression has a single layer and a strictly convex log-loss surface.
- **Go Deeper:** Adam's adaptive per-parameter learning rates and momentum help navigate saddle points reliably.
- **Common Trap:** Assuming two runs with different `random_state` will find the exact same weights.
</details>

<details>
<summary>5. [Advanced] When should you outgrow `sklearn.neural_network.MLPClassifier` and switch to PyTorch?</summary>

- **Concise Answer:** Whenever you need GPU training, custom loss functions, class/sample weighting, dropout, batch/layer normalization, learning-rate schedulers, or architectures beyond simple MLPs (CNNs, Transformers, entity embeddings for tabular categoricals).
- **Go Deeper:** See [`../11-neural-network-models/`](../11-neural-network-models/README.md) for the shared PyTorch training loop.
- **Common Trap:** Trying to force `MLPClassifier` onto 500k rows or image tensors on CPU.
</details>

---

## 11. Further Reading
- [scikit-learn MLPClassifier Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.neural_network.MLPClassifier.html)

---

**Navigation:** [Prev: 09 — LDA and QDA](./09-lda-and-qda.md) | [Module Index](./README.md) | [Next: 11 — Multiclass and Multilabel Strategies](./11-multiclass-and-multilabel-strategies.md)
