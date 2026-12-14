# Machine Learning Glossary (`GLOSSARY.md`)

> Concise A–Z definitions of core Machine Learning terms, with direct links to the relevant modules (`00`–`20`).

[A](#a) · [B](#b) · [C](#c) · [D](#d) · [E](#e) · [F](#f) · [G](#g) · [H](#h) · [I](#i) · [K](#k) · [L](#l) · [M](#m) · [N](#n) · [O](#o) · [P](#p) · [Q](#q) · [R](#r) · [S](#s) · [T](#t) · [U](#u) · [V](#v) · [W](#w) · [X](#x) · [Z](#z)

---

## A
- **Accuracy:** Fraction of total predictions that are correct; misleading under class imbalance. → [`14-evaluation-toolkit/`](./14-evaluation-toolkit/README.md)
- **Activation Function:** Non-linear function (e.g., ReLU, GELU, Sigmoid) applied to neural network layer outputs so networks can learn non-linear mappings. → [`11-neural-network-models/`](./11-neural-network-models/README.md)
- **AUC-ROC:** Area Under the Receiver Operating Characteristic curve; measures ranking quality across all classification thresholds. → [`14-evaluation-toolkit/`](./14-evaluation-toolkit/README.md)
- **AUC-PR (Average Precision):** Area under the Precision-Recall curve; preferred over AUC-ROC on heavily imbalanced datasets. → [`14-evaluation-toolkit/`](./14-evaluation-toolkit/README.md)
- **Autocorrelation (ACF / PACF):** Correlation of a time series with lagged copies of itself; guides AR/MA order selection. → [`10-time-series-models/`](./10-time-series-models/README.md)
- **Autoencoder:** Neural network trained to reconstruct its input through a low-dimensional bottleneck, used for compression and anomaly detection. → [`08-anomaly-detection-models/`](./08-anomaly-detection-models/README.md), [`11-neural-network-models/`](./11-neural-network-models/README.md)

## B
- **Bagging (Bootstrap Aggregating):** Training independent models on bootstrap samples and averaging/voting to reduce variance (e.g., Random Forest). → [`04-regression-models/`](./04-regression-models/README.md), [`05-classification-models/`](./05-classification-models/README.md)
- **Baseline (Dummy Model):** Trivial reference predictor (mean, median, most-frequent class) that every real model must beat. → [`14-evaluation-toolkit/01-baselines-and-sanity-checks.md`](./14-evaluation-toolkit/01-baselines-and-sanity-checks.md)
- **Bias (Inductive Bias):** Set of assumptions a learning algorithm makes to generalize beyond training data (e.g., linearity, axis-aligned splits). → [`01-foundations/`](./01-foundations/README.md)
- **Bias-Variance Trade-Off:** Decomposition of expected generalization error into squared bias (underfitting), variance (overfitting), and irreducible noise. → [`01-foundations/`](./01-foundations/README.md)
- **Boosting:** Sequential ensemble training where each new learner corrects the residuals or gradients of the combined prior learners. → [`04-regression-models/`](./04-regression-models/README.md), [`05-classification-models/`](./05-classification-models/README.md)
- **Brier Score:** Mean squared error between predicted probabilities and binary outcomes; measures both calibration and discrimination. → [`13-postprocessing-toolkit/`](./13-postprocessing-toolkit/README.md), [`14-evaluation-toolkit/`](./14-evaluation-toolkit/README.md)

## C
- **Calibration:** Alignment between predicted probabilities and true empirical frequencies (e.g., Platt scaling, isotonic regression). → [`13-postprocessing-toolkit/02-probability-calibration.md`](./13-postprocessing-toolkit/02-probability-calibration.md)
- **Class Imbalance:** Skewed target distribution where one class is rare; handled via class weights, resampling, or threshold tuning. → [`02-preprocessing-toolkit/09-imbalanced-data.md`](./02-preprocessing-toolkit/09-imbalanced-data.md)
- **Collaborative Filtering:** Recommender approach predicting user preferences from historical user-item interactions. → [`09-recommenders-and-association/`](./09-recommenders-and-association/README.md)
- **Collinearity / Multicollinearity:** High linear correlation among input features, inflating variance of linear model coefficients. → [`04-regression-models/`](./04-regression-models/README.md)
- **ColumnTransformer:** scikit-learn transformer applying distinct preprocessing pipelines to numeric, categorical, and text columns without leakage. → [`02-preprocessing-toolkit/13-building-pipelines-with-columntransformer.md`](./02-preprocessing-toolkit/13-building-pipelines-with-columntransformer.md)
- **Concept Drift:** Shift in the conditional relationship $P(y \mid X)$ over time, degrading model accuracy even if $P(X)$ looks stable. → [`17-saving-serving-and-monitoring/04-drift-monitoring.md`](./17-saving-serving-and-monitoring/04-drift-monitoring.md)
- **Confusion Matrix:** Table of True Positives, False Positives, True Negatives, and False Negatives at a chosen threshold. → [`14-evaluation-toolkit/`](./14-evaluation-toolkit/README.md)
- **Cross-Validation (CV):** Partitioning data into $k$ folds (stratified, grouped, or time-ordered) to estimate generalization performance reliably. → [`14-evaluation-toolkit/02-cross-validation-recipes.md`](./14-evaluation-toolkit/02-cross-validation-recipes.md)
- **Curse of Dimensionality:** Exponential growth in volume as feature count increases, making distances concentrate and neighbors sparse. → [`07-dimensionality-reduction-models/`](./07-dimensionality-reduction-models/README.md)

## D
- **Data Drift (Covariate Shift):** Change in input feature distribution $P(X)$ between training and production data. → [`17-saving-serving-and-monitoring/04-drift-monitoring.md`](./17-saving-serving-and-monitoring/04-drift-monitoring.md)
- **Data Leakage:** Using information during training/preprocessing that would not be available at inference time (e.g., fitting a scaler before splitting). → [`02-preprocessing-toolkit/15-common-preprocessing-mistakes.md`](./02-preprocessing-toolkit/15-common-preprocessing-mistakes.md)
- **DBSCAN:** Density-based clustering algorithm that discovers arbitrarily shaped clusters and labels sparse points as noise. → [`06-clustering-models/`](./06-clustering-models/README.md)
- **Decision Boundary:** Hypersurface in feature space separating predicted classes. → [`05-classification-models/`](./05-classification-models/README.md)
- **Dendrogram:** Tree diagram recording hierarchical merges or splits in agglomerative clustering. → [`06-clustering-models/`](./06-clustering-models/README.md)
- **Dimensionality Reduction:** Projecting high-dimensional features into a lower-dimensional space while preserving variance, structure, or separability. → [`07-dimensionality-reduction-models/`](./07-dimensionality-reduction-models/README.md)

## E
- **Early Stopping:** Halting iterative training (GBDTs or neural nets) when validation loss stops improving for `patience` rounds. → [`15-tuning-and-selection/02-early-stopping.md`](./15-tuning-and-selection/02-early-stopping.md)
- **ElasticNet:** Linear model combining L1 (Lasso) and L2 (Ridge) penalties. → [`04-regression-models/`](./04-regression-models/README.md)
- **Empirical Risk Minimization (ERM):** Training paradigm minimizing average loss over observed training samples plus optional regularization. → [`01-foundations/`](./01-foundations/README.md)
- **Epoch:** One full pass over the entire training dataset during iterative optimization. → [`11-neural-network-models/`](./11-neural-network-models/README.md)
- **Explained Variance Ratio:** Fraction of total dataset variance captured by each principal component in PCA. → [`07-dimensionality-reduction-models/`](./07-dimensionality-reduction-models/README.md)

## F
- **F1 Score:** Harmonic mean of precision and recall: $2PR / (P + R)$. → [`14-evaluation-toolkit/`](./14-evaluation-toolkit/README.md)
- **Feature Engineering:** Transforming raw domain attributes (ratios, lags, aggregations, interactions) into informative model inputs. → [`02-preprocessing-toolkit/07-feature-engineering.md`](./02-preprocessing-toolkit/07-feature-engineering.md)
- **Feature Importance (Permutation):** Drop in validation score when a single feature's values are randomly shuffled. → [`16-explainability-and-fairness/00-permutation-importance.md`](./16-explainability-and-fairness/00-permutation-importance.md)

## G
- **Gaussian Mixture Model (GMM):** Probabilistic clustering modeling data as a weighted sum of multivariate Gaussian distributions via EM. → [`06-clustering-models/`](./06-clustering-models/README.md)
- **Gradient Boosting (GBDT):** Additive tree ensemble fitting each new tree to the negative gradient of the loss function. → [`04-regression-models/`](./04-regression-models/README.md), [`05-classification-models/`](./05-classification-models/README.md)
- **Gradient Descent:** First-order optimization updating parameters opposite to the loss gradient ($\theta \leftarrow \theta - \eta \nabla_\theta \mathcal{L}$). → [`01-foundations/`](./01-foundations/README.md)
- **Grid Search:** Exhaustive hyperparameter evaluation over a discrete Cartesian product of candidate values. → [`15-tuning-and-selection/00-grid-random-and-optuna-search.md`](./15-tuning-and-selection/00-grid-random-and-optuna-search.md)

## H
- **Hinge Loss:** Margin-based classification loss $\max(0, 1 - y \hat{y})$ used by Support Vector Machines. → [`05-classification-models/`](./05-classification-models/README.md)
- **Huber Loss:** Robust regression loss combining quadratic error near zero with linear error for large residuals. → [`04-regression-models/`](./04-regression-models/README.md)
- **Hyperparameter:** Configuration parameter set before training (e.g., `max_depth`, `C`, `learning_rate`), distinct from learned weights. → [`15-tuning-and-selection/`](./15-tuning-and-selection/README.md)

## I
- **Imputation:** Replacing missing values (`NaN`) with statistics (mean, median, mode) or model-based estimates inside a pipeline. → [`02-preprocessing-toolkit/03-missing-values.md`](./02-preprocessing-toolkit/03-missing-values.md)
- **Isolation Forest:** Unsupervised anomaly detector that isolates outliers using random feature splits; anomalies have shorter average path lengths. → [`08-anomaly-detection-models/`](./08-anomaly-detection-models/README.md)

## K
- **k-Means:** Centroid-based clustering minimizing within-cluster sum of squared distances (inertia). → [`06-clustering-models/`](./06-clustering-models/README.md)
- **Kernel Trick:** Computing inner products in a high-dimensional feature space implicitly via a kernel function (e.g., RBF) without explicit coordinates. → [`05-classification-models/`](./05-classification-models/README.md), [`07-dimensionality-reduction-models/`](./07-dimensionality-reduction-models/README.md)
- **k-Nearest Neighbors (KNN):** Non-parametric lazy learner predicting from the $k$ closest training points in scaled feature space. → [`04-regression-models/`](./04-regression-models/README.md), [`05-classification-models/`](./05-classification-models/README.md)

## L
- **L1 Regularization (Lasso):** Penalty proportional to $\sum |w_i|$ that drives weak feature weights to exact zero (sparse feature selection). → [`01-foundations/`](./01-foundations/README.md), [`04-regression-models/`](./04-regression-models/README.md)
- **L2 Regularization (Ridge):** Penalty proportional to $\sum w_i^2$ that shrinks correlated weights smoothly toward zero without exact sparsity. → [`01-foundations/`](./01-foundations/README.md), [`04-regression-models/`](./04-regression-models/README.md)
- **Learning Curve:** Plot of training and validation scores vs. training set size to diagnose high bias vs. high variance. → [`14-evaluation-toolkit/03-learning-and-validation-curves.md`](./14-evaluation-toolkit/03-learning-and-validation-curves.md)
- **Log-Loss (Cross-Entropy):** Proper scoring rule penalizing confident wrong probability predictions: $-\frac{1}{N}\sum [y \log p + (1-y)\log(1-p)]$. → [`05-classification-models/`](./05-classification-models/README.md), [`14-evaluation-toolkit/`](./14-evaluation-toolkit/README.md)

## M
- **MAE / RMSE:** Regression error metrics: Mean Absolute Error (median-seeking, outlier-robust) vs. Root Mean Squared Error (mean-seeking, penalizes large errors). → [`14-evaluation-toolkit/00-metrics-by-task.md`](./14-evaluation-toolkit/00-metrics-by-task.md)
- **Markov Decision Process (MDP):** Mathematical framework $(S, A, P, R, \gamma)$ for sequential decision-making in Reinforcement Learning. → [`12-reinforcement-learning-models/`](./12-reinforcement-learning-models/README.md)
- **Matrix Factorization:** Decomposing a sparse user-item matrix into low-rank latent user and item embeddings. → [`09-recommenders-and-association/`](./09-recommenders-and-association/README.md)

## N
- **Nested Cross-Validation:** Outer CV loop for unbiased generalization estimation wrapping an inner CV loop for hyperparameter tuning. → [`15-tuning-and-selection/01-nested-cross-validation.md`](./15-tuning-and-selection/01-nested-cross-validation.md)
- **Normalization / Standardization:** Scaling features (e.g., `StandardScaler` zero-mean unit-variance, `MinMaxScaler` $[0, 1]$) required by distance and gradient models. → [`02-preprocessing-toolkit/05-scaling-and-transforms.md`](./02-preprocessing-toolkit/05-scaling-and-transforms.md)

## O
- **One-Hot Encoding:** Representing a categorical variable with $K$ levels as $K$ (or $K-1$) binary indicator columns. → [`02-preprocessing-toolkit/06-encoding-categoricals.md`](./02-preprocessing-toolkit/06-encoding-categoricals.md)
- **ONNX (Open Neural Network Exchange):** Portable serialized graph format for cross-runtime inference (e.g., ONNX Runtime). → [`17-saving-serving-and-monitoring/01-onnx-export.md`](./17-saving-serving-and-monitoring/01-onnx-export.md)
- **Out-of-Bag (OOB) Error:** Internal validation estimate in bagging/Random Forests computed on samples omitted from each tree's bootstrap draw. → [`05-classification-models/`](./05-classification-models/README.md)
- **Overfitting:** Model memorizing training noise, yielding low training error but high validation/test error. → [`01-foundations/`](./01-foundations/README.md)

## P
- **Partial Dependence Plot (PDP) / ICE:** Global average (PDP) and per-instance (ICE) effect of varying 1–2 features on model predictions. → [`16-explainability-and-fairness/02-pdp-and-ice.md`](./16-explainability-and-fairness/02-pdp-and-ice.md)
- **PCA (Principal Component Analysis):** Linear orthogonal projection onto directions of maximum variance. → [`07-dimensionality-reduction-models/`](./07-dimensionality-reduction-models/README.md)
- **Pipeline:** Chained sequence of transformers and a final estimator ensuring identical, leak-free transforms at fit and predict time. → [`02-preprocessing-toolkit/13-building-pipelines-with-columntransformer.md`](./02-preprocessing-toolkit/13-building-pipelines-with-columntransformer.md)
- **Precision & Recall:** Precision $= TP/(TP+FP)$ (purity of positive predictions); Recall $= TP/(TP+FN)$ (coverage of actual positives). → [`14-evaluation-toolkit/00-metrics-by-task.md`](./14-evaluation-toolkit/00-metrics-by-task.md)
- **PSI (Population Stability Index):** Metric quantifying distribution shift between baseline and current feature/score bins. → [`17-saving-serving-and-monitoring/04-drift-monitoring.md`](./17-saving-serving-and-monitoring/04-drift-monitoring.md)

## Q
- **Q-Learning:** Off-policy value-based RL algorithm learning action-value function $Q(s, a)$ via Bellman updates. → [`12-reinforcement-learning-models/`](./12-reinforcement-learning-models/README.md)
- **Quantile Regression:** Predicting conditional quantiles (e.g., 10th/50th/90th percentiles) via pinball loss for prediction intervals. → [`04-regression-models/`](./04-regression-models/README.md), [`13-postprocessing-toolkit/05-confidence-and-prediction-intervals.md`](./13-postprocessing-toolkit/05-confidence-and-prediction-intervals.md)

## R
- **Random Forest:** Bagged ensemble of decorrelated decision trees using bootstrap sampling and random feature subsets per split. → [`04-regression-models/`](./04-regression-models/README.md), [`05-classification-models/`](./05-classification-models/README.md)
- **Regularization:** Constraining model complexity (penalties, depth limits, dropout, early stopping) to reduce variance and prevent overfitting. → [`01-foundations/`](./01-foundations/README.md)

## S
- **SHAP (SHapley Additive exPlanations):** Game-theoretic attribution assigning each feature a fair contribution to an individual prediction. → [`16-explainability-and-fairness/01-shap.md`](./16-explainability-and-fairness/01-shap.md)
- **Silhouette Score:** Unsupervised clustering metric comparing intra-cluster cohesion to nearest-cluster separation in $[-1, 1]$. → [`06-clustering-models/`](./06-clustering-models/README.md)
- **Stratified Split:** Train/test or CV split preserving target class proportions across every fold. → [`02-preprocessing-toolkit/02-splitting-strategies.md`](./02-preprocessing-toolkit/02-splitting-strategies.md)
- **Support Vector Machine (SVM):** Maximum-margin classifier/regressor separating classes with support vectors and optional kernel projections. → [`04-regression-models/`](./04-regression-models/README.md), [`05-classification-models/`](./05-classification-models/README.md)

## T
- **Target Encoding:** Replacing categorical levels with smoothed out-of-fold target statistics; must be computed strictly inside CV folds. → [`02-preprocessing-toolkit/06-encoding-categoricals.md`](./02-preprocessing-toolkit/06-encoding-categoricals.md)
- **Threshold Tuning:** Selecting a probability cutoff $\tau \neq 0.5$ to optimize business cost, F1, or recall constraints. → [`13-postprocessing-toolkit/03-threshold-selection.md`](./13-postprocessing-toolkit/03-threshold-selection.md)
- **t-SNE / UMAP:** Non-linear manifold embeddings for 2D/3D visualization of high-dimensional neighborhoods. → [`07-dimensionality-reduction-models/`](./07-dimensionality-reduction-models/README.md)

## U
- **Underfitting:** Model too simple to capture underlying signal, producing high training and high validation error. → [`01-foundations/`](./01-foundations/README.md)

## V
- **Validation Curve:** Plot of training and validation scores against a single hyperparameter to locate the underfitting/overfitting sweet spot. → [`14-evaluation-toolkit/03-learning-and-validation-curves.md`](./14-evaluation-toolkit/03-learning-and-validation-curves.md)

## W
- **Walk-Forward Validation:** Expanding or sliding-window time-series CV where training data always precedes validation data chronologically. → [`10-time-series-models/`](./10-time-series-models/README.md), [`14-evaluation-toolkit/02-cross-validation-recipes.md`](./14-evaluation-toolkit/02-cross-validation-recipes.md)

## X
- **XGBoost:** Regularized second-order gradient boosted decision tree library supporting sparse/missing-aware splits and histogram acceleration. → [`04-regression-models/`](./04-regression-models/README.md), [`05-classification-models/`](./05-classification-models/README.md)

## Z
- **Zero-Shot Baseline / Dummy:** Baseline predicting constant or prior-distribution outputs to anchor minimum acceptable model performance. → [`05-classification-models/`](./05-classification-models/README.md), [`14-evaluation-toolkit/01-baselines-and-sanity-checks.md`](./14-evaluation-toolkit/01-baselines-and-sanity-checks.md)

---

**Navigation:** [Track README](./README.md) | [Track Index](./INDEX.md) | [Roadmap](./ROADMAP.md) | [Contributing](./CONTRIBUTING.md)
