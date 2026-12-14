# Machine Learning (`machine-learning/`)

> **Scope:** End-to-end Python Machine Learning built around a **write-once reusable toolkit** (`ml_toolkit`) paired with concise **algorithm instruction cards** (`../_templates/model-card-template.md`).
> **Status:** Active (`00`–`20` structured track)

---

## How to Use This Track

**Read the toolkit once, then use the model instruction cards.**

1. **Read the shared toolkit once** (`02-preprocessing-toolkit/`, `03-model-registry/`, `13-postprocessing-toolkit/`, `14-evaluation-toolkit/`, `15-tuning-and-selection/`, `16-explainability-and-fairness/`, `17-saving-serving-and-monitoring/`). All reusable Python code (data loading, leak-free splitting, `ColumnTransformer` preprocessing, model registry, calibration, evaluation metrics, tuning, SHAP explainability, persistence, and drift monitoring) lives there and is verified once in `E:\Learning\ML-scratch\`.
2. **Use the model cards as fast reference sheets** (`04`–`12`). Each model card follows [`../_templates/model-card-template.md`](../_templates/model-card-template.md), explains the inductive bias, lists the 13-row **Data it needs** matrix, shows **at most one <= 5-line `ml_toolkit` call**, documents verified hyperparameters, and includes a hand-worked numeric example plus interview questions—with zero duplicated boilerplate.
3. **Combine them in workflows** (`18-workflows/`) and review with [`19-interview/`](./19-interview/README.md) and [`20-cheatsheets/`](./20-cheatsheets/README.md).

> Start with [`./INDEX.md`](./INDEX.md) for the full file map or [`./ROADMAP.md`](./ROADMAP.md) to pick a study path.

---

## Module Map (`00`–`20`)

| # | Module | Focus | Link |
| :-: | :--- | :--- | :--- |
| 00 | **Setup** | ML landscape, problem framing, environment layout, how to read a model card | [`00-setup/`](./00-setup/README.md) |
| 01 | **Foundations** | Bias-variance, loss functions, regularization, optimization, VC/generalization theory | [`01-foundations/`](./01-foundations/README.md) |
| 02 | **Preprocessing Toolkit** | `ml_toolkit` `config.py`, `data_io.py`, `splits.py`, `preprocess.py` | [`02-preprocessing-toolkit/`](./02-preprocessing-toolkit/README.md) |
| 03 | **Model Registry** | `ml_toolkit` `model_zoo.py`, `pipeline.py`, algorithm chooser | [`03-model-registry/`](./03-model-registry/README.md) |
| 04 | **Regression Models** | Linear, Ridge, Lasso, ElasticNet, SVR, Trees, Ensembles, GBDTs (11 cards) | [`04-regression-models/`](./04-regression-models/README.md) |
| 05 | **Classification Models** | Logistic, Naive Bayes, KNN, SVM, Trees, Random Forest, XGBoost, LightGBM, CatBoost (12 cards) | [`05-classification-models/`](./05-classification-models/README.md) |
| 06 | **Clustering Models** | k-Means, MiniBatch k-Means, DBSCAN, HDBSCAN, Agglomerative, GMM (6 cards) | [`06-clustering-models/`](./06-clustering-models/README.md) |
| 07 | **Dimensionality Reduction** | PCA, TruncatedSVD, t-SNE, UMAP, LDA, Kernel PCA (6 cards) | [`07-dimensionality-reduction-models/`](./07-dimensionality-reduction-models/README.md) |
| 08 | **Anomaly Detection** | Isolation Forest, Local Outlier Factor, One-Class SVM, Elliptic Envelope, Autoencoder (5 cards) | [`08-anomaly-detection-models/`](./08-anomaly-detection-models/README.md) |
| 09 | **Recommenders & Association** | User/Item CF, Matrix Factorization (SVD/ALS), Content-Based, Apriori/FP-Growth (4 cards) | [`09-recommenders-and-association/`](./09-recommenders-and-association/README.md) |
| 10 | **Time-Series Models** | Naive/Seasonal Baselines, ETS, ARIMA/SARIMA, Prophet, Tabular Lagged GBDT (5 cards) | [`10-time-series-models/`](./10-time-series-models/README.md) |
| 11 | **Neural Network Models** | Shared PyTorch training-loop toolkit + MLP, CNN, RNN/LSTM, TabNet/ResNet-Tabular, Autoencoder | [`11-neural-network-models/`](./11-neural-network-models/README.md) |
| 12 | **Reinforcement Learning** | MDP/Bandits, Q-Learning, DQN, PPO, Policy Gradients (5 cards) | [`12-reinforcement-learning-models/`](./12-reinforcement-learning-models/README.md) |
| 13 | **Postprocessing Toolkit** | `ml_toolkit` `postprocess.py` (calibration, thresholds, intervals, API schemas) | [`13-postprocessing-toolkit/`](./13-postprocessing-toolkit/README.md) |
| 14 | **Evaluation Toolkit** | `ml_toolkit` `evaluate.py` (metrics, baselines, CV recipes, statistical tests) | [`14-evaluation-toolkit/`](./14-evaluation-toolkit/README.md) |
| 15 | **Tuning & Selection** | `ml_toolkit` `tune.py` (grid/random/Optuna, nested CV, early stopping) | [`15-tuning-and-selection/`](./15-tuning-and-selection/README.md) |
| 16 | **Explainability & Fairness** | `ml_toolkit` `explain.py` (permutation importance, SHAP, PDP/ICE, fairness) | [`16-explainability-and-fairness/`](./16-explainability-and-fairness/README.md) |
| 17 | **Saving, Serving & Monitoring** | `ml_toolkit` `persist.py`, `monitor.py` (joblib/skops, ONNX, FastAPI, drift) | [`17-saving-serving-and-monitoring/`](./17-saving-serving-and-monitoring/README.md) |
| 18 | **End-to-End Workflows** | Complete tabular, NLP, time-series, and anomaly workflows (<= 25 lines each) | [`18-workflows/`](./18-workflows/README.md) |
| 19 | **Interview Bank** | Structured ML interview Q&A across theory, modeling, and MLOps | [`19-interview/`](./19-interview/README.md) |
| 20 | **Cheatsheets** | Algorithm chooser, data-requirements matrix, formulas, hyperparameters, errors | [`20-cheatsheets/`](./20-cheatsheets/README.md) |

---

## Verified Software Baseline

All verified code snippets, `get_params()` defaults, and test outputs in this track are pinned against the local scratch workspace (`E:\Learning\ML-scratch\`, verified 2026-12-14 — see [`./ML_FACTS.md`](./ML_FACTS.md)):

| Component | Verified Local Version | Notes |
| :--- | :--- | :--- |
| **Python** | `3.14.0` | Type-annotated `ml_toolkit` |
| **scikit-learn** | `1.9.1` | Core estimators, `ColumnTransformer`, `Pipeline`, metrics |
| **XGBoost** | `3.4.1` | Gradient boosted trees (`XGBClassifier`, `XGBRegressor`) |
| **LightGBM** | `4.7.0` | Histogram-based GBDT (`LGBMClassifier`, `LGBMRegressor`) |
| **PyTorch** | `2.14.1` | Neural network training loop & tabular/sequence models |
| **NumPy / pandas / SciPy** | `2.4.6` / `3.0.3` / `1.18.1` | Array math, DataFrames, statistical tests |
| **ONNX Runtime** | `1.31.1` | Portable inference runtime |
| **Quality Tooling** | `ruff 0.17.6`, `mypy 2.4.1`, `pytest 9.1.1` | Lint, static typing, and unit tests |

> **Optional upstream libraries** not installed in the local scratch environment (`CatBoost 1.2.10`, `statsmodels 0.16.0`, `imbalanced-learn 0.14.2`, `SHAP 0.54.1`, `Optuna 5.1.0`, `skops 0.16.0`, `Gymnasium 1.4.0`, `Stable-Baselines3 2.10.0`, `umap-learn 0.6.0`) have their live execution marked as *unverified (not installed in local scratch env)*.

---

## Cross-Links & Prerequisites

- **Python & Scientific Stack:** [`01-languages/python/`](../../01-languages/python/) (and [`21-data-and-scientific-basics/`](../../01-languages/python/21-data-and-scientific-basics/README.md))
- **SQL & Feature Extraction:** [`01-languages/sql/`](../../01-languages/sql/README.md)
- **ML Serving with FastAPI:** [`03-backend/fastapi/16-ai-and-ml-serving/`](../../03-backend/fastapi/16-ai-and-ml-serving/README.md)
- **CS Fundamentals — ML Core:** [`07-cs-fundamentals/machine-learning-core/`](../../07-cs-fundamentals/machine-learning-core/README.md)
- **Track Governance:** [`./INDEX.md`](./INDEX.md) · [`./ROADMAP.md`](./ROADMAP.md) · [`./GLOSSARY.md`](./GLOSSARY.md) · [`./CONTRIBUTING.md`](./CONTRIBUTING.md) · [`./ML_CONVENTIONS.md`](./ML_CONVENTIONS.md)

---

**Navigation:** [05-ai Index](../INDEX.md) | [Track Index](./INDEX.md) | [Roadmap](./ROADMAP.md) | [Next Track: LangChain](../langchain/README.md)
