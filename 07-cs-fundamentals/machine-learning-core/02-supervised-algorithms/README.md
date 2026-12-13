# Module 02: Supervised Learning Algorithms (`02-supervised-algorithms/`)

> **Scope:** Core supervised regression and classification algorithms—linear models, distance-based and probabilistic classifiers, margin-based SVMs, decision trees, bagging/Random Forests, boosting (GBDT/XGBoost/LightGBM/CatBoost), and a practical algorithm-selection framework.

## Contents
| # | Note | Focus | Status |
| :-: | :--- | :--- | :---: |
| 00 | [Linear Regression](./00-linear-regression.md) | OLS, Normal Equation, Gradient Descent, LINE assumptions, Ridge/Lasso | Complete |
| 01 | [Logistic Regression](./01-logistic-regression.md) | Sigmoid, log-odds, Binary Cross-Entropy, Softmax, separability | Complete |
| 02 | [k-Nearest Neighbors (kNN)](./02-knn.md) | Lazy learning, distance metrics, $k$ bias-variance, curse of dimensionality | Complete |
| 03 | [Naive Bayes](./03-naive-bayes.md) | Bayes' theorem, conditional independence, Laplace smoothing, variants | Complete |
| 04 | [Support Vector Machines (SVM)](./04-svm.md) | Max-margin hyperplane, support vectors, $C$/$\gamma$, kernel trick | Complete |
| 05 | [Decision Trees](./05-decision-trees.md) | CART, Gini & Entropy/Info Gain numericals, pruning, extrapolation | Complete |
| 06 | [Random Forest and Bagging](./06-random-forest-and-bagging.md) | Bootstrap ($63.2\%$), OOB ($36.8\%$), tree decorrelation, Extra-Trees | Complete |
| 07 | [Boosting, Gradient Boosting & XGBoost](./07-boosting-gradient-boosting-xgboost.md) | AdaBoost, pseudo-residuals, 2nd-order Taylor, LightGBM, CatBoost | Complete |
| 08 | [Choosing a Supervised Algorithm](./08-choosing-an-algorithm.md) | $n$ vs. $d$, tabular vs. unstructured, latency, calibration, NFL | Complete |

## Learning Outcomes
- Derive and compute worked numericals for OLS, Logistic Regression, Naive Bayes (with Laplace smoothing), Decision Tree splits (Gini & Information Gain), and Gradient Boosting residual steps.
- Explain the bias-variance effect of every major hyperparameter ($k$, $C$, $\gamma$, `max_depth`, `n_estimators`, `learning_rate`).
- Select and justify the right supervised algorithm under real-world constraints (data scale, missingness, extrapolation, latency, interpretability).

## Prerequisites
- [Module 00: ML Foundations](../00-foundations/README.md)
- [Module 01: Data & Features](../01-data-and-features/README.md)

## Next Module
- [Module 03: Unsupervised Learning](../03-unsupervised/README.md)
