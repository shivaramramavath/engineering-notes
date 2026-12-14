# Module 05: Classification Models

> Twelve production-focused classification model cards covering linear, distance-based, probabilistic, margin-based, tree/ensemble, discriminant, neural, and multiclass/multilabel strategies.

---

## Module Map

| # | Note | Registry Key(s) / Estimator(s) | Core Family |
| :--- | :--- | :--- | :--- |
| 00 | [Logistic Regression](./00-logistic-regression.md) | `logistic_regression` | Linear / Generalized Linear |
| 01 | [k-Nearest Neighbors Classifier](./01-knn-classifier.md) | `knn_classifier` | Instance-Based / Non-Parametric |
| 02 | [Naive Bayes](./02-naive-bayes.md) | `gaussian_nb` | Generative / Probabilistic |
| 03 | [Support Vector Classifier (SVC)](./03-svm-classifier.md) | `svc` | Margin / Kernel |
| 04 | [Decision Tree Classifier](./04-decision-tree-classifier.md) | `decision_tree_classifier` | Axis-Aligned Tree |
| 05 | [Random Forest Classifier](./05-random-forest-classifier.md) | `random_forest_classifier` | Bagged Tree Ensemble |
| 06 | [Gradient Boosting Classifiers](./06-gradient-boosting-classifiers.md) | `gbc`, `hist_gbc`, `xgb_classifier`, `lgbm_classifier`, CatBoost | Boosted Tree Ensembles |
| 07 | [AdaBoost Classifier](./07-adaboost.md) | `adaboost` | Reweighted Boosting |
| 08 | [Voting and Stacking](./08-voting-and-stacking.md) | `VotingClassifier`, `StackingClassifier` | Meta-Ensembles |
| 09 | [LDA and QDA](./09-lda-and-qda.md) | `lda`, `qda` | Gaussian Discriminant Analysis |
| 10 | [MLP Classifier](./10-mlp-classifier.md) | `mlp_classifier` | Feedforward Neural Network |
| 11 | [Multiclass and Multilabel Strategies](./11-multiclass-and-multilabel-strategies.md) | `OneVsRestClassifier`, `OneVsOneClassifier` | Decomposition Strategies |

---

## How to Read These Cards

- **Shared Preprocessing & Evaluation:** All preprocessing recipes (`numeric_scaled`, `categorical_onehot`, `categorical_ordinal`, etc.) live in [`../02-preprocessing-toolkit/`](../02-preprocessing-toolkit/README.md). All metrics live in [`../14-evaluation-toolkit/`](../14-evaluation-toolkit/README.md).
- **Model Registry:** Model keys map to `ml_toolkit.model_zoo.get_model` in [`../03-model-registry/`](../03-model-registry/README.md).
- **Postprocessing:** Probability calibration and threshold tuning live in [`../13-postprocessing-toolkit/`](../13-postprocessing-toolkit/README.md).
- **Baseline Rule:** Always benchmark [`00-logistic-regression.md`](./00-logistic-regression.md) (or a dummy baseline) before jumping to boosted trees or neural nets.

---

**Navigation:** [Prev: Module 04 — Regression Models](../04-regression-models/README.md) | [Track Index](../README.md) | [Next: 00 — Logistic Regression](./00-logistic-regression.md)
