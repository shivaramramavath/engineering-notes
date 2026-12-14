# Statistical and Reconstruction Methods (Model Card)

> Classical parametric/non-parametric baselines (**Z-score**, **IQR**, **Mahalanobis distance**) and subspace/manifold reconstruction detectors (**PCA** and **Autoencoder reconstruction error**) for interpretable univariate checks and high-dimensional correlated anomalies.

| Metadata | Value |
| :--- | :--- |
| **Category** | Unsupervised / Statistical & Reconstruction Anomaly Detection |
| **Level** | Beginner–Intermediate |
| **Prerequisites** | [`../02-preprocessing-toolkit/04-outliers.md`](../02-preprocessing-toolkit/04-outliers.md), [`../13-postprocessing-toolkit/07-anomaly-score-to-alert.md`](../13-postprocessing-toolkit/07-anomaly-score-to-alert.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete (PCA toolkit call scratch-verified; PyTorch Autoencoder conceptual/unverified in `ml_toolkit`) |
| **Library Baseline** | scikit-learn 1.9.1 (`PCA`), SciPy 1.18.1, PyTorch 2.14.1, Python 3.14.0 |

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

This card covers four foundational anomaly-detection patterns that every ML engineer reaches for before or alongside tree/kernel models:

1. **Z-Score & Modified Z-Score (Univariate):**
   - **Standard Z-Score:** $z = \frac{x - \mu}{\sigma}$; flags $|z| > 3.0$. Fast and exact for Gaussian features, but $\mu$ and $\sigma$ are themselves pulled by outliers.
   - **Modified Z-Score (MAD):** $z_{\text{mod}} = \frac{0.6745 (x - \text{median}(x))}{\text{MAD}}$, where $\text{MAD} = \text{median}(|x - \text{median}(x)|)$; flags $|z_{\text{mod}}| > 3.5$. Breakdown point is 50%.
2. **Interquartile Range (IQR / Tukey Fences, Univariate):**
   - Non-parametric rule: $\text{IQR} = Q_3 - Q_1$; flags $x < Q_1 - 1.5 \cdot \text{IQR}$ or $x > Q_3 + 1.5 \cdot \text{IQR}$ (use $3.0 \cdot \text{IQR}$ for extreme outliers).
3. **Mahalanobis Distance (Multivariate Linear):**
   - $D_M(x) = \sqrt{(x - \mu)^\top \Sigma^{-1} (x - \mu)}$; captures linear correlations across features (robustly estimated by [`EllipticEnvelope`](./03-elliptic-envelope.md)).
4. **Reconstruction Error (PCA & Autoencoders, Multivariate Subspace/Manifold):**
   - Fit a bottleneck model $f_{\text{dec}}(f_{\text{enc}}(x))$ on normal data so it learns the compressed normal manifold. Anomalies lie off that manifold and suffer high reconstruction error:
     $$e(x) = \|x - \hat{x}\|_2^2 = \|x - f_{\text{dec}}(f_{\text{enc}}(x))\|_2^2$$
   - **PCA Reconstruction:** Linear bottleneck $\hat{x} = \mu + (x - \mu) W_k W_k^\top$ (fast, convex, zero hyperparameters beyond $k$).
   - **Autoencoder Reconstruction:** Non-linear MLP/neural bottleneck trained with MSE loss on clean normal data (captures curved manifolds in high dimensions).

- **How Reconstruction Detection Works (Diagram):**

```mermaid
flowchart LR
    X[Scaled Input x] --> ENC[Encoder: PCA or Neural Net]
    ENC --> Z[Low-Dim Bottleneck z]
    Z --> DEC[Decoder: Inverse Transform]
    DEC --> XH[Reconstructed x_hat]
    XH --> ERR[MSE ||x - x_hat||^2 > threshold]
```

- **Complexity:**
  - **Z-Score / IQR:** Fit $O(n d)$ (or $O(n \log n)$ for quantiles), Inference $O(d)$.
  - **PCA Reconstruction:** Fit $O(\min(n d^2, n^2 d))$ or randomized $O(n d k)$, Inference $O(d k)$.
  - **Autoencoder:** Fit $O(\text{epochs} \cdot n \cdot \text{params})$, Inference $O(\text{params})$.

### Hand-Worked Numeric Example

**Part A — Modified Z-Score vs Standard Z-Score:**
Consider sensor readings $[10, 11, 10, 12, 11, 100]$:
- Standard mean $\mu = 25.67$, $\sigma = 36.36 \implies z(100) = \frac{100 - 25.67}{36.36} = 2.04 < 3.0$ (**missed!** — the outlier inflated $\sigma$).
- Median $= 11.0$, deviations from median $= [1, 0, 1, 1, 0, 89] \implies \text{MAD} = 1.0$:
  $$z_{\text{mod}}(100) = \frac{0.6745 \times (100 - 11.0)}{1.0} = 60.03 \gg 3.5 \quad (\text{clearly flagged!})$$

**Part B — PCA Reconstruction Error:**
Suppose normal data lies on $x_1 = x_2$ with $1$-component PCA ($W_1 = [\frac{1}{\sqrt{2}}, \frac{1}{\sqrt{2}}]^\top$, $\mu = [0, 0]$):
- For $x_{\text{in}} = [2, 2]$: projection $z = 2\sqrt{2}$, reconstruction $\hat{x}_{\text{in}} = [2, 2]$, MSE $= 0.0$.
- For $x_{\text{out}} = [2, -2]$: projection $z = 0$, reconstruction $\hat{x}_{\text{out}} = [0, 0]$, MSE $= \frac{(2-0)^2 + (-2-0)^2}{2} = 4.0$ (flagged!).

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - **Z-score / IQR:** You need a fast, zero-dependency, per-feature sanity check or data-quality gate.
  - **PCA Reconstruction:** You have **high-dimensional, strongly correlated** numeric features ($d = 50$–$5{,}000$) where normal behavior lives in a lower-rank linear subspace.
  - **Autoencoder Reconstruction:** Normal data lies on a **non-linear manifold** (e.g., complex telemetry, embeddings, spectra) and you have plenty of clean normal training rows ($n \ge 5{,}000$).
- **Avoid When:**
  - **Z-score / IQR:** Anomalies are purely **multivariate** (each feature is individually normal, only their combination is anomalous).
  - **PCA / Autoencoder:** Anomalies happen to align with the top principal components (e.g., extreme magnitude scaling along the main normal axis — PCA projects them cleanly unless you also monitor latent norm $\|z\|^2$).

---

## 3. Data It Needs (Inputs & Preprocessing)
> Preprocessing pipelines live in the shared toolkit ([`../02-preprocessing-toolkit/13-building-pipelines-with-columntransformer.md`](../02-preprocessing-toolkit/13-building-pipelines-with-columntransformer.md)) — do not duplicate boilerplate here.

| Requirement | Detail | Toolkit Helper |
| :--- | :--- | :--- |
| **Task Type** | Unsupervised (Z-score/IQR/PCA) or semi-supervised novelty detection (Autoencoder) | `get_model("pca")` / `anomaly_alerts` |
| **Feature Types** | Continuous numeric features (categoricals only after dense encoding) | `build_preprocessor` |
| **Minimum Data Size + Reason** | Z-score/IQR: $\ge 30$; PCA: $n > n_{\text{components}}$; Autoencoder: $\ge 5{,}000$ clean normal rows to avoid memorizing noise | — |
| **Feature Scaling** | **Required** for PCA, Mahalanobis, and Autoencoders (`StandardScaler` so all features contribute equally to MSE) | `StandardScaler` |
| **Native NaN Handling** | Not supported natively; impute before scoring (or flag missingness separately via `missing_rate_delta`) | `SimpleImputer` |
| **Native Categoricals** | Not supported natively; encode numerically first | `OneHotEncoder` / `OrdinalEncoder` |
| **Outlier Sensitivity** | **High** for standard Z-score & un-robust PCA; **Low** for IQR & Modified Z-score (MAD) | Use MAD/IQR or clean `X_train` |
| **Class Imbalance Sensitivity** | Designed for rare anomalies; reconstruction models assume `X_train` is mostly normal ($< 5\%$ contamination) | — |
| **Multicollinearity Sensitivity** | **Beneficial** for PCA/Autoencoders (correlation is what creates the low-rank manifold!); **Harmful** for raw Mahalanobis ($\Sigma$ singular) | PCA / `StandardScaler` |
| **High-Dimensional Behavior** | **Strong** for PCA/Autoencoder reconstruction; **Weak** for univariate Z-score (multiple-testing false positives) | Bonferroni / FDR or PCA |
| **Needs Labels** | No (`fit(X)` only) | — |
| **Toolkit Recipe Name** | `pca` + `anomaly_alerts` (Autoencoder is custom PyTorch, not in `ml_toolkit` registry) | `get_model("pca")`, `anomaly_alerts` |
| **Common Data Mistakes** | Using standard Z-score on skewed data (flags valid right tail); forgetting `StandardScaler` before PCA MSE; making Autoencoder bottleneck too wide | `PowerTransformer`, `StandardScaler` |

---

## 4. How to Use It (Toolkit Call)
> **Rule:** At most one 5-line call using the shared model registry / postprocessing toolkit.

1. Scale numeric features with `StandardScaler` so MSE treats all features equally.
2. Fit a bottleneck `pca` model (`n_components` chosen to retain ~85–95% variance) on normal training data.
3. Compute per-row reconstruction MSE between `X_test` and `pca.inverse_transform(pca.transform(X_test))`.
4. Pass `-recon_err` (so lower = more anomalous, matching `ml_toolkit` convention) to `anomaly_alerts`.
5. For non-linear manifolds, replace `pca` with a PyTorch Autoencoder (unverified in `ml_toolkit`; custom `nn.Module` required).

```python
from ml_toolkit import get_model, anomaly_alerts
pca = get_model("pca", n_components=2).fit(X_train)
recon_err = ((X_test - pca.inverse_transform(pca.transform(X_test))) ** 2).mean(axis=1)
alerts = anomaly_alerts(-recon_err, quantile_cutoff=0.10)
```

**Observed Output (scratch-verified):**
```text
alerts_last2: [True, True] err_range: 0.032 to 10.404
```

---

## 5. What It Produces (Outputs & Artifacts)
- **Predictions:**
  - Continuous anomaly score: $|z|$, $|z_{\text{mod}}|$, $D_M^2(x)$, or reconstruction MSE $\|x - \hat{x}\|_2^2$ (higher = more anomalous; negate when passing to `anomaly_alerts`).
  - **Per-feature attribution for free:** In Z-score, IQR, PCA, and Autoencoders, the squared residual $(x_j - \hat{x}_j)^2$ immediately tells operators *which feature(s)* caused the alert.
- **Fitted Attributes (`PCA`):** `components_`, `explained_variance_ratio_`, `mean_`, `n_components_`.
- **Postprocessing:** Use [`../13-postprocessing-toolkit/07-anomaly-score-to-alert.md`](../13-postprocessing-toolkit/07-anomaly-score-to-alert.md) (`anomaly_alerts`, `top_k_indices`) to convert continuous errors into operational alerts.

---

## 6. Key Hyperparameters

| Parameter | Meaning | Default | Typical Range | Effect When Increased | Tune-First Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `z_thresh` (Z-score / MAD) | Standard-deviation cutoff for flagging tails | `3.0` (Z) / `3.5` (MAD) | `2.5`–`4.0` | Fewer alerts (lower false-positive rate, lower recall) | **High** |
| `iqr_multiplier` (IQR) | Fence multiplier $k$ in $Q_3 + k \cdot \text{IQR}$ | `1.5` (mild) / `3.0` (extreme) | `1.5`–`3.0` | Wider normal interval; fewer alerts | **High** |
| `n_components` (`PCA`) | Number of latent components retained | `None` (toolkit: `2`) | `2`–`0.95` (variance) | Lower reconstruction error on normal data; if too high, model reconstructs anomalies too! | **High** |
| `bottleneck_dim` (Autoencoder) | Latent layer width (custom PyTorch) | — (architecture choice) | `2`–`32` ($\ll d$) | Higher capacity; risks "identity mapping" that reconstructs anomalies | **High** |
| `quantile_cutoff` (`anomaly_alerts`) | Fraction of lowest-scoring rows flagged | `0.05` | `0.005`–`0.10` | Flags more rows as anomalies | **High** |

---

## 7. Evaluation & Diagnostics
- **Primary Metrics:** PR-AUC (`average_precision_score(y_true, recon_err)`) and Recall@K when labeled anomalies exist. See [`../14-evaluation-toolkit/00-metrics-by-task.md`](../14-evaluation-toolkit/00-metrics-by-task.md).
- **Diagnostic Checks:**
  - For **PCA**, inspect `explained_variance_ratio_.cumsum()` — pick `n_components` at the elbow (e.g., 85–95% variance), leaving 5–15% residual variance to catch off-manifold anomalies.
  - For **Autoencoders**, verify validation MSE on held-out *normal* data vs known *anomalies*; if both have near-zero MSE, the bottleneck is too wide or over-parameterized.

---

## 8. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| **Masking in standard Z-score** | Extreme outliers get $|z| < 3$ | Outliers inflate sample mean $\mu$ and std $\sigma$ | Use Modified Z-score (median + MAD) or IQR |
| **Multiple-testing explosion** | Almost every row flagged in high-$d$ Z-score | With $d=100$ independent normal features, $P(\text{any } |z_j| > 3) \approx 24\%$ | Use multivariate `PCA` reconstruction or Mahalanobis distance |
| **PCA blind to in-subspace outliers** | Extreme point along PC1 has zero reconstruction error | Point lies *on* the principal subspace, just far from the origin | Combine reconstruction error with latent Mahalanobis norm $\sum_k (z_k^2 / \lambda_k)$ |
| **Autoencoder identity collapse** | Anomalies reconstructed with low MSE | Bottleneck too wide or trained too long without regularization | Shrink bottleneck, add L2 weight decay or denoising noise |

---

## 9. Comparison with Nearest Alternatives

| Dimension | Z-Score / IQR | PCA Reconstruction | Autoencoder Reconstruction | Isolation Forest |
| :--- | :--- | :--- | :--- | :--- |
| **Multivariate Correlations** | **None** (univariate) | **Linear** subspace | **Non-linear** manifold | Axis-aligned splits |
| **Feature-Level Explanation** | **Exact** | **Exact** ($(x_j - \hat{x}_j)^2$) | **Exact** ($(x_j - \hat{x}_j)^2$) | Approximate (SHAP) |
| **High-Dim ($d > 100$)** | Poor (false positives) | **Strong** | **Strong** | Moderate |
| **Training Cost** | $O(n d)$ | Fast $O(n d k)$ | Slow (GPU/epochs) | Fast $O(T \psi \log \psi)$ |
| **Handles Multi-Modal Normal Data** | Poor | Moderate | **Strong** | Strong |

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why is Modified Z-score (using median and MAD) preferred over standard Z-score for anomaly detection?</summary>

- **Concise Answer:** Standard mean and standard deviation are heavily skewed by extreme outliers (causing **masking**), whereas median and MAD have a 50% breakdown point and remain stable even when outliers are extreme.
- **Go Deeper:** The constant `0.6745` scales MAD so that for a standard normal distribution, $\mathbb{E}[\text{MAD} / 0.6745] = \sigma$.
- **Common Trap:** Using standard `(x - mean) / std` to *detect* the very outliers that are corrupting `mean` and `std`.
</details>

<details>
<summary>2. [Basic] Why does univariate Z-score fail on multivariate data even when features are Gaussian?</summary>

- **Concise Answer:** Univariate Z-score checks each feature independently and misses **correlation-breaking anomalies** (points that sit inside each marginal range but violate the joint relationship), and suffers from multiple-testing false positives as $d$ grows.
- **Go Deeper:** At $d = 100$ independent features, the probability that at least one feature exceeds $|z| > 3$ by pure chance is $1 - 0.9973^{100} \approx 23.7\%$.
- **Common Trap:** Running 50 independent IQR rules and taking their logical OR without adjusting thresholds.
</details>

<details>
<summary>3. [Intermediate] How does PCA detect anomalies, and what type of anomaly can it miss?</summary>

- **Concise Answer:** PCA projects data onto the top $k$ principal components and flags points with large **reconstruction error** $\|x - \hat{x}\|_2^2$ (off-manifold anomalies); however, it can miss **in-subspace outliers** that lie along the top $k$ components at extreme distance from the mean.
- **Go Deeper:** Combining reconstruction error (residual subspace) with Hotelling's $T^2$ ($\sum_{i=1}^k z_i^2 / \lambda_i$, principal subspace) covers both orthogonal and in-subspace anomalies.
- **Common Trap:** Setting `n_components` so high (e.g. 99.9% variance) that PCA reconstructs noise and anomalies alike.
</details>

<details>
<summary>4. [Intermediate] What happens if an Autoencoder's bottleneck is too large when trained for anomaly detection?</summary>

- **Concise Answer:** It learns a near-identity mapping that reconstructs both normal points and unseen anomalies with low MSE, destroying anomaly separation.
- **Go Deeper:** Regularization techniques such as **Denoising Autoencoders** (corrupting inputs with Gaussian/masking noise) or **Variational Autoencoders (VAEs)** (KL penalty on latent space) prevent identity collapse even with expressive decoders.
- **Common Trap:** Evaluating an anomaly autoencoder solely by minimizing training MSE—lower MSE on anomalies is actually *worse* for detection!
</details>

<details>
<summary>5. [Advanced] Why are reconstruction-based methods especially useful for root-cause analysis in production?</summary>

- **Concise Answer:** Because reconstruction error decomposes additively across features ($e(x) = \sum_{j=1}^d (x_j - \hat{x}_j)^2$), engineers can immediately rank which specific sensor or column contributed most to an anomaly alert.
- **Go Deeper:** Unlike black-box kernel or tree scores that require post-hoc Shapley approximations, feature-wise squared residuals are exact, $O(d)$, and available on every single prediction.
- **Common Trap:** Forgetting to standardize features before computing MSE—without `StandardScaler`, the feature with the largest raw units will always dominate the attribution.
</details>

---

## 11. Further Reading
- [scikit-learn `PCA` Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.decomposition.PCA.html)
- [scikit-learn Novelty and Outlier Detection Guide](https://scikit-learn.org/stable/modules/outlier_detection.html)
- Chandola, V., Banerjee, A., & Kumar, V. (2009). *Anomaly Detection: A Survey*. ACM Computing Surveys.

---

**Navigation:** [Module Index](./README.md) | [Prev: Elliptic Envelope](./03-elliptic-envelope.md) | [Track Index](../README.md)
