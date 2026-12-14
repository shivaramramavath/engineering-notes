# 04: Common Errors and Fixes

> **Goal:** Fast diagnosis and concrete fixes for the most frequent bugs, silent failures, and warnings in tabular ML pipelines.

---

## 1. Data Leakage (The Silent Killer)

| Symptom | Root Cause | Exact Fix |
| :--- | :--- | :--- |
| CV score is 0.99, production/holdout drops to 0.72 | `StandardScaler`, `SimpleImputer`, `SMOTE`, or `TargetEncoder` was fit on the **entire dataset** before `train_test_split` or CV | Wrap preprocessing + estimator inside `sklearn.pipeline.Pipeline` (or `ml_toolkit/pipeline.py` `make_pipeline`) so `.fit()` runs **inside each CV fold** only on `X_train`. |
| Time-series CV score is unrealistically high | Used `KFold` / `StratifiedKFold` (random shuffle) on temporal data, leaking future rows into past folds | Use `get_cv_splitter("timeseries", ...)` (`TimeSeriesSplit`) and ensure lag features only use `.shift(+k)` (past values). |
| Same user/patient/device appears in both train and test | Split row-by-row instead of by entity ID | Use `get_cv_splitter("group", ...)` (`GroupKFold` / `StratifiedGroupKFold`). |
| Feature has near-1.0 correlation with $y$ | Target-derived post-event column (e.g., `refund_amount` when predicting `will_churn`) | Audit feature availability at prediction time; drop post-outcome columns before preprocessing. |

---

## 2. The Accuracy Trap (Class Imbalance)

| Symptom | Root Cause | Exact Fix |
| :--- | :--- | :--- |
| 99.2% accuracy on fraud/churn, 0% recall on minority class | Model predicts majority class for everything; `accuracy` rewards it | Switch evaluation to `pr_auc`, `f1_macro`, or `recall_macro` (`evaluate_classification`). Set `class_weight="balanced"` (linear/RF/SVC) or `scale_pos_weight` (XGBoost), and tune the decision threshold via `ml_toolkit/postprocess.py`. |
| ROC-AUC is 0.94, but precision at top-100 alerts is terrible | Severe imbalance ($1:100$); large $TN$ keeps FPR tiny even with many false positives | Evaluate with **PR-AUC** (`average_precision_score`) and **Precision@K** instead of ROC-AUC alone. |

---

## 3. Convergence & Optimization Warnings

| Warning / Error | Root Cause | Exact Fix |
| :--- | :--- | :--- |
| `ConvergenceWarning: lbfgs failed to converge (max_iter=100)` | Unscaled features (different magnitudes) or `max_iter` too low for `LogisticRegression` | Scale numeric features (`numeric_scaled`) **and** increase `max_iter=1000` (already default in `REGISTRY["logistic_regression"]`). |
| `ConvergenceWarning: Objective did not converge` (`Lasso` / `ElasticNet`) | `alpha` very small or features unscaled | Use `numeric_scaled`, increase `max_iter=5000`, or relax `tol=1e-3`. |
| `LinAlgError: Singular matrix` or collinearity warning in `LDA` / `QDA` / `LinearRegression` | Perfect multicollinearity or $p > n$ | Switch to `ridge` (`alpha > 0`), or set `shrinkage="auto"` with `solver="lsqr"` in `lda`, or `reg_param=0.1` in `qda`. |
| `MLPClassifier` loss plateaus or diverges | Unscaled features or `learning_rate_init` too large | Always use `numeric_scaled` for `mlp_classifier`; lower `learning_rate_init` (e.g. `1e-3` $\to$ `3e-4`) and enable `early_stopping=True`. |

---

## 4. Uncalibrated Probabilities & Threshold Bugs

| Symptom | Root Cause | Exact Fix |
| :--- | :--- | :--- |
| `AttributeError: predict_proba is not available when probability=False` (`SVC`) | `SVC` computes margin distances (`decision_function`), not probabilities by default | Use `CalibratedClassifierCV(svc, method="sigmoid", cv=5)` (`ml_toolkit/postprocess.py`) rather than `SVC(probability=True)` if you want clean CV calibration. |
| Predicted probabilities cluster near 0.2–0.8 (Random Forest) or 0.01/0.99 (Naive Bayes) | Bagging averages push away from 0/1; NB independence assumption makes log-odds extreme | Wrap in `CalibratedClassifierCV` (`sigmoid` for small data, `isotonic` for $n \ge 1\text{k}$), and verify with **LogLoss** / **Brier score**. |
| `argmax` / `0.5` threshold gives poor business ROI | Asymmetric FP vs. FN costs or imbalanced priors | Optimize threshold $\tau \in (0, 1)$ on out-of-fold validation probabilities using `tune_threshold(...)` in `ml_toolkit/postprocess.py`. |

---

## 5. `NaN`, Categorical & Shape Crashes

| Error Message | Root Cause | Exact Fix |
| :--- | :--- | :--- |
| `ValueError: Input X contains NaN` | Model does not support `NaN` natively (linear, SVM, KNN, MLP, clustering, PCA) | Route through `build_preprocessor(...)` which includes `SimpleImputer(strategy="median")` / `"most_frequent"`. |
| `ValueError: could not convert string to float: 'red'` | Raw string/object categorical column passed directly to estimator | Specify `ColumnRoles(numeric=..., categorical=...)` and use `categorical_onehot` (linear/SVM/KNN/MLP) or `categorical_ordinal` (trees). |
| `ValueError: Found unknown categories ['purple'] in column 0 during transform` | `OneHotEncoder` or `OrdinalEncoder` saw a new category in test/prod | Always set `OneHotEncoder(handle_unknown="ignore")` and `OrdinalEncoder(handle_unknown="use_encoded_value", unknown_value=-1)` (already built into `ml_toolkit/preprocess.py`). |
| `TypeError: 'TSNE' object has no attribute 'transform'` | `TSNE` is non-parametric and cannot project unseen test points | Never put `tsne` in a `Pipeline` for train/test prediction; use `pca`, `kernel_pca`, or `truncated_svd` instead. |
| `ValueError: Expected 2D array, got 1D array instead` | Single feature column passed as `df["col"]` (Series) instead of `df[["col"]]` (DataFrame) | Pass 2D `X` (`df[["col"]]` or `.reshape(-1, 1)`). |

---

**Navigation:** [Prev: Hyperparameter Quick Tables](./03-hyperparameter-quick-tables.md) | [Module Index](./README.md) | [ML Track Index](../README.md)
