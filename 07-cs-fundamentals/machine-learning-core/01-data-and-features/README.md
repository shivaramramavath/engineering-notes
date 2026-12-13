# Module 01: Data & Feature Engineering (`01-data-and-features/`)

> **Scope:** Data cleaning and missing-value mechanisms (MCAR/MAR/MNAR), feature scaling and categorical encoding, feature engineering and selection (filter/wrapper/embedded), handling imbalanced datasets, and Principal Component Analysis (PCA).

---

## Contents

| # | Topic | File | Level | Status |
| :-: | :--- | :--- | :---: | :---: |
| 00 | Data Cleaning & Missing Values | [`00-data-cleaning-and-missing-values.md`](./00-data-cleaning-and-missing-values.md) | Beginner | Complete |
| 01 | Feature Scaling & Categorical Encoding | [`01-scaling-and-encoding.md`](./01-scaling-and-encoding.md) | Beginner | Complete |
| 02 | Feature Engineering & Selection | [`02-feature-engineering-and-selection.md`](./02-feature-engineering-and-selection.md) | Intermediate | Complete |
| 03 | Handling Imbalanced Data | [`03-imbalanced-data.md`](./03-imbalanced-data.md) | Intermediate | Complete |
| 04 | Dimensionality Reduction & PCA | [`04-dimensionality-reduction-pca.md`](./04-dimensionality-reduction-pca.md) | Intermediate | Complete |

---

## Learning Outcomes
- Diagnose missingness mechanisms (MCAR, MAR, MNAR) and apply leak-free imputation + missingness indicators.
- Choose the right scaler (Standard, Min-Max, Robust) and encoder (One-Hot, Ordinal, Target) for each model family.
- Engineer domain features and select informative subsets using filter, wrapper, and embedded methods.
- Handle severe class imbalance using class weights, resampling (SMOTE/undersampling inside CV), and threshold/metric alignment.
- Derive and interpret PCA via covariance eigendecomposition, SVD, and explained variance ratios.

## Prerequisites
- [`00-foundations/`](../00-foundations/README.md) — Splits, cross-validation, bias-variance, regularisation, and data leakage.

## Next Module
- [`02-supervised-algorithms/`](../02-supervised-algorithms/README.md) — Linear/logistic regression, kNN, Naive Bayes, SVM, Decision Trees, Random Forest, and Gradient Boosting.
