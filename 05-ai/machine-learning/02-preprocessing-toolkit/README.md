# Module 02 — Preprocessing Toolkit (`02-preprocessing-toolkit/`)

> Production-grade data loading, validation, splitting, feature transformation, and leakage-free `ColumnTransformer` pipelines powered by `ml_toolkit`.

| Metadata | Value |
| :--- | :--- |
| **Level** | Beginner to Advanced |
| **Prerequisites** | [Module 01: Foundations](../01-foundations/README.md) |
| **Module Scope** | 16 notes + 4 verified `ml_toolkit` modules (`config.py`, `data_io.py`, `splits.py`, `preprocess.py`) |
| **Status** | Complete |
| **Version Baseline** | Python `3.14.0`, scikit-learn `1.9.1`, pandas `3.0.3`, NumPy `2.4.6` |

---

## Learning Path & Note Index

### Part A — Core `ml_toolkit` Infrastructure
| # | Note | Core `ml_toolkit` File | Focus |
| :--- | :--- | :--- | :--- |
| 00 | [Config & Project Conventions](./00-config-and-project-conventions.md) | `ml_toolkit/config.py` | `DEFAULT_SEED`, `ColumnRoles`, `ProjectConfig`, reproducible layouts |
| 01 | [Loading & Validating Data](./01-loading-and-validating-data.md) | `ml_toolkit/data_io.py` | CSV, Parquet, SQLite loaders, `validate_schema`, data contracts |
| 02 | [Splitting Strategies](./02-splitting-strategies.md) | `ml_toolkit/splits.py` | Holdout 3-way split, KFold, Stratified, Group, and TimeSeriesSplit |

### Part B — Cleaning, Scaling, Encoding & Feature Engineering
| # | Note | Focus |
| :--- | :--- | :--- |
| 03 | [Missing Values](./03-missing-values.md) | MCAR/MAR/MNAR, `SimpleImputer`, `KNNImputer`, `IterativeImputer`, native NaN handling |
| 04 | [Outliers](./04-outliers.md) | IQR, Z-score, clipping/Winsorization, `RobustScaler`, signal vs noise |
| 05 | [Scaling & Transforms](./05-scaling-and-transforms.md) | `StandardScaler`, `MinMaxScaler`, `RobustScaler`, `PowerTransformer`, `QuantileTransformer`, `log1p` |
| 06 | [Encoding Categoricals](./06-encoding-categoricals.md) | `OneHotEncoder`, `OrdinalEncoder`, `TargetEncoder(cv=3)`, frequency/hashing, high cardinality |
| 07 | [Feature Engineering](./07-feature-engineering.md) | Ratios, polynomials, binning, `DatetimeFeatureExtractor`, cyclical encoding |
| 08 | [Feature Selection](./08-feature-selection.md) | Filter, wrapper (RFE), embedded (L1, tree importance), CV-safe selection |
| 09 | [Imbalanced Data](./09-imbalanced-data.md) | `class_weight="balanced"`, PR-AUC, threshold tuning, SMOTE (`imbalanced-learn` unverified locally) |

### Part C — Modality-Specific Preprocessing
| # | Note | Focus |
| :--- | :--- | :--- |
| 10 | [Text Preprocessing](./10-text-preprocessing.md) | Normalization, n-grams, `CountVectorizer`, `TfidfVectorizer`, `TruncatedSVD` |
| 11 | [Image Preprocessing](./11-image-preprocessing.md) | Channel ordering, normalization (`[0, 1]`, ImageNet stats, `image_basic`), train-only augmentation |
| 12 | [Time-Series Preprocessing](./12-time-series-preprocessing.md) | `make_lag_features`, rolling/expanding windows, differencing, temporal leakage prevention |

### Part D — Unified Pipelines, Model Matrix & Anti-Patterns
| # | Note | Core `ml_toolkit` File | Focus |
| :--- | :--- | :--- | :--- |
| 13 | [Building Pipelines with ColumnTransformer](./13-building-pipelines-with-columntransformer.md) | `ml_toolkit/preprocess.py` | All 9 `build_preprocessor` recipes, `DatetimeFeatureExtractor`, `make_lag_features` |
| 14 | [Which Model Needs Which Preprocessing](./14-which-model-needs-which-preprocessing.md) | — | Complete data-requirements matrix for all 45 models across 8 families |
| 15 | [Common Preprocessing Mistakes](./15-common-preprocessing-mistakes.md) | — | Fit-before-split, target leakage, SMOTE-before-CV, sparse centering, inference skew |

---

## Quick Recipe Reference (`build_preprocessor`)

| Recipe Name | Numeric Handling | Categorical / Special Handling | Primary Model Families |
| :--- | :--- | :--- | :--- |
| `numeric_scaled` | Median impute + `StandardScaler` | — | Linear, SVM, k-NN, MLP, PCA, K-Means |
| `numeric_unscaled` | Median impute | — | Decision Trees, RF, GBDT, XGBoost, LightGBM |
| `categorical_onehot` | Median impute + `StandardScaler` | Most-frequent + `OneHotEncoder` | Linear, Logistic, SVM, MLP |
| `categorical_ordinal` | Median impute | Most-frequent + `OrdinalEncoder` | Trees, RF, GBDT, HistGB, LightGBM |
| `categorical_target_safe` | Median impute + `StandardScaler` | Most-frequent + `TargetEncoder(cv=3)` | High-cardinality linear/tree hybrids |
| `text_tfidf` | — | `TfidfVectorizer(max_features=500)` | Linear text classifiers, `TruncatedSVD` |
| `datetime_features` | — | `DatetimeFeatureExtractor` (year/month/day/dow) | Tabular models with date columns |
| `image_basic` | `StandardScaler` on pixel features | — | Baseline flattened-image classifiers |
| `timeseries_lags` | Median impute on lag columns | — | Autoregressive tabular forecasters |

---

**Navigation:** [Prev: Module 01 — Foundations](../01-foundations/README.md) | [Track Home](../README.md) | [Next: 00 — Config & Project Conventions](./00-config-and-project-conventions.md)
