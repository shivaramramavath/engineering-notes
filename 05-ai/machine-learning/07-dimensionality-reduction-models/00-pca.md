# Principal Component Analysis — `pca` (Model Card)

> Linear, unsupervised orthogonal projection that finds directions of maximum variance to compress correlated features into uncorrelated principal components.

| Metadata | Value |
| :--- | :--- |
| **Category** | Dimensionality Reduction (Linear, Unsupervised) |
| **Level** | Beginner |
| **Prerequisites** | [01-foundations](../01-foundations/README.md), [02-preprocessing-toolkit](../02-preprocessing-toolkit/05-scaling-and-transforms.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete (verified in `E:\Learning\ML-scratch`) |
| **Library Baseline** | scikit-learn `1.9.1` (`sklearn.decomposition.PCA`) |

---

## Table of Contents
1. [What It Is](#1-what-it-is)
2. [When to Use (and When NOT to Use)](#2-when-to-use-and-when-not-to-use)
3. [Data It Needs (Inputs & Preprocessing)](#3-data-it-needs-inputs--preprocessing)
4. [How to Use It (Toolkit Call)](#4-how-to-use-it-toolkit-call)
5. [What It Produces (Outputs & Artifacts)](#5-what-it-produces-outputs--artifacts)
6. [Key Hyperparameters](#6-key-hyperparameters)
7. [Hand-Worked Numeric Example](#7-hand-worked-numeric-example)
8. [Evaluation & Diagnostics](#8-evaluation--diagnostics)
9. [Pitfalls & Failure Modes](#9-pitfalls--failure-modes)
10. [Comparison with Nearest Alternatives](#10-comparison-with-nearest-alternatives)
11. [Interview Questions](#11-interview-questions)
12. [Further Reading](#12-further-reading)

---

## 1. What It Is
- **Core Idea:** PCA centers the feature matrix $X \in \mathbb{R}^{n \times p}$ and rotates the coordinate system to orthogonal axes (principal components) ordered by how much variance they capture. Keeping the top $k < p$ components minimizes the squared reconstruction error $\|X - \hat{X}\|_F^2$ among all rank-$k$ linear projections.
- **Mathematical Objective:** For centered $X$, the $j$-th unit loading vector $w_j$ solves:
  $$\max_{\|w\|=1} w^\top \Sigma w \quad \text{subject to } w^\top w_i = 0 \;\forall i < j, \quad \Sigma = \frac{1}{n-1} X^\top X$$
  Equivalently, via Singular Value Decomposition $X = U S V^\top$, the principal axes are columns of $V$ and the projected scores are $Z_k = U_k S_k = X V_k$.
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    X[Scaled & Centered X] --> SVD[SVD / Covariance Eigendecomposition]
    SVD --> V[Top-k Orthogonal Axes V_k]
    V --> Z[Projected Scores Z = X V_k]
```

- **Complexity:** Exact full SVD takes $O(\min(n p^2, n^2 p))$ time; randomized truncated SVD (`svd_solver='randomized'`) takes $O(n p k)$ time; inference (`.transform()`) takes $O(n p k)$; memory is $O(p k)$ for storing `components_`.

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - Features are strongly correlated and you want uncorrelated inputs for linear models, SVMs, or k-NN.
  - You want fast, deterministic, invertible linear compression (`inverse_transform`) or noise filtering.
  - You need a quick exploratory 2D/3D projection before trying non-linear manifold methods.
- **Avoid When:**
  - Data is a large **sparse** matrix (e.g., TF-IDF) — centering destroys sparsity; use [`TruncatedSVD`](./01-kernel-pca-and-svd.md) instead.
  - Discriminative signal lives in low-variance directions or non-linear manifolds (e.g., concentric circles) — use [`LDA`](./04-lda-as-reduction.md) or [`KernelPCA`](./01-kernel-pca-and-svd.md).
  - You need sparse, human-interpretable feature subsets — PCA creates dense linear combinations of all $p$ features.

---

## 3. Data It Needs (Inputs & Preprocessing)
> Preprocessing pipelines live in [`02-preprocessing-toolkit`](../02-preprocessing-toolkit/13-building-pipelines-with-columntransformer.md) — do not duplicate boilerplate here.

| Requirement | Detail | Toolkit Helper / Guidance |
| :--- | :--- | :--- |
| **Task Type** | Unsupervised dimensionality reduction (or pipeline preprocessing step) | `model_key="pca"` |
| **Feature Types** | Dense numeric continuous features | Numeric columns only |
| **Minimum Data Size & Reason** | $n > p$ preferred for stable covariance estimation; works when $p > n$ via SVD | — |
| **Feature Scaling** | **Required** (unless all features share identical units and scale) | `StandardScaler` (`numeric_scaled`) |
| **Native `NaN` Handling** | Not supported — raises `ValueError` | `SimpleImputer(strategy="median")` |
| **Native Categorical Handling** | Not supported — encode to numeric first | `OneHotEncoder` (`categorical_onehot`) |
| **Outlier Sensitivity** | **High** — squared-error objective lets extreme outliers pull principal axes | Clip/winsorize or `RobustScaler` |
| **Class Imbalance Sensitivity** | N/A (unsupervised), though majority-group variance dominates axes | — |
| **Multicollinearity Sensitivity** | **Beneficial** — specifically designed to collapse collinear features | — |
| **High-Dimensional Behavior ($p \gg n$)** | Valid via SVD; at most $\min(n-1, p)$ non-zero components | Use `svd_solver="randomized"` |
| **Needs Labels?** | No (unsupervised) | — |
| **Toolkit Recipe Name** | `numeric_scaled` (or `categorical_onehot` if categoricals exist) | `build_preprocessor("numeric_scaled", roles)` |
| **Common Data Mistakes** | Fitting PCA on unscaled features (e.g., age vs. income in dollars), or fitting before `train_test_split` | Fit inside `Pipeline` on train split |

---

## 4. How to Use It (Toolkit Call)
1. Split your dataset into train and test sets (`02-preprocessing-toolkit/02-splitting-strategies.md`).
2. Build a `numeric_scaled` preprocessor so missing values are imputed and features are standardized to zero mean and unit variance.
3. Instantiate `pca` via `get_model("pca", n_components=2)` (or pass a float like `0.95` to retain 95% of variance).
4. Fit the pipeline on `X_train` only, then call `.transform(X_test)` to project held-out data into the same component space.
5. Inspect `explained_variance_ratio_` to verify how much information each component retains.

```python
from sklearn.datasets import load_iris
from ml_toolkit import get_model

X, _ = load_iris(return_X_y=True)
pca = get_model("pca", n_components=2).fit(X)
print(pca.explained_variance_ratio_.round(4))
```

**Observed Output (scratch-verified):**
```text
[0.9246 0.0531]
```

---

## 5. What It Produces (Outputs & Artifacts)
- **Transform Output:** `Z = pca.transform(X)` returns a dense `np.ndarray` of shape `(n_samples, n_components_)` containing orthogonal component scores.
- **Inverse Reconstruction:** `pca.inverse_transform(Z)` maps scores back to `(n_samples, n_features)` for denoising or reconstruction-error checks.
- **Fitted Attributes:**
  - `components_`: shape `(n_components_, n_features)` — principal axes (unit eigenvectors).
  - `explained_variance_`: variance captured by each component.
  - `explained_variance_ratio_`: fraction of total variance per component.
  - `mean_`: per-feature training mean subtracted before projection.
- **Downstream Connection:** Feed `Z` into classifiers/regressors or cluster profilers; see [`13-postprocessing-toolkit`](../13-postprocessing-toolkit/README.md) for downstream output handling.

---

## 6. Key Hyperparameters

| Parameter | Meaning | Default (`registry_params.json`) | Typical Range | Effect When Increased | Tune-First Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `n_components` | Number of components (int) or variance fraction (float in `(0, 1)`) | `None` (toolkit default: `2`) | `2`–`50` or `0.85`–`0.99` | Retains more variance & lowers reconstruction error; increases downstream dims | **1 (High)** |
| `whiten` | Scale components to unit variance ($Z / \sqrt{\lambda_j}$) | `False` | `False`, `True` | Equalizes variance across components; can amplify noise in tiny-variance axes | **2 (Medium)** |
| `svd_solver` | SVD backend (`'auto'`, `'full'`, `'covariance_eigh'`, `'arpack'`, `'randomized'`) | `'auto'` | `'auto'`, `'randomized'` | `'randomized'` speeds up large $n, p$ with small $k$ at slight approximation cost | **3 (Low)** |
| `iterated_power` | Power iterations for `'randomized'` solver | `'auto'` | `3`–`10` | Improves accuracy of randomized singular vectors; slower fit | **4 (Low)** |
| `tol` | Singular value tolerance for `'arpack'` solver | `0.0` | `0.0`–`1e-4` | Relaxes convergence precision for faster ARPACK convergence | **4 (Low)** |

---

## 7. Hand-Worked Numeric Example
Suppose we have $n = 3$ centered 2D observations:
$$X = \begin{bmatrix} -2 & -2 \\ 0 & 0 \\ 2 & 2 \end{bmatrix}$$
1. **Covariance matrix** ($\Sigma = \frac{1}{n-1} X^\top X$):
   $$\Sigma = \frac{1}{2} \begin{bmatrix} 8 & 8 \\ 8 & 8 \end{bmatrix} = \begin{bmatrix} 4 & 4 \\ 4 & 4 \end{bmatrix}$$
2. **Eigenvalues** ($\det(\Sigma - \lambda I) = (4 - \lambda)^2 - 16 = \lambda(\lambda - 8) = 0$):
   $$\lambda_1 = 8, \quad \lambda_2 = 0$$
3. **Explained variance ratio:**
   $$\text{EVR}_1 = \frac{8}{8 + 0} = 1.0, \quad \text{EVR}_2 = 0.0$$
4. **First principal axis:** Solving $(\Sigma - 8I)v_1 = 0$ gives $v_1 = \frac{1}{\sqrt{2}} \begin{bmatrix} 1 \\ 1 \end{bmatrix}$.
5. **1D Projection ($k = 1$):**
   $$Z = X v_1 = \begin{bmatrix} -2\sqrt{2} \\ 0 \\ 2\sqrt{2} \end{bmatrix} \approx \begin{bmatrix} -2.828 \\ 0 \\ 2.828 \end{bmatrix}$$
   Reconstructing $\hat{X} = Z v_1^\top$ recovers $X$ **exactly** (zero reconstruction error) because all points lie on the $45^\circ$ line.

---

## 8. Evaluation & Diagnostics
- **Primary Metrics:** Cumulative `explained_variance_ratio_` (target e.g. $\ge 90\%$) and Mean Squared Reconstruction Error $\|X - \text{inverse\_transform}(Z)\|_F^2 / (n p)$.
- **Downstream Proxy:** Always evaluate downstream CV score (e.g., classification F1 or regression RMSE from [`14-evaluation-toolkit`](../14-evaluation-toolkit/00-metrics-by-task.md)) when using PCA as a preprocessing step.
- **Diagnostic Checks:** Plot the **scree plot** (`explained_variance_ratio_` vs. component index) to look for an "elbow", and inspect outlier scores in PC1–PC2 space.

---

## 9. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| **Unscaled features** | PC1 aligns almost 100% with one large-unit column (e.g., salary) | Covariance maximizes raw variance, not correlation | Standardize with `StandardScaler` first |
| **Data leakage** | Inflated CV scores | Fitting PCA on full dataset before `train_test_split` | Put PCA inside `Pipeline` and fit on train only |
| **High-variance noise** | Downstream model accuracy drops after PCA | Uninformative features had high variance; label signal lived in small PCs | Use supervised reduction (`LDA`) or tune `n_components` via CV |
| **Outlier distortion** | PC1 points directly toward 1–2 extreme samples | Squared error amplifies extreme deviations | Clip outliers or use `RobustScaler` before PCA |

---

## 10. Comparison with Nearest Alternatives

| Dimension | `PCA` | `TruncatedSVD` | `KernelPCA` | `LDA` |
| :--- | :--- | :--- | :--- | :--- |
| **Linearity** | Linear | Linear | Non-linear (kernel) | Linear |
| **Supervision** | Unsupervised | Unsupervised | Unsupervised | **Supervised** |
| **Sparse Input Support** | No (centers data) | **Yes** | Limited | No |
| **Max Components** | $\min(n-1, p)$ | $\min(n, p)$ | $n$ | $\min(C-1, p)$ |

---

## 11. Interview Questions

<details>
<summary>1. [Basic] Why must you standardize features before running PCA?</summary>

- **Concise Answer:** PCA maximizes variance. Without standardization, a feature measured in larger units (e.g., millimeters vs. kilometers) has artificially larger variance and will dominate the top principal components.
- **Go Deeper:** PCA on standardized features is equivalent to eigendecomposition of the **correlation** matrix rather than the raw **covariance** matrix.
- **Common Trap:** Standardizing when all features are already in identical meaningful units (e.g., pixel intensities in `[0, 255]`) can sometimes amplify low-variance background noise.
</details>

<details>
<summary>2. [Basic] What is the difference between PCA and feature selection?</summary>

- **Concise Answer:** Feature selection keeps a subset of the original features; PCA creates new orthogonal features that are dense linear combinations of all original features.
- **Go Deeper:** PCA preserves global variance better than dropping columns, but sacrifices direct column-level interpretability.
- **Common Trap:** Claiming PCA "drops unimportant features"—every original feature typically has a non-zero loading in `components_`.
</details>

<details>
<summary>3. [Intermediate] How are PCA and SVD related mathematically?</summary>

- **Concise Answer:** For centered data $X = U S V^\top$, the covariance matrix is $\Sigma = \frac{1}{n-1} V S^2 V^\top$. Thus the right singular vectors $V$ are the principal axes, and $\lambda_j = s_j^2 / (n-1)$ are the eigenvalues.
- **Go Deeper:** Computing PCA via SVD is numerically more stable than forming $X^\top X$ explicitly, which squares the condition number.
- **Common Trap:** Forgetting that $X$ must be **mean-centered** before SVD for SVD to equal PCA.
</details>

<details>
<summary>4. [Intermediate] What does `whiten=True` do, and when can it hurt?</summary>

- **Concise Answer:** Whitening divides each projected component by $\sqrt{\lambda_j}$ so all retained components have unit variance and zero covariance.
- **Go Deeper:** Useful before algorithms assuming isotropic inputs (e.g., k-means, some neural nets).
- **Common Trap:** If you retain trailing components with tiny $\lambda_j$ (mostly noise), dividing by $\sqrt{\lambda_j}$ blows up the noise.
</details>

<details>
<summary>5. [Advanced] Why can PCA hurt a supervised classifier even if it retains 95% of variance?</summary>

- **Concise Answer:** PCA is unsupervised—it preserves directions of maximum **feature** variance, not directions that correlate with the target $y$.
- **Go Deeper:** If the class-separating signal lies in a low-variance direction (the remaining 5%), PCA discards it.
- **Common Trap:** Choosing `n_components` solely by `explained_variance_ratio_` instead of cross-validating downstream task performance.
</details>

---

## 12. Further Reading
- [scikit-learn `PCA` Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.decomposition.PCA.html)
- [scikit-learn Decomposition User Guide](https://scikit-learn.org/stable/modules/decomposition.html#pca)

---

**Navigation:** [Prev: Module 07 README](./README.md) | [Module Index](./README.md) | [Next: 01-kernel-pca-and-svd.md](./01-kernel-pca-and-svd.md)
