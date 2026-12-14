# MLP for Tabular Data (Model Card)

> A PyTorch Multi-Layer Perceptron with LayerNorm, ReLU/GELU, Dropout, and optional categorical entity embeddings for tabular regression and classification when `sklearn.MLPClassifier` is outgrown.

| Metadata | Value |
| :--- | :--- |
| **Category** | Deep Learning — Tabular Feedforward Network |
| **Level** | Intermediate |
| **Prerequisites** | [`00-training-loop-toolkit.md`](./00-training-loop-toolkit.md), [`../05-classification-models/10-mlp-classifier.md`](../05-classification-models/10-mlp-classifier.md) |
| **Time to Read** | 20 minutes |
| **Status** | Complete (verified against `PyTorch 2.14.1+cpu`) |
| **Library Baseline** | `PyTorch 2.14.1+cpu` (`torch.nn.Linear`, `LayerNorm`, `Dropout`, `Embedding`) |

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
- **Core Idea:** A tabular MLP maps scaled continuous features $\mathbf{x}_{\text{num}} \in \mathbb{R}^d$ (optionally concatenated with learned entity embeddings $\mathbf{e}_j = \mathbf{E}_j[c_j]$ for high-cardinality categoricals) through stacked `Linear -> LayerNorm -> Activation -> Dropout` blocks to predict logits or continuous targets:
  $$\mathbf{h}^{(\ell)} = \text{Dropout}\!\left(\phi\!\left(\text{LayerNorm}\!\left(\mathbf{W}^{(\ell)}\mathbf{h}^{(\ell-1)} + \mathbf{b}^{(\ell)}\right)\right)\right)$$
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    N["Scaled Numeric Features"] --> C["Concatenate"]
    CAT["Categorical IDs -> nn.Embedding"] --> C
    C --> B["Linear -> LayerNorm -> GELU -> Dropout"]
    B --> H["Output Linear Head"]
    H --> L["CrossEntropy / MSE Loss"]
    L -->|"AdamW + nn_loop.py"| B
