# Linear Discriminant Analysis (Supervised Reduction) — `lda` (Model Card)

> Supervised linear projection that finds orthogonal discriminant axes maximizing between-class variance relative to within-class variance, capped at $\min(C - 1, p)$ dimensions.

| Metadata | Value |
| :--- | :--- |
| **Category** | Dimensionality Reduction (Linear, **Supervised**) |
| **Level** | Intermediate |
| **Prerequisites** | [00-pca.md](./00-pca.md), [05-classification-models](../05-classification-models/README.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete (verified in `E:\Learning\ML-scratch`) |
| **Library Baseline** | scikit-learn `1.9.1` (`sklearn.discriminant_analysis.LinearDiscriminantAnalysis`) |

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
- **Core Idea:** Unlike PCA (which ignores labels and maximizes total feature variance), LDA uses class labels $y \in \{1, \dots, C\}$ to find linear directions $W \in \mathbb{R}^{p \times k}$ that **pull class centroids apart** while **shrinking each class's internal spread**.
- **Mathematical Objective:** Maximize the Fisher / Rayleigh quotient using the within-class scatter matrix $S_W$ and between-class scatter matrix $S_B$:
  $$\max_W \frac{\det(W^\top S_B W)}{\det(W^\top S_W W)}, \quad S_W = \sum_{c=1}^C \sum_{i \in c} (x_i - \mu_c)(x_i - \mu_c)^\top, \quad S_B = \sum_{c=1}^C n_c (\mu_c - \mu)(\mu_c - \mu)^\top$$
  Because $\text{rank}(S_B) \le C - 1$, LDA can produce **at most** $k \le \min(C - 1, p)$ discriminant components.
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    XY["Features X + Class Labels y"] --> SBW["Compute Scatter Matrices S_B and S_W"]
    SBW --> EIG["Solve Generalized Eigenproblem S_W^-1 S_B"]
    EIG --> Z["Supervised Projection Z (at most C - 1 dims)"]
```

- **Complexity:** Training takes $O(n p^2 + p^3)$ (with `solver='svd'`, no $S_W$ matrix is explicitly formed); `.transform()` takes $O(n p k)$; memory is $O(p^2)$.

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - You have class labels and want a low-dimensional projection specifically tuned for **class separability** (e.g., 2D visualization of 3+ classes, or preprocessing before k-NN/SVM/tree models).
  - Classes are roughly Gaussian with similar covariance structures.
- **Avoid When:**
  - You need more than $C - 1$ components (e.g., binary classification $C=2$ gives **at most 1D**!).
  - You have no labels (unsupervised) or a regression target — use [`PCA`](./00-pca.md) or [`KernelPCA`](./01-kernel-pca-and-svd.md).
  - Class separation is strongly non-linear (e.g., concentric rings) — LDA is strictly linear.

---

## 3. Data It Needs (Inputs & Preprocessing)
> Preprocessing pipelines live in [`02-preprocessing-toolkit`](../02-preprocessing-toolkit/13-building-pipelines-with-columntransformer.md).

| Requirement | Detail | Toolkit Helper / Guidance |
| :--- | :--- | :--- |
| **Task Type** | Supervised dimensionality reduction (requires discrete class labels $y$) | `model_key="lda"` |
| **Feature Types** | Dense numeric continuous features | Numeric columns |
| **Minimum Data Size & Reason** | $n > p + C$ preferred so $S_W$ is full-rank (or use `shrinkage='auto'` with `solver='lsqr'`) | — |
| **Feature Scaling** | Recommended (invariant to linear scaling for projections, but needed for `shrinkage` and stability) | `StandardScaler` (`numeric_scaled`) |
| **Native `NaN` Handling** | Not supported — raises `ValueError` | `SimpleImputer(strategy="median")` |
| **Native Categorical Handling** | Not supported — encode first | `OneHotEncoder` (`categorical_onehot`) |
| **Outlier Sensitivity** | **High** — class means $\mu_c$ and scatter $S_W$ are squared-error statistics | Clip extreme outliers |
| **Class Imbalance Sensitivity** | Moderate — $S_B$ weights classes by $n_c$; tiny classes contribute less | Adjust `priors` if needed |
| **Multicollinearity Sensitivity** | **High** if $S_W$ is singular ($p > n$) — use `solver='svd'` or `shrinkage='auto'` | `solver='lsqr', shrinkage='auto'` |
| **High-Dimensional Behavior ($p \gg n$)** | Unregularized $S_W$ is singular; must use `solver='lsqr'` + `shrinkage='auto'` (Ledoit-Wolf) | `shrinkage='auto'` |
| **Needs Labels?** | **Yes** (supervised — requires `y` in `.fit(X, y)`) | — |
| **Toolkit Recipe Name** | `numeric_scaled` | `build_preprocessor("numeric_scaled", roles)` |
| **Common Data Mistakes** | Requesting `n_components > min(n_classes - 1, n_features)` (raises `ValueError`), or fitting on train+test | Fit on train only; cap `n_components` |

---

## 4. How to Use It (Toolkit Call)
1. Split data into train and test sets with stratification (`02-preprocessing-toolkit/02-splitting-strategies.md`).
2. Build a `numeric_scaled` preprocessor.
3. Choose `n_components <= min(n_classes - 1, n_features)` (e.g., `2` for 3-class Iris).
4. Call `get_model("lda", n_components=2).fit(X_train, y_train)` and `.transform(X_test)` to project features.

```python
from sklearn.datasets import load_iris
from ml_toolkit import get_model

X, y = load_iris(return_X_y=True)
print(get_model("lda", n_components=2).fit(X, y).explained_variance_ratio_.round(4))
```

**Observed Output (scratch-verified):**
```text
[0.9912 0.0088]
```

---

## 5. What It Produces (Outputs & Artifacts)
- **Transform Output:** `lda.transform(X)` returns `np.ndarray` of shape `(n_samples, n_components)` (max `min(n_classes - 1, n_features)`).
- **Classification Output (dual-use):** Because `LinearDiscriminantAnalysis` is also a classifier, it provides `.predict(X)` and `.predict_proba(X)` (`../13-postprocessing-toolkit/00-predictions-to-outputs.md`).
- **Fitted Attributes:** `scalings_` (projection matrix), `means_` (class centroids), `explained_variance_ratio_` (fraction of between-class variance explained), `coef_` and `intercept_`.

---

## 6. Key Hyperparameters

| Parameter | Meaning | Default (`registry_params.json`) | Typical Range | Effect When Increased | Tune-First Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `n_components` | Number of discriminant axes ($\le \min(C-1, p)$) | `None` (uses max) | `1` to `min(C-1, p)` | Retains more class-separating axes | **1 (High)** |
| `solver` | Optimization backend (`'svd'`, `'lsqr'`, `'eigen'`) | `'svd'` | `'svd'`, `'lsqr'` | `'lsqr'`/`'eigen'` enable `shrinkage` for $p \gg n$ | **2 (Medium)** |
| `shrinkage` | Covariance shrinkage (`None`, `'auto'`, float in `[0, 1]`) | `None` | `'auto'` or `0.0`–`1.0` | Regularizes $S_W$ toward diagonal; prevents $p \gg n$ singularity | **2 (Medium)** |
| `tol` | Rank threshold for `'svd'` solver | `0.0001` | `1e-5`–`1e-3` | Drops near-collinear directions earlier | **4 (Low)** |

---

## 7. Hand-Worked Numeric Example
Suppose we have 2 classes in 2D:
- Class 0: $(0, 0), (0, 2) \implies \mu_0 = [0, 1]^\top$
- Class 1: $(4, 0), (4, 2) \implies \mu_1 = [4, 1]^\top$
1. **Within-class scatter $S_W$:** Each class varies only along $x_2$ by $\pm 1$:
   $$S_W = \begin{bmatrix} 0 & 0 \\ 0 & 4 \end{bmatrix}$$
2. **Between-class difference:** $\mu_1 - \mu_0 = [4, 0]^\top$.
3. **Discriminant direction:** All between-class separation is along $x_1$, where within-class variance is $0$. Thus LDA projects onto $w = [1, 0]^\top$ ($x_1$-axis), achieving **infinite** Fisher ratio and 100% separation in 1D ($C - 1 = 1$).
   *(Notice: if $x_2$ had huge variance $\pm 100$, **PCA** would pick $[0, 1]^\top$ and merge the classes, whereas **LDA** still picks $[1, 0]^\top$!)*

---

## 8. Evaluation & Diagnostics
- **Primary Metrics:** `explained_variance_ratio_` (fraction of between-class discriminability per axis) and downstream CV classification accuracy/F1 (`../14-evaluation-toolkit/00-metrics-by-task.md`).
- **Diagnostic Checks:** Plot LD1 vs. LD2 (when $C \ge 3$) to inspect class overlap; check for collinearity warnings if $p > n$ without `shrinkage`.

---

## 9. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| **`n_components` too large** | `ValueError: n_components cannot be larger than min(n_features, n_classes - 1)` | $\text{rank}(S_B) \le C - 1$ | Set `n_components <= min(C - 1, p)` |
| **Singular $S_W$ when $p > n$** | Unstable projections or overfitting | Sample covariance is rank-deficient | Use `solver='lsqr', shrinkage='auto'` |
| **Supervised leakage** | Inflated CV accuracy | Fitting `LDA` on full `(X, y)` before CV split | Put `LDA` inside `Pipeline` and fit per fold |
| **Non-linear class boundaries** | Classes overlap heavily on LD1 | LDA only finds linear projections | Use `KernelPCA` or neural/tree models |

---

## 10. Comparison with Nearest Alternatives

| Dimension | `LDA` (Reduction) | `PCA` | `UMAP` (Supervised) |
| :--- | :--- | :--- | :--- |
| **Supervision** | **Supervised ($y$)** | Unsupervised | Optional ($y$) |
| **Linearity** | Linear | Linear | Non-linear |
| **Max Dimensions** | $\min(C - 1, p)$ | $\min(n - 1, p)$ | Any ($< n$) |
| **Out-of-Sample `.transform()`** | **Yes** | **Yes** | **Yes** |

---

## 11. Interview Questions

<details>
<summary>1. [Basic] Why is LDA capped at `min(n_classes - 1, n_features)` components?</summary>

- **Concise Answer:** Because the between-class scatter matrix $S_B$ is the sum of $C$ rank-1 outer products $(\mu_c - \mu)(\mu_c - \mu)^\top$ constrained by $\sum n_c (\mu_c - \mu) = 0$, so its rank is at most $C - 1$ (and cannot exceed $p$).
- **Go Deeper:** For binary classification ($C=2$), LDA can only ever produce a 1D projection.
- **Common Trap:** Trying to use LDA to reduce a 2-class dataset from 100 features to 10 features.
</details>

<details>
<summary>2. [Basic] How does LDA's objective differ from PCA's objective?</summary>

- **Concise Answer:** PCA is unsupervised and maximizes total feature variance; LDA is supervised and maximizes the ratio of between-class variance to within-class variance.
- **Go Deeper:** On Iris, LDA's first component captures `99.12%` of class discriminability, whereas PCA's first component captures `92.46%` of feature variance.
- **Common Trap:** Assuming PCA is always better for classification preprocessing—when $C \ge 3$ and classes are linearly separable, LDA often preserves far more label signal in fewer dimensions.
</details>

<details>
<summary>3. [Intermediate] What happens when you fit LDA on a high-dimensional dataset ($p \gg n$), and how do you fix it?</summary>

- **Concise Answer:** The within-class scatter matrix $S_W$ becomes singular (non-invertible), causing severe overfitting. Fix it by setting `solver='lsqr'` (or `'eigen'`) and `shrinkage='auto'` (Ledoit–Wolf shrinkage).
- **Go Deeper:** Shrinkage interpolates between $S_W$ and a scaled identity matrix, making it strictly positive-definite.
- **Common Trap:** Leaving `solver='svd'` and trying to pass `shrinkage='auto'` (scikit-learn raises `NotImplementedError` because `svd` does not support shrinkage).
</details>

<details>
<summary>4. [Intermediate] Why is data leakage especially dangerous with LDA compared to PCA?</summary>

- **Concise Answer:** Because LDA uses the target labels `y` to learn the projection! Fitting LDA on the whole dataset before cross-validation leaks test labels directly into the feature transformation.
- **Go Deeper:** Even if a downstream classifier is cross-validated, pre-computing LDA outside the CV loop gives artificially high scores.
- **Common Trap:** Running `X_lda = lda.fit_transform(X, y)` once at the top of a notebook and then running `cross_val_score` on `X_lda`.
</details>

<details>
<summary>5. [Advanced] Under what distributional assumptions is LDA's projection Bayes-optimal?</summary>

- **Concise Answer:** When each class $c$ is multivariate Gaussian $\mathcal{N}(\mu_c, \Sigma)$ with a **shared** covariance matrix $\Sigma$ across all classes.
- **Go Deeper:** If classes have very different covariance matrices $\Sigma_c$, **QDA** (`QuadraticDiscriminantAnalysis`) is Bayes-optimal for classification, though QDA does not provide a single linear `.transform()` projection.
- **Common Trap:** Assuming LDA requires features to be independent (that's Naive Bayes, not LDA—LDA explicitly models feature correlations via $S_W$).
</details>

---

## 12. Further Reading
- [scikit-learn `LinearDiscriminantAnalysis` Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.discriminant_analysis.LinearDiscriminantAnalysis.html)
- [scikit-learn LDA/QDA User Guide](https://scikit-learn.org/stable/modules/lda_qda.html)

---

**Navigation:** [Prev: 03-umap.md](./03-umap.md) | [Module Index](./README.md) | [Next: 05-autoencoder-pointer.md](./05-autoencoder-pointer.md)
