# Module 19: ML Interview Bank (`19-interview/`)

> **Scope:** Comprehensive interview preparation for classical, tabular, and production Machine Learning: 30 rapid-fire one-liners and 85 graded `<details>` Q&As (`[Basic]`, `[Intermediate]`, `[Advanced]`) across 10 core topics, aligned with the `ml_toolkit` architecture and verified library baselines.

| Metadata | Value |
| :--- | :--- |
| **Level** | Basic to Advanced |
| **Prerequisites** | Modules 01–18 of [`05-ai/machine-learning/`](../README.md) |
| **Time to Read** | ~120 minutes (reference & self-testing bank) |
| **Status** | Complete |
| **Version Baseline** | Python 3.14.0, scikit-learn 1.9.1, XGBoost 3.4.1, LightGBM 4.7.0, PyTorch 2.14.1, ONNX Runtime 1.31.1 |

---

## Module Contents

| # | Note | Core Focus | Cross-References |
| :-: | :--- | :--- | :--- |
| 00 | [`00-ml-interview-bank.md`](./00-ml-interview-bank.md) | 30 rapid-fire one-liners + 85 graded `<details>` Q&As across 10 topics | [CS Fundamentals ML Bank](../../../07-cs-fundamentals/machine-learning-core/10-interview-bank/00-ml-interview-bank.md) |

---

## Topic Coverage

1. **Foundations & Leakage** — Bias-variance, split hygiene, `GroupKFold`, `TimeSeriesSplit`, nested CV, shift taxonomy.
2. **Preprocessing & Feature Engineering** — Scalers, encoders, missingness (MCAR/MAR/MNAR), `PowerTransformer`, `ColumnTransformer`.
3. **Regression** — OLS vs. GD, Ridge/Lasso/ElasticNet, VIF, Huber/Quantile loss, SVR, GBDT extrapolation limits.
4. **Classification** — Logistic Regression, k-NN, Naive Bayes, SVM, Decision Trees, Random Forest, XGBoost/LightGBM/CatBoost, imbalance.
5. **Clustering & Dimensionality Reduction** — k-Means, Silhouette, PCA, DBSCAN/HDBSCAN, GMM, Hierarchical, t-SNE/UMAP, `TruncatedSVD`.
6. **Anomaly Detection** — Isolation Forest, LOF, One-Class SVM, Elliptic Envelope, Autoencoders, alert-budget thresholding.
7. **Time Series & Recommenders** — Stationarity, lag/rolling features, SARIMA/Prophet/Global GBDT, Collaborative Filtering, NDCG@K, Lift.
8. **Neural Networks & Reinforcement Learning** — Backprop, AdamW, BatchNorm vs. LayerNorm, ResNets, Tabular DL vs. GBDTs, MDPs, DQN, PPO.
9. **Evaluation & Postprocessing** — ROC-AUC vs. PR-AUC, Calibration (Platt/Isotonic), threshold tuning, Conformal Prediction, Fairness.
10. **Tuning, Explainability & Production Serving/Drift** — Optuna/Hyperband, Permutation vs. MDI, SHAP/LIME, `skops`/ONNX, PSI/KS drift, Shadow/Canary rollouts.

---

## How to Use This Bank

1. **Self-Test First:** Read only the `<summary>` line, speak or write your answer using the **Direct Answer → Mechanism → Trade-Offs** structure, then expand `<details>`.
2. **Drill Follow-Ups & Traps:** Pay special attention to **Likely Follow-Up** and **Common Trap**—interviewers use these to separate memorised definitions from production engineering judgment.
3. **Pair with Theory Bank:** For deeper mathematical derivations and broader LLM/CV/NLP coverage, cross-reference [`07-cs-fundamentals/machine-learning-core/10-interview-bank/00-ml-interview-bank.md`](../../../07-cs-fundamentals/machine-learning-core/10-interview-bank/00-ml-interview-bank.md).

---

**Navigation:** [Prev: End-to-End Workflows](../18-workflows/README.md) | [ML Track Index](../README.md) | [Next: ML Interview Bank](./00-ml-interview-bank.md)
