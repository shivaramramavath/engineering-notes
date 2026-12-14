# Machine Learning (`machine-learning/`)

> **Scope:** Python-only classical & tabular Machine Learning built around a **write-once reusable toolkit** (preprocessing, model registry, postprocessing, evaluation, hyperparameter tuning, explainability, model saving) paired with concise **algorithm instruction cards** (`_templates/model-card-template.md`).
> **Status:** Not started

---

## Contents (Planned)

| # | Module / Note | Focus | Status |
| :-: | :--- | :--- | :---: |
| 00 | `00-setup/` | Python ML environment, deterministic seeding, dataset helpers | Not started |
| 01 | `01-toolkit/` | Preprocessing, model registry, postprocessing, evaluation, tuning, explainability, saving | Not started |
| 02 | `02-supervised-regression/` | Linear, Ridge/Lasso/ElasticNet, SVR, Tree/Ensemble regressors (instruction cards) | Not started |
| 03 | `03-supervised-classification/` | Logistic Regression, Naive Bayes, KNN, SVM, Decision Trees, Random Forest, GBDT/XGBoost/LightGBM/CatBoost | Not started |
| 04 | `04-unsupervised-and-dim-reduction/` | k-Means, DBSCAN, GMM, Hierarchical Clustering, PCA, UMAP/t-SNE | Not started |
| 05 | `05-time-series-and-anomaly/` | Time-series CV, ARIMA/Prophet concepts, Isolation Forest | Not started |
| 06 | `06-recipes-and-interview/` | End-to-end tabular recipes, interview Q&A, cheatsheets | Not started |

---

## Prerequisites
- [`01-languages/python/21-data-and-scientific-basics/`](../../01-languages/python/21-data-and-scientific-basics/README.md)
- [`07-cs-fundamentals/machine-learning-core/`](../../07-cs-fundamentals/machine-learning-core/README.md)

## Learning Outcomes
After completing this track, you will be able to:
1. Build leak-free preprocessing, cross-validation, tuning, calibration, SHAP explainability, and serialization pipelines once in a shared toolkit.
2. Select the right classical ML model family based on data regime, feature geometry, and latency/interpretability constraints.
3. Run reproducible experiments using at most a 5-line toolkit call per model card.

---

**Navigation:** [05-ai Index](../INDEX.md) | [Roadmap](../ROADMAP.md) | [Next Track: LangChain](../langchain/README.md)
