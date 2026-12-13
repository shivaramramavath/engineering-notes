# Machine Learning Cheatsheets

> **Summary:** Rapid-reference interview cheatsheets covering algorithm selection, evaluation metric formulas, hyperparameter tuning rules of thumb, and core ML math refreshers.

| Attribute | Details |
| :--- | :--- |
| **Subject** | ML Core |
| **Level** | All Levels |
| **Prerequisites** | [00-foundations](../00-foundations/README.md) – [09-mlops-and-ethics](../09-mlops-and-ethics/README.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 15–25 min (revision) |
| **Status** | Complete |

---

## Table of Contents
- [1. Algorithm Chooser](#1-algorithm-chooser)
- [2. Evaluation Metric Formulas](#2-evaluation-metric-formulas)
- [3. Hyperparameter Quick Reference](#3-hyperparameter-quick-reference)
- [4. Math Refreshers](#4-math-refreshers)
- [5. 60-Second Pre-Interview Checklist](#5-60-second-pre-interview-checklist)

---

## 1. Algorithm Chooser

### Supervised Learning (Tabular & Structured)

| Scenario / Constraint | First-Choice Algorithm | Why | Watch Out For |
| :--- | :--- | :--- | :--- |
| **Need fast baseline + interpretability** | Logistic / Linear Regression (Ridge/Lasso) | Fast, calibrated probabilities, clear weights | Assumes linear boundary; needs scaling & outlier handling |
| **Medium/large tabular data, max accuracy** | LightGBM / XGBoost / CatBoost | Handles non-linearities, missing values, mixed types | Can overfit small noisy datasets; needs early stopping |
| **High-variance low-tuning tabular baseline** | Random Forest | Robust to outliers, minimal tuning, parallelisable | Large model size; slower inference on huge forests |
| **Small $N$, high $D$ ($p \gg n$), clean margin** | Linear / RBF SVM | Effective in high dimensions; max-margin generalisation | $O(N^2\text{–}N^3)$ training time; needs feature scaling; uncalibrated scores |
| **Probabilistic text/count baseline** | Naive Bayes (Multinomial / Gaussian) | Blazingly fast, works with tiny $N$ | Independence assumption; poorly calibrated probabilities |
| **Non-parametric local similarity** | k-NN (with KD-Tree / ANN) | Zero training time, naturally multi-class | Curse of dimensionality; slow inference without ANN index |

### Unsupervised, Sequential & Unstructured

| Task | First-Choice Method | Why | Watch Out For |
| :--- | :--- | :--- | :--- |
| **Spherical clusters, known $k$** | k-Means (with k-Means++) | $O(Nkt)$ fast, scales well | Fails on non-convex shapes; sensitive to outliers & scale |
| **Arbitrary cluster shapes + noise** | DBSCAN / HDBSCAN | Finds non-convex clusters, labels noise | Struggles with varying densities (DBSCAN); $eps$ tuning |
| **Soft probabilistic clustering** | Gaussian Mixture Model (GMM) | Elliptical clusters + uncertainty scores | Assumes Gaussian components; EM local optima |
| **Unsupervised anomaly detection** | Isolation Forest | $O(N \log N)$, isolates anomalies with short paths | Struggles with local density anomalies vs. LOF |
| **Linear dimensionality reduction** | PCA (after StandardScaler) | Orthogonal variance capture, fast SVD | Only captures linear correlations; loses interpretability |
| **Non-linear 2D/3D visualisation** | UMAP / t-SNE | Preserves local neighbourhood structure | Global distances distorted; never cluster directly on t-SNE |
| **Images / Spatial grids** | Pretrained CNN (ResNet/ConvNeXt) or ViT | Transfer learning beats training from scratch | Data augmentation & input normalisation must match pretraining |
| **Text classification / RAG / GenAI** | DeBERTa/Bi-encoder embeddings or LLM | Contextual semantics; hybrid BM25 + dense retrieval | Token limits, latency/cost, hallucination evaluation |

---

## 2. Evaluation Metric Formulas

### Classification

| Metric | Formula | Use When |
| :--- | :--- | :--- |
| **Accuracy** | $\frac{\text{TP} + \text{TN}}{\text{TP} + \text{TN} + \text{FP} + \text{FN}}$ | Balanced classes, symmetric error costs |
| **Precision** | $\frac{\text{TP}}{\text{TP} + \text{FP}}$ | False Positives are costly (spam filter, legal flags) |
| **Recall (TPR)** | $\frac{\text{TP}}{\text{TP} + \text{FN}}$ | False Negatives are costly (cancer screening, fraud) |
| **$F_1$ / $F_\beta$** | $(1 + \beta^2)\frac{P \cdot R}{\beta^2 P + R}$ | Imbalanced classes; $\beta > 1$ weights Recall, $\beta < 1$ weights Precision |
| **FPR** | $\frac{\text{FP}}{\text{FP} + \text{TN}}$ | X-axis of ROC curve |
| **MCC** | $\frac{\text{TP}\cdot\text{TN} - \text{FP}\cdot\text{FN}}{\sqrt{(\text{TP}+\text{FP})(\text{TP}+\text{FN})(\text{TN}+\text{FP})(\text{TN}+\text{FN})}}$ | Severe imbalance where all 4 confusion cells matter |
| **Log Loss (BCE)** | $-\frac{1}{N}\sum [y_i \ln p_i + (1-y_i)\ln(1-p_i)]$ | Probability calibration matters |
| **ROC-AUC vs. PR-AUC** | Area under TPR vs. FPR (ROC) or Precision vs. Recall (PR) | Use **PR-AUC** on rare positives (<5%), **ROC-AUC** for ranking across balanced/moderate data |

### Regression & Ranking

| Metric | Formula | Use When |
| :--- | :--- | :--- |
| **MSE / RMSE** | $\frac{1}{N}\sum (y_i - \hat{y}_i)^2$ / $\sqrt{\text{MSE}}$ | Penalises large errors heavily; RMSE is in target units |
| **MAE** | $\frac{1}{N}\sum \|y_i - \hat{y}_i\|$ | Robust to outliers; predicts conditional median |
| **Huber Loss** | Quadratic for $\|e\| \le \delta$, linear for $\|e\| > \delta$ | Smooth around 0 + outlier-robust |
| **$R^2$** | $1 - \frac{\sum (y_i - \hat{y}_i)^2}{\sum (y_i - \bar{y})^2}$ | Proportion of variance explained (can be negative on test sets) |
| **MAPE** | $\frac{100\%}{N}\sum \left\|\frac{y_i - \hat{y}_i}{y_i}\right\|$ | Relative % error (undefined when $y_i = 0$) |
| **NDCG@k** | $\frac{\text{DCG}@k}{\text{IDCG}@k}, \; \text{DCG}@k = \sum_{i=1}^k \frac{2^{\text{rel}_i}-1}{\log_2(i+1)}$ | Graded relevance ranking (search, recommendations) |

### Drift & Fairness

| Metric | Formula | Threshold / Interpretation |
| :--- | :--- | :--- |
| **PSI** | $\sum_{i=1}^B (A_i - E_i)\ln(A_i / E_i)$ | $<0.10$ stable; $0.10\text{–}0.25$ moderate; $\ge 0.25$ significant drift |
| **KS Statistic** | $\sup_x \|F_{\text{ref}}(x) - F_{\text{curr}}(x)\|$ | Max CDF gap; check effect size alongside $p$-value |
| **Disparate Impact** | $\frac{P(\hat{Y}=1 \mid A=\text{unpriv})}{P(\hat{Y}=1 \mid A=\text{priv})}$ | $<0.80$ fails the four-fifths rule |
| **Equal Opportunity** | $\| \text{TPR}_{A=0} - \text{TPR}_{A=1} \|$ | Should be near 0 for equal recall across groups |

---

## 3. Hyperparameter Quick Reference

| Model | Key Hyperparameters | Increasing Value Effect |
| :--- | :--- | :--- |
| **Ridge / Lasso / Logistic** | `C` ($1/\lambda$) or `alpha` ($\lambda$) | Higher `alpha` (lower `C`) -> stronger regularisation -> higher bias, lower variance |
| **SVM (RBF)** | `C`, `gamma` ($\gamma$) | Higher `C` -> narrower margin (overfits); higher `gamma` -> tighter local islands (overfits) |
| **k-NN** | `n_neighbors` ($k$) | Higher $k$ -> smoother boundary -> higher bias, lower variance |
| **Decision Tree** | `max_depth`, `min_samples_leaf` | Higher `max_depth` -> overfits; higher `min_samples_leaf` -> regularises |
| **Random Forest** | `n_estimators`, `max_features` | More trees reduce variance (never overfit via $n$); lower `max_features` decorrelates trees |
| **XGBoost / LightGBM** | `learning_rate` ($\eta$), `n_estimators`, `max_depth`, `subsample`, `colsample_bytree`, `reg_lambda` | Lower $\eta$ + more trees (with early stopping) generalises best; `subsample`/`colsample` < 1 reduce variance |
| **k-Means** | `n_clusters` ($k$) | Higher $k$ always lowers inertia; pick $k$ via Elbow + Silhouette score |
| **DBSCAN** | `eps` ($\epsilon$), `min_samples` | Smaller `eps` / larger `min_samples` -> more points marked as noise (`-1`) |
| **Neural Nets (AdamW)** | `lr`, `weight_decay`, `batch_size`, `dropout` | Too high `lr` diverges; warmup + cosine decay stabilises Transformers; `weight_decay` decouples L2 |

---

## 4. Math Refreshers

### Linear Algebra
- **Dot Product & Cosine Similarity:** $u \cdot v = \|u\|_2 \|v\|_2 \cos\theta \implies \cos\theta = \frac{u \cdot v}{\|u\|_2 \|v\|_2}$.
- **Matrix Multiplication Shape:** $(m \times k) \cdot (k \times n) \to (m \times n)$.
- **Eigenvalues / Eigenvectors:** $Av = \lambda v$ (direction $v$ is scaled by $\lambda$). For symmetric covariance matrices $\Sigma$, eigenvectors are orthogonal (PCA directions) and eigenvalues equal variance along each PC.
- **SVD:** $X = U \Sigma V^T$ works for any rectangular matrix; $V$ gives principal directions and $\sigma_i^2 / (n-1)$ gives PCA eigenvalues.

### Calculus & Optimisation
- **Gradient Descent Update:** $\theta_{t+1} = \theta_t - \eta \nabla_\theta \mathcal{L}(\theta_t)$.
- **Chain Rule (Backprop):** $\frac{\partial \mathcal{L}}{\partial w} = \frac{\partial \mathcal{L}}{\partial \hat{y}} \cdot \frac{\partial \hat{y}}{\partial z} \cdot \frac{\partial z}{\partial w}$.
- **Sigmoid Derivative:** $\sigma(z) = \frac{1}{1+e^{-z}}$, $\sigma'(z) = \sigma(z)(1 - \sigma(z))$ (max $0.25$ at $z=0$, causing vanishing gradients).
- **Normal Equation (OLS):** $\hat{\beta} = (X^T X)^{-1} X^T y$; Ridge adds $\lambda I$: $\hat{\beta}_{\text{ridge}} = (X^T X + \lambda I)^{-1} X^T y$ (always invertible!).

### Probability & Information Theory
- **Bayes' Theorem:** $P(A \mid B) = \frac{P(B \mid A) P(A)}{P(B)}$.
- **Expectation & Variance:** $\mathbb{E}[aX + b] = a\mathbb{E}[X] + b$; $\text{Var}(X) = \mathbb{E}[X^2] - (\mathbb{E}[X])^2$; $\text{Var}(aX) = a^2 \text{Var}(X)$.
- **Entropy:** $H(P) = -\sum_i P(i) \log_2 P(i)$ (uncertainty of distribution $P$).
- **Cross-Entropy:** $H(P, Q) = -\sum_i P(i) \log Q(i) = H(P) + D_{\text{KL}}(P \parallel Q)$.
- **KL Divergence:** $D_{\text{KL}}(P \parallel Q) = \sum_i P(i) \log \frac{P(i)}{Q(i)} \ge 0$ (asymmetric!).

---

## 5. 60-Second Pre-Interview Checklist

1. **Clarify the problem first:** Classification, regression, ranking, or generation? Latency/scale SLA? Error cost asymmetry?
2. **Prevent leakage:** Fit scalers, imputers, encoders, SMOTE, and feature selectors **inside** CV folds only; use time-based splits for temporal data.
3. **Start simple:** Dummy baseline -> Logistic/Linear Regression -> GBDT (LightGBM/XGBoost) -> Deep Learning only if justified.
4. **Pick the right metric:** Never accuracy on imbalanced data; use PR-AUC / F1 / MCC + calibration check.
5. **Structure every answer:** **Direct Answer (1–2 sentences) -> Mechanism/Example -> Trade-Offs ("It Depends")**.

---
**Navigation:** [Previous: Module 10 Interview Bank](../10-interview-bank/README.md) | [Module Index](./README.md) | [Next: Course Index](../README.md)