```

- **Hand-Worked Numeric Example (2-Layer MLP Forward Pass):** Suppose $\mathbf{x} = [1.5, -0.5]^\top$, $\mathbf{W}^{(1)} = \begin{bmatrix} 1.0 & 2.0 \\ -1.0 & 1.0 \end{bmatrix}$, $\mathbf{b}^{(1)} = [0, 0]^\top$, ReLU activation, and output $\mathbf{w}^{(2)} = [0.8, -0.4]^\top, b^{(2)} = 0.1$:
  1. Hidden pre-activations: $z_1 = 1.0(1.5) + 2.0(-0.5) = 0.5$, $z_2 = -1.0(1.5) + 1.0(-0.5) = -2.0$.
  2. ReLU: $h_1 = \max(0, 0.5) = 0.5$, $h_2 = \max(0, -2.0) = 0.0$.
  3. Output logit: $\hat{y} = 0.8(0.5) + (-0.4)(0.0) + 0.1 = 0.50$. For binary classification, $\hat{p} = \sigma(0.50) \approx 0.622$.
- **Complexity:** Training $O(E \cdot N \cdot \sum_\ell d_{\ell-1} d_\ell)$, Inference $O(\sum_\ell d_{\ell-1} d_\ell)$ per sample, Memory $O(B \cdot d_{\max} + \text{params})$.

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - Large tabular datasets ($N \ge 50\text{k}$) where GPU batching, custom losses (e.g., quantile/Huber/focal), or multi-task heads are needed.
  - Tabular inputs are fused with image/text embeddings in a joint end-to-end network.
  - High-cardinality categoricals benefit from learned `nn.Embedding` vectors instead of sparse one-hot encoding.
- **Avoid When:**
  - Standard small-to-medium heterogeneous tabular data ($N < 50\text{k}$) — `hist_gbc`, `lgbm_classifier`, or `xgb_classifier` almost always achieve higher accuracy with less tuning.
  - You only need a quick CPU baseline without custom layers — use `mlp_classifier` ([`../05-classification-models/10-mlp-classifier.md`](../05-classification-models/10-mlp-classifier.md)).

---

## 3. Data It Needs (Inputs & Preprocessing)
> Preprocessing pipelines live in [`../02-preprocessing-toolkit/`](../02-preprocessing-toolkit/README.md).

| Requirement | Detail | Toolkit Helper |
| :--- | :--- | :--- |
| **Task Type** | Tabular regression, binary, multiclass, or multi-output | `nn.MSELoss` / `nn.CrossEntropyLoss` |
| **Feature Types** | Dense `float32` numeric tensors + optional `int64` categorical IDs | `build_preprocessor` + `torch.tensor` |
| **Min Data Size + Reason** | Prefer $N \ge 5{,}000$; small tabular $N$ overfits compared to GBDTs | — |
| **Scaling** | **Strictly required** — `StandardScaler` or `QuantileTransformer` on numeric columns | `numeric_scaled` |
| **Native NaN** | Not supported — impute and optionally add missingness indicator columns | `SimpleImputer` in recipe |
| **Native Categoricals** | Not native — use `OrdinalEncoder` + `nn.Embedding` or one-hot | `categorical_ordinal` / `categorical_onehot` |
| **Outlier Sensitivity** | High — extreme values blow up first-layer activations and gradients | Clipping / `RobustScaler` |
| **Class Imbalance Sensitivity** | Moderate–High — pass `pos_weight` to `BCEWithLogitsLoss` or `weight` to `CrossEntropyLoss` | Class weights / threshold tuning |
| **Multicollinearity Sensitivity** | Low–Moderate — `AdamW` weight decay stabilizes correlated features | `weight_decay` |
| **High-Dim Behavior** | Scales linearly in input width $d$; use bottleneck first layer if $d > 5\text{k}$ | — |
| **Needs Labels** | Yes (supervised) | — |
| **Toolkit Recipe Name** | `numeric_scaled` (then cast to `torch.float32`) | `build_preprocessor` |
| **Common Data Mistakes** | Feeding `float64` or unscaled columns; leaking `StandardScaler` across splits; applying `softmax` before `CrossEntropyLoss` | `numeric_scaled` + `nn_loop.py` |

---

## 4. How to Use It (Toolkit Call)
1. Preprocess numeric features with `numeric_scaled` (fit on train only) and wrap train/val arrays in `TensorDataset` + `DataLoader`.
2. Define a compact `nn.Sequential` (or `nn.Module`) with `Linear -> LayerNorm -> ReLU/GELU -> Dropout`.
3. Train and evaluate using `seed_everything`, `train_epoch`, `eval_epoch`, and `EarlyStopping` from [`00-training-loop-toolkit.md`](./00-training-loop-toolkit.md).

```python
from nn_loop import seed_everything, train_epoch, eval_epoch
seed_everything(42)
model = nn.Sequential(nn.Linear(20, 64), nn.LayerNorm(64), nn.ReLU(), nn.Dropout(0.2), nn.Linear(64, 2))
loss = train_epoch(model, train_loader, nn.CrossEntropyLoss(), torch.optim.AdamW(model.parameters(), lr=1e-3, weight_decay=1e-4))
val_loss, val_acc = eval_epoch(model, val_loader, nn.CrossEntropyLoss())
```

---

## 5. What It Produces (Outputs & Artifacts)
- **Predictions:** Raw logits `(B, C)` for classification (apply `torch.softmax(logits, dim=-1)` at inference) or `(B, 1)` continuous predictions for regression.
- **Learned Artifacts:** `model.state_dict()` containing layer weights/biases, `LayerNorm` affine parameters, and optional `Embedding.weight` lookup tables.
- **Calibration / Uncertainty:** Over-parameterized MLPs can be overconfident; apply temperature scaling or isotonic calibration on validation logits ([`../13-postprocessing-toolkit/02-probability-calibration.md`](../13-postprocessing-toolkit/02-probability-calibration.md)).

---

## 6. Key Hyperparameters
> Defaults verified against `PyTorch 2.14.1+cpu` (`nn.Linear`, `nn.Dropout`, `torch.optim.AdamW`).

| Parameter | Meaning | Default | Typical Range | Effect When Increased | Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `lr` (`AdamW`) | Step size for adaptive gradient updates | `0.001` | `1e-4` to `3e-3` | Faster early descent; instability/divergence if too large | **Tune first** |
| `hidden_dim` / depth | Width and number of hidden blocks | — | Width `64`–`512`, Depth `2`–`5` | Higher capacity; more overfitting and latency | **Tune first** |
| `Dropout(p)` | Fraction of activations zeroed during training | `0.5` | `0.1` to `0.5` | Stronger regularization; underfitting if too high | **Tune first** |
| `weight_decay` (`AdamW`) | Decoupled L2 weight shrinkage | `0.01` | `1e-5` to `1e-2` | Smaller weights, smoother decision surface | Medium |
| `batch_size` (`DataLoader`) | Samples per gradient step | `1` | `64` to `1024` | Cleaner gradients, faster epoch, less implicit noise | Medium |
| `max_grad_norm` (`nn_loop`) | Gradient norm clipping threshold | `1.0` | `0.5` to `5.0` | Prevents gradient spikes; slows large updates if tiny | Low |

---

## 7. Evaluation & Diagnostics
- **Primary Metrics:** Log-loss / ROC-AUC (classification) or RMSE / MAE (regression); see [`../14-evaluation-toolkit/00-metrics-by-task.md`](../14-evaluation-toolkit/00-metrics-by-task.md).
- **Diagnostic Checks:** Plot train vs. val loss per epoch; if train loss drops while val loss rises, increase `Dropout`, `weight_decay`, or trigger `EarlyStopping`.

---

## 8. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| Unscaled tabular inputs | Loss stays `NaN` or plateaus immediately | Large feature magnitudes saturate gradients | Fit `StandardScaler` / `QuantileTransformer` on train split |
| Double softmax | Accuracy stuck near random chance | Applying `nn.Softmax()` before `nn.CrossEntropyLoss()` | Output raw logits; `CrossEntropyLoss` includes `log_softmax` |
| `BatchNorm1d` with batch size 1 | `ValueError` on last partial batch | Batch variance undefined for 1 sample | Use `LayerNorm` or `drop_last=True` |
| Ignoring tree baselines | Weeks tuning an MLP that loses to default LightGBM | Inductive bias of MLPs is smooth, not axis-aligned | Benchmark `lgbm_classifier` / `hist_gbc` first |

---

## 9. Comparison with Nearest Alternatives

| Dimension | PyTorch Tabular MLP | `sklearn.MLPClassifier` | `LightGBM` / `HistGBC` |
| :--- | :--- | :--- | :--- |
| **Custom Losses / Multi-Modal** | Full flexibility | Fixed losses, dense only | Limited to built-in objectives |
| **GPU & Mini-Batch Scaling** | Native (`DataLoader` + CUDA) | CPU-only | CPU/GPU histogram |
| **Small/Medium Tabular Accuracy** | Moderate (needs tuning) | Moderate | **Highest out of the box** |
| **Native Missing/Categoricals** | Needs imputation + embeddings | Needs imputation + OHE | Native |

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why do gradient boosted trees usually beat MLPs on tabular data?</summary>

- **Concise Answer:** Decision trees naturally learn axis-aligned splits, handle unscaled skewed features, ignore uninformative columns, and natively process missing values, whereas MLPs are rotation-invariant smooth approximators that struggle with sharp threshold boundaries and irrelevant features.
- **Go Deeper:** On smooth continuous manifolds or multi-modal embeddings, MLPs close the gap.
- **Common Trap:** Assuming deeper neural nets automatically beat tree ensembles on 10k-row CSVs.
</details>

<details>
<summary>2. [Basic] Why use <code>LayerNorm</code> instead of <code>BatchNorm1d</code> in modern tabular MLPs?</summary>

- **Concise Answer:** `LayerNorm` normalizes across the feature dimension per sample, so it behaves identically at any batch size (even `batch_size=1` at inference) and avoids train/eval running-statistic drift.
- **Go Deeper:** `BatchNorm1d` can crash if the final training batch has size 1.
- **Common Trap:** Forgetting `model.eval()` when using `BatchNorm1d`.
</details>

<details>
<summary>3. [Intermediate] How do entity embeddings improve categorical handling over one-hot encoding?</summary>

- **Concise Answer:** An `nn.Embedding(num_categories, emb_dim)` maps each category ID to a dense learnable vector of size `emb_dim` (typically $\min(50, \lceil K/2 \rceil)$), capturing semantic similarity between categories while avoiding sparse $K$-wide matrices for high-cardinality columns.
- **Go Deeper:** Reserve index `0` for unseen/unknown categories at inference time.
- **Common Trap:** Using `nn.Embedding` on a feature with only 2–3 categories where one-hot is simpler and exact.
</details>

<details>
<summary>4. [Intermediate] How does <code>AdamW</code> differ from <code>Adam</code> with L2 penalty?</summary>

- **Concise Answer:** `Adam` mixes the L2 gradient into adaptive first/second moment estimates (scaling regularization inversely with gradient variance), whereas `AdamW` decouples weight decay from the gradient update, applying uniform shrinkage $\theta \leftarrow (1 - \eta\lambda)\theta$.
- **Go Deeper:** Decoupled weight decay makes `lr` and `weight_decay` tune more independently.
- **Common Trap:** Passing `weight_decay=0.01` to classic `Adam` expecting identical behavior to `AdamW`.
</details>

<details>
<summary>5. [Advanced] Why can numerical feature embeddings (e.g., periodic/piecewise-linear encodings) boost tabular MLPs?</summary>

- **Concise Answer:** Standard `Linear` layers struggle to represent high-frequency or sharp threshold functions of a single scalar feature; projecting each scalar through learned periodic (Fourier) or piecewise-linear bins gives the MLP tree-like local sensitivity.
- **Go Deeper:** This is a core idea behind modern tabular deep learning architectures (e.g., Gorishniy et al.).
- **Common Trap:** Adding complex embeddings before verifying data leakage and baseline GBDT performance.
</details>

---

## 11. Further Reading
- [PyTorch `torch.nn` Documentation](https://pytorch.org/docs/stable/nn.html)
- [Shared Training Loop (`nn_loop.py`)](./00-training-loop-toolkit.md)

---

**Navigation:** [Prev: 00 — Training Loop Toolkit](./00-training-loop-toolkit.md) | [Module Index](./README.md) | [Next: 02 — CNN for Images](./02-cnn-for-images.md)
