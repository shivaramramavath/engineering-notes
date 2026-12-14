# Machine Learning Interview Question Bank (`00-ml-interview-bank.md`)

> **Coverage:** 30 rapid-fire one-liners + 85 graded `<details>` Q&As (`[Basic]`, `[Intermediate]`, `[Advanced]`) across 10 core topics.
> **Companion Bank:** For broader mathematical derivations, deep-learning theory, and LLM/CV/NLP questions, see [`07-cs-fundamentals/machine-learning-core/10-interview-bank/00-ml-interview-bank.md`](../../../07-cs-fundamentals/machine-learning-core/10-interview-bank/00-ml-interview-bank.md).

---

## 1. How to Structure Your Answer

1. **Direct Answer First:** State the definition, decision, or trade-off in 1–2 crisp sentences.
2. **Mechanism:** Explain *why* or *how* it works internally (loss function, split criterion, geometry, or pipeline step).
3. **Trade-Offs ("It Depends"):** Name the deciding data regime, failure mode, or production constraint.

---

## 2. Rapid-Fire One-Liners (30 Questions)

| # | Question | One-Line Answer |
| :-: | :--- | :--- |
| 1 | What is the Bias-Variance Trade-off? | Total expected error decomposes into irreducible noise $\sigma^2$ plus $\text{Bias}^2$ (underfitting) and $\text{Variance}$ (overfitting). |
| 2 | What is Data Leakage? | Information from outside the training fold—or from the future/target—inadvertently entering model training. |
| 3 | Why separate Train, Validation, and Test sets? | Train fits parameters, Validation selects hyperparameters/models, and Test provides a single unbiased generalisation estimate. |
| 4 | When is `GroupKFold` mandatory? | Whenever multiple rows belong to the same entity (patient, user, session) so entities never straddle train and validation. |
| 5 | Why do linear and distance models need feature scaling? | Gradient descent converges faster, distance metrics are dominated by large-scale units, and L1/L2 penalties penalise coefficients fairly only on matched scales. |
| 6 | Do decision trees need feature scaling? | No—trees split on monotonic feature thresholds and are invariant to monotonic transformations. |
| 7 | `StandardScaler` vs. `RobustScaler`? | `StandardScaler` centres by mean/std (sensitive to outliers); `RobustScaler` centres by median/IQR (outlier-resistant). |
| 8 | One-Hot Encoding vs. Target Encoding? | One-Hot creates binary indicator columns (explodes on high cardinality); Target Encoding maps categories to smoothed out-of-fold target means. |
| 9 | L1 (Lasso) vs. L2 (Ridge) regularisation? | L1 ($\sum \|w_i\|$) induces exact zeros (feature selection); L2 ($\sum w_i^2$) shrinks correlated weights smoothly together. |
| 10 | Why use Log-Loss (BCE) instead of MSE for Logistic Regression? | Binary Cross-Entropy is convex in weights and penalises confident wrong predictions logarithmically without sigmoid gradient saturation. |
| 11 | What does SVM's `C` parameter control? | The penalty for margin violations: small `C` widens the margin (higher bias), large `C` fits training points tightly (higher variance). |
| 12 | Bagging vs. Boosting? | Bagging trains independent models in parallel to cut variance (Random Forest); Boosting trains sequential models on residuals/gradients to cut bias (GBDT). |
| 13 | Why does Random Forest subsample features (`max_features`)? | To decorrelate individual trees so averaging their predictions achieves greater variance reduction. |
| 14 | What makes XGBoost and LightGBM fast on large tabular data? | Histogram binning of continuous features, second-order Taylor gradients (Hessians), and sparsity-aware split finding. |
| 15 | k-Means vs. DBSCAN? | k-Means partitions data into $k$ spherical equal-variance clusters; DBSCAN discovers arbitrary-shaped dense clusters and flags sparse points as noise. |
| 16 | Why must you centre and scale before PCA? | PCA maximises variance; unscaled features with larger numeric units dominate the principal components regardless of signal. |
| 17 | How does Isolation Forest detect anomalies? | It builds random trees and flags points with short average path lengths—anomalies are few and different, so they isolate near the root. |
| 18 | Why use `TimeSeriesSplit` instead of random K-Fold for forecasting? | Random splitting leaks future autocorrelated observations into past training folds, inflating offline accuracy. |
| 19 | Precision vs. Recall? | Precision is $\text{TP}/(\text{TP}+\text{FP})$ (how clean positive predictions are); Recall is $\text{TP}/(\text{TP}+\text{FN})$ (how many actual positives are caught). |
| 20 | ROC-AUC vs. PR-AUC? | ROC-AUC plots TPR vs. FPR (insensitive to class prevalence); PR-AUC plots Precision vs. Recall and exposes false-positive inflation on rare classes. |
| 21 | What is Probability Calibration? | Ensuring predicted probability $p$ matches empirical positive frequency $p$, measured by Brier score and Expected Calibration Error (ECE). |
| 22 | Adam vs. AdamW? | AdamW decouples L2 weight decay from the adaptive gradient moment update, preventing large-gradient weights from being under-regularised. |
| 23 | BatchNorm vs. LayerNorm? | BatchNorm normalises across the batch dimension (sensitive to small batches); LayerNorm normalises across features per sample (standard in Transformers). |
| 24 | Q-Learning vs. SARSA? | Q-Learning is off-policy (updates toward $\max_{a'} Q(s', a')$); SARSA is on-policy (updates using the actual next action $a'$ taken). |
| 25 | Permutation Importance vs. Impurity Importance (MDI)? | MDI is biased toward high-cardinality features on training data; Permutation Importance measures actual metric drop on held-out validation data. |
| 26 | SHAP vs. LIME? | SHAP computes exact or consistent game-theoretic Shapley attributions; LIME fits a local linear surrogate around perturbed neighbours. |
| 27 | Why are `pickle` and `joblib` unsafe for untrusted model artifacts? | Both execute arbitrary Python bytecode during deserialisation (Remote Code Execution risk); prefer `skops` or ONNX for untrusted boundaries. |
| 28 | Data Drift vs. Concept Drift? | Data drift (covariate shift) changes $P(X)$; Concept drift changes the conditional relationship $P(Y \mid X)$. |
| 29 | What does PSI $\ge 0.25$ indicate? | A significant population distribution shift between baseline and production data that warrants investigation or retraining. |
| 30 | Shadow Deployment vs. Canary Rollout? | Shadow mirrors live traffic to the new model without affecting users; Canary routes a small live fraction (e.g., 5%) of user decisions to the new model. |

---

## 3. Graded Questions by Topic

### Topic 1: Foundations & Leakage

> Related module: [`01-foundations/`](../01-foundations/README.md)

<details>
<summary>1. [Basic] Explain the Bias-Variance Trade-off and how it relates to underfitting and overfitting.</summary>

- **Concise Answer:** Bias is systematic error from overly rigid model assumptions (underfitting), whereas variance is error from sensitivity to finite training-set fluctuations (overfitting). Total expected squared error decomposes into $\text{Bias}^2 + \text{Variance} + \sigma^2$, so optimal generalisation sits at the capacity sweet spot that minimises their sum.
- **Go Deeper:** Formally, $\mathbb{E}[(y - \hat{f}(x))^2] = (\mathbb{E}[\hat{f}(x)] - f(x))^2 + \mathbb{E}[(\hat{f}(x) - \mathbb{E}[\hat{f}(x)])^2] + \sigma^2$. Ensembling attacks each term differently: Bagging (Random Forest) averages high-variance trees to cut variance, while Boosting (GBDT) fits sequential residuals to reduce bias.
- **Likely Follow-Up:** *Can a model exhibit both high bias and high variance?* Yes—for example, an unregularised high-degree polynomial fit on noisy data missing key predictive features.
- **Common Trap:** Claiming that a deeper network or more data can eliminate $\sigma^2$; irreducible noise is inherent to the data-generating process.
</details>

<details>
<summary>2. [Basic] What is data leakage, and what are the three most common ways it occurs in tabular ML?</summary>

- **Concise Answer:** Data leakage happens when information from outside the training fold—or information unavailable at prediction time—enters training, inflating offline CV while failing in production. The three classic culprits are: (1) fitting scalers, imputers, or encoders on the full dataset before splitting, (2) including target-derived or post-outcome features, and (3) randomly splitting grouped or temporal rows.
- **Go Deeper:** In `ml_toolkit`, wrapping preprocessing inside a scikit-learn `Pipeline` ensures `fit_transform` runs strictly on each training fold and `transform` runs on validation/test folds. Target leakage often hides in operational columns like `refund_issued_date` or `collections_agency_flag` when predicting default at loan origination.
- **Likely Follow-Up:** *You see 0.999 ROC-AUC on a hard real-world problem—what do you check first?* Inspect top feature importances / SHAP values for proxy target columns, check for duplicate/near-duplicate rows across splits, and audit timestamp ordering.
- **Common Trap:** Assuming `train_test_split` alone prevents leakage while running `df.fillna(df.mean())` or `SMOTE` on the full dataset beforehand.
</details>

<details>
<summary>3. [Basic] Why do we need a separate Validation set (or CV) in addition to Train and Test sets?</summary>

- **Concise Answer:** Using the Test set to choose algorithms, tune hyperparameters, or pick thresholds leaks Test information into model selection ("adaptive overfitting"), turning the Test score into an optimistic bias estimate. Validation guides all iterative decisions; Test is evaluated once at the end for an unbiased generalisation report.
- **Go Deeper:** On small-to-medium tabular datasets, $k$-fold cross-validation on the training split replaces a single fixed validation split, while keeping a stratified/grouped holdout test set untouched until final sign-off.
- **Likely Follow-Up:** *What happens if stakeholders ask you to tune on the Test set after seeing bad results?* You must treat that Test set as burned (now a validation set) and collect a fresh holdout split before claiming unbiased performance.
- **Common Trap:** Reporting the best CV score from `GridSearchCV` / Optuna as the final unbiased generalisation metric.
</details>

<details>
<summary>4. [Intermediate] When must you use `GroupKFold`, `StratifiedGroupKFold`, or `TimeSeriesSplit` instead of standard `KFold`?</summary>

- **Concise Answer:** Use `GroupKFold` (or `StratifiedGroupKFold` for imbalanced classification) when multiple rows belong to the same entity (patient, customer, device) so no entity appears in both train and validation. Use `TimeSeriesSplit` for temporal data so models never train on future observations to predict the past.
- **Go Deeper:** Standard `KFold` assumes i.i.d. rows. If a user has 50 transactions, random splitting lets the model memorise user-specific patterns that won't generalise to unseen users. For `TimeSeriesSplit` with forward-looking labels (e.g., 14-day churn), add an embargo/gap equal to the label horizon between train end and validation start.
- **Likely Follow-Up:** *How do you handle a dataset that is both grouped by user AND temporal?* Split primarily by time (cutoff date) for forward-in-time evaluation, and optionally filter or group within training folds depending on whether users recur in production.
- **Common Trap:** Applying `StratifiedKFold` to daily financial or sensor logs—stratification preserves class balance at the cost of mixing future and past timestamps.
</details>

<details>
<summary>5. [Intermediate] Distinguish Parametric vs. Non-Parametric models and how their capacity scales with data.</summary>

- **Concise Answer:** Parametric models assume a fixed functional form with a bounded number of parameters independent of dataset size $N$ (e.g., Linear/Logistic Regression, Naive Bayes). Non-parametric models let effective complexity grow with $N$ (e.g., k-NN, Decision Trees, RBF SVM).
- **Go Deeper:** Parametric models have lower variance and faster inference/training, making them strong baselines on small data, but suffer high bias if the true boundary is non-linear. Non-parametric models can approximate arbitrary functions as $N \to \infty$, but require regularisation (`min_samples_leaf`, `C`) and more data to control variance.
- **Likely Follow-Up:** *Are Neural Networks parametric?* Strictly speaking yes—a fixed architecture has a fixed parameter count—though heavily over-parameterised networks behave like flexible non-parametric smoothers.
- **Common Trap:** Saying "non-parametric means zero parameters"—it means the parameter/knot count is not fixed a priori.
</details>

<details>
<summary>6. [Intermediate] How do you use learning curves to diagnose high bias vs. high variance?</summary>

- **Concise Answer:** Plot training score and validation score against increasing training set size $N$. High bias shows both curves plateauing together at a poor score with a narrow gap; high variance shows a strong training score but a wide persistent gap to the validation score.
- **Go Deeper:** The diagnosis dictates the fix: for high bias, adding more rows will not help—increase model capacity, add domain features/interactions, or reduce regularisation. For high variance, collect more training data, increase regularisation, prune features, or switch to bagging.
- **Likely Follow-Up:** *What if validation error actually gets worse as $N$ increases?* That usually signals distribution shift across the added data, label noise, or a bug in how incremental subsets were sampled.
- **Common Trap:** Trying to fix an underfitting (high-bias) linear model by collecting 10x more training rows.
</details>

<details>
<summary>7. [Advanced] What is Nested Cross-Validation, and when is it worth the compute cost?</summary>

- **Concise Answer:** Nested CV uses an outer loop ($k_{\text{out}}$ folds) to estimate unbiased generalisation performance and an inner loop ($k_{\text{in}}$ folds) inside each outer training split to tune hyperparameters. It prevents hyperparameter selection optimism from leaking into the final performance estimate.
- **Go Deeper:** Standard CV with tuning searches $M$ hyperparameter configs and reports the winner's score, which has positive selection bias (especially on small datasets $N < 2{,}000$). Nested CV costs $k_{\text{out}} \times k_{\text{in}} \times M$ fits, so it is reserved for small datasets or rigorous algorithm benchmarking rather than million-row GBDT runs.
- **Likely Follow-Up:** *Does Nested CV return a single final model?* No—it returns an unbiased performance distribution; for deployment, you re-run the inner tuning procedure on the full dataset to produce the single production artifact.
- **Common Trap:** Confusing Nested CV with simple $k$-fold `GridSearchCV` (`refit=True`), which still evaluates the selected config on the same CV folds used to pick it.
</details>

<details>
<summary>8. [Advanced] Distinguish Covariate Shift, Label Shift, and Concept Drift in offline-to-online performance drops.</summary>

- **Concise Answer:** Covariate shift changes the input distribution $P(X)$ while $P(Y \mid X)$ stays fixed; Label shift changes $P(Y)$ while $P(X \mid Y)$ stays fixed; Concept drift changes the true input-output mapping $P(Y \mid X)$ itself.
- **Go Deeper:** Covariate shift (e.g., a new user demographic) can be detected immediately via PSI/KS tests on features and partially mitigated via importance weighting $w(x) = P_{\text{target}}(x)/P_{\text{source}}(x)$. Label shift (e.g., seasonal fraud spike) shifts optimal probability thresholds via Bayes' rule. Concept drift (e.g., fraudsters adapting tactics) invalidates the learned decision boundary and requires fresh labelled retraining.
- **Likely Follow-Up:** *Which shift can you detect without waiting for ground-truth labels?* Covariate shift (feature drift) and prediction drift $P(\hat{Y})$; concept drift strictly requires delayed ground-truth labels or human audit samples.
- **Common Trap:** Retraining a model on old labels when concept drift has occurred—you just reinforce the stale boundary.
</details>

---

### Topic 2: Preprocessing & Feature Engineering

> Related module: [`02-preprocessing-toolkit/`](../02-preprocessing-toolkit/README.md)

<details>
<summary>9. [Basic] Compare `StandardScaler`, `MinMaxScaler`, and `RobustScaler`. When does each win?</summary>

- **Concise Answer:** `StandardScaler` centres by mean and scales by unit variance (best for roughly Gaussian features in linear/SVM/NN models); `MinMaxScaler` maps values to $[0, 1]$ (best when bounded inputs are needed, e.g., image pixels or NNs); `RobustScaler` centres by median and scales by IQR (best when heavy outliers would distort mean/std or min/max).
- **Go Deeper:** All three are linear affine transforms, so they do not fix heavy skewness—if a feature spans orders of magnitude (e.g., income), apply `log1p` or `PowerTransformer` *before* scaling. Also note `StandardScaler(with_mean=False)` is required for sparse matrices to avoid densifying memory.
- **Likely Follow-Up:** *What happens if you apply `MinMaxScaler` on training data with max=100, and production sees 500?* Production receives `5.0`, outside $[0, 1]$—you must decide whether to clip or switch to `StandardScaler`/`RobustScaler`.
- **Common Trap:** Using `MinMaxScaler` on tabular data with a single extreme outlier, which squashes 99.9% of normal points into $[0.00, 0.01]$.
</details>

<details>
<summary>10. [Basic] Why are tree-based models invariant to monotonic feature scaling, while linear, distance, and neural models are not?</summary>

- **Concise Answer:** Decision trees evaluate rank-order threshold splits ($x_j \le t$); any strictly monotonic transform $g(x_j)$ preserves rank order, so the exact same split partitions exist at $g(t)$. Linear, k-NN, SVM, and neural models depend on dot products, Euclidean distances, or gradient magnitudes, all of which change with feature scale.
- **Go Deeper:** In Ridge/Lasso, an unscaled feature measured in millimetres vs. kilometres has a $10^6\times$ smaller coefficient, causing L1/L2 penalties to penalise the two features asymmetrically. In k-NN/SVM, a large-scale feature dominates Euclidean distance $\|x - x'\|_2$.
- **Likely Follow-Up:** *Are there any exceptions where scaling helps a tree ensemble?* Standard GBDTs/Random Forests are invariant, though histogram-based bin edges can shift negligibly; if you feed tree leaf embeddings into a linear model, scaling matters for the downstream linear layer.
- **Common Trap:** Including `StandardScaler` in a pure LightGBM pipeline and thinking it improves split quality—it only adds unnecessary transform overhead.
</details>

<details>
<summary>11. [Basic] Compare One-Hot Encoding, Ordinal Encoding, and Target Encoding for categorical features.</summary>

- **Concise Answer:** One-Hot Encoding creates binary indicator columns (ideal for low-cardinality nominal categories in linear/NN models); Ordinal Encoding maps categories to integers $0 \dots K-1$ (appropriate for true ordered categories or tree models); Target Encoding replaces each category with a smoothed target mean (ideal for high-cardinality nominal features).
- **Go Deeper:** One-Hot Encoding on a 10,000-level `zip_code` column creates 10,000 sparse columns, causing memory blow-up and shallow-tree fragmentation. Ordinal Encoding on *nominal* features in linear models imposes a false numeric ordering (`Red < Blue < Green`).
- **Likely Follow-Up:** *How do you handle unseen categories at inference time?* Set `handle_unknown="ignore"` in `OneHotEncoder`, `handle_unknown="use_encoded_value", unknown_value=-1` in `OrdinalEncoder`, or fall back to the global target prior in `TargetEncoder`.
- **Common Trap:** Using `OneHotEncoder(drop="first")` with Ridge/Lasso or trees—dropping a reference level is only needed for unregularised OLS to avoid exact multicollinearity, and it breaks symmetry under L1/L2 regularisation.
</details>

<details>
<summary>12. [Intermediate] Explain MCAR, MAR, and MNAR missingness mechanisms, and when to add missingness indicator flags.</summary>

- **Concise Answer:** MCAR (Missing Completely at Random) means missingness is independent of all data; MAR (Missing at Random) means missingness depends only on *observed* features; MNAR (Missing Not at Random) means missingness depends on the *unobserved value itself* (e.g., high earners omitting income). Add binary missingness indicators (`add_indicator=True` / `MissingIndicator`) whenever missingness is MAR or MNAR and carries predictive signal.
- **Go Deeper:** Under MCAR, simple or model-based imputation is unbiased. Under MAR, multivariate imputation (`IterativeImputer`) conditioned on observed covariates is unbiased. Under MNAR, no imputer can recover the true value without domain assumptions, so preserving the missingness flag lets the model learn from the fact that the value was omitted.
- **Likely Follow-Up:** *Do LightGBM and XGBoost need explicit missingness indicators?* They handle `NaN` natively by learning an optimal default split direction at each node, which already captures missingness signal—though explicit flags still help linear/NN models.
- **Common Trap:** Blindly dropping rows with any `NaN` (`dropna()`)—under MAR/MNAR this introduces severe selection bias and breaks at inference if production rows have missing fields.
</details>

<details>
<summary>13. [Intermediate] Compare `SimpleImputer`, `KNNImputer`, and `IterativeImputer` (MICE), including leakage and latency trade-offs.</summary>

- **Concise Answer:** `SimpleImputer` fills with univariate mean/median/mode ($O(N)$, fast at inference, ignores feature correlations). `KNNImputer` averages $k$ nearest training rows ($O(N_{\text{train}} \cdot D)$ per query—slow at online serving). `IterativeImputer` models each feature as a function of others round-robin (accurate under MAR, moderate inference cost).
- **Go Deeper:** All three must be fit strictly inside the training fold. `KNNImputer` requires feature scaling beforehand so large-scale columns don't dominate neighbour distances. For real-time APIs with `< 20 ms` SLAs, `SimpleImputer(strategy="median", add_indicator=True)` is often preferred over `KNNImputer`, which must ship the entire training reference matrix.
- **Likely Follow-Up:** *Why use median instead of mean in `SimpleImputer`?* Median is robust to skewed distributions and extreme outliers.
- **Common Trap:** Fitting `KNNImputer` on unscaled features or deploying it in a high-throughput microservice without checking memory/latency.
</details>

<details>
<summary>14. [Intermediate] How do `log1p`, Box-Cox, and Yeo-Johnson (`PowerTransformer`) handle skewed numerical features?</summary>

- **Concise Answer:** `log1p` ($\ln(1+x)$) compresses right-skewed non-negative counts/amounts ($x \ge 0$); Box-Cox searches for an optimal power $\lambda$ to make strictly positive data ($x > 0$) Gaussian; Yeo-Johnson generalises Box-Cox to support zero and negative values as well.
- **Go Deeper:** Linear models, GMMs, and k-NN assume roughly symmetric feature distributions; right-skewed income or transaction amounts cause a few large values to dominate gradients and distances. `PowerTransformer(method="yeo-johnson", standardize=True)` in scikit-learn learns $\lambda$ via MLE on the training fold and standardises afterward.
- **Likely Follow-Up:** *If you `log1p`-transform the target `y` in regression, what must you remember at prediction time?* Apply `np.expm1(y_pred)` to invert back to original units—and note that $\mathbb{E}[\exp(\hat{z})] \ne \exp(\mathbb{E}[\hat{z}])$ (Jensen's inequality), so smearing correction may be needed for unbiased mean predictions.
- **Common Trap:** Applying Box-Cox to a column containing `0` or negative values, which raises a `ValueError`.
</details>

<details>
<summary>15. [Advanced] How does scikit-learn's `TargetEncoder` prevent target leakage during training?</summary>

- **Concise Answer:** Naive target encoding leaks the row's own label into its feature value, causing severe overfitting on rare categories. Scikit-learn's `TargetEncoder` uses internal cross-fitting (out-of-fold encoding) during `fit_transform` combined with empirical-Bayes shrinkage (`smooth="auto"`) toward the global target mean.
- **Go Deeper:** For category $c$ with $n_c$ training samples in the out-of-fold split, the smoothed estimate blends the category mean $\bar{y}_c$ with the global prior $\bar{y}$: $\hat{e}_c = \frac{n_c \bar{y}_c + m \bar{y}}{n_c + m}$, where smoothing $m$ shrinks rare categories toward the prior. At `transform` (validation/test), it uses the full training fold statistics.
- **Likely Follow-Up:** *What happens if you call `.fit(X_train, y_train)` then `.transform(X_train)` separately instead of `.fit_transform(X_train, y_train)`?* Calling `.transform` on `X_train` bypasses the internal cross-fitting and re-introduces target leakage!
- **Common Trap:** Computing target means on the entire `X_train` outside CV before passing to `cross_val_score`.
</details>

<details>
<summary>16. [Advanced] Why build preprocessing with `ColumnTransformer` + `Pipeline` (`ml_toolkit/preprocess.py`), and what does `set_output(transform="pandas")` solve?</summary>

- **Concise Answer:** `ColumnTransformer` routes numeric, low-cardinality categorical, and high-cardinality categorical columns to distinct sub-pipelines in a single atomic estimator, preventing train/test schema drift and fold leakage. `set_output(transform="pandas")` preserves DataFrame column names across transforms instead of stripping them to raw NumPy arrays.
- **Go Deeper:** Preserving column names makes downstream feature selection, SHAP attribution plots, and drift monitoring (`ml_toolkit/monitor.py`) human-readable and bug-resistant. In `ml_toolkit/preprocess.py`, `build_preprocessor(...)` pairs numeric (`SimpleImputer` + optional `StandardScaler`/`RobustScaler`) and categorical (`SimpleImputer` + `OneHotEncoder`/`OrdinalEncoder`/`TargetEncoder`) branches cleanly.
- **Likely Follow-Up:** *What if a custom transformer returns a sparse matrix when `set_output(transform="pandas")` is enabled?* Sparse outputs are incompatible with dense pandas DataFrames unless `sparse_output=False` is set on `OneHotEncoder` (which is only safe when cardinality is bounded).
- **Common Trap:** Manually transforming `X_train` and `X_test` with separate `pd.get_dummies()` calls—mismatched category levels silently misalign columns.
</details>

<details>
<summary>17. [Advanced] When do polynomial/interaction features help, and how do you prevent feature explosion in high-dimensional tabular data?</summary>

- **Concise Answer:** Interaction features ($x_i \cdot x_j$, ratios, differences) let linear models capture non-linear decision boundaries without switching to trees. To prevent $O(D^2)$ combinatorial explosion, restrict `PolynomialFeatures(interaction_only=True)` to top domain features, or follow expansion with L1/ElasticNet regularisation or `SelectFromModel`.
- **Go Deeper:** Even GBDTs struggle to learn clean diagonal ratios (e.g., `debt / income` or `clicks / impressions`) because axis-aligned splits approximate diagonal lines via staircase steps; explicitly engineering ratio features often boosts tree ensembles too.
- **Likely Follow-Up:** *Should you scale before or after `PolynomialFeatures`?* Scale *after* (or both before and after if magnitudes are huge), because multiplying two large unscaled features creates extreme variance scales that distort regularisation.
- **Common Trap:** Running `PolynomialFeatures(degree=3)` on 100 one-hot-encoded columns, generating 170,000+ mostly-zero columns and OOMing.
</details>

---

### Topic 3: Regression

> Related module: [`04-regression-models/`](../04-regression-models/README.md)

<details>
<summary>18. [Basic] Compare OLS closed-form $(X^T X)^{-1} X^T y$ vs. SVD vs. Gradient Descent for Linear Regression.</summary>

- **Concise Answer:** The normal equation $(X^T X)^{-1} X^T y$ solves OLS in one step ($O(D^3 + ND^2)$) but fails when $X^T X$ is singular or ill-conditioned. Scikit-learn's `LinearRegression` uses SVD ($O(ND^2)$ for $N > D$), which is numerically stable even with collinearity; Gradient Descent (`SGDRegressor`) scales as $O(k \cdot N \cdot D)$ and wins when $D$ or $N$ is huge.
- **Go Deeper:** Forming $X^T X$ squares the condition number $\kappa(X)$, amplifying floating-point error. SVD avoids squaring $\kappa(X)$ and returns the minimum-norm least-squares solution when rank-deficient.
- **Likely Follow-Up:** *When does `SGDRegressor` outperform `LinearRegression`?* When $N > 10^6$ or $D > 10^4$ (e.g., sparse TF-IDF text regression), where SVD/matrix inversion is too slow or memory-heavy.
- **Common Trap:** Forgetting that `SGDRegressor` requires feature scaling and learning-rate tuning, whereas closed-form `LinearRegression` is scale-invariant (up to numerical precision).
</details>

<details>
<summary>19. [Basic] Compare Ridge (L2), Lasso (L1), and ElasticNet: geometry, sparsity, and correlated features.</summary>

- **Concise Answer:** Ridge adds $\alpha \sum w_j^2$ (circular constraint, shrinks correlated weights smoothly toward zero without exact sparsity). Lasso adds $\alpha \sum |w_j|$ (diamond constraint whose corners sit on axes, driving irrelevant weights to exact zero). ElasticNet combines both ($\alpha \rho \|w\|_1 + \frac{\alpha(1-\rho)}{2}\|w\|_2^2$), giving sparsity while keeping correlated feature groups together.
- **Go Deeper:** With $K$ strongly correlated features, Lasso arbitrarily picks one and zeros the rest, making feature selection unstable across bootstrap samples; Ridge splits weight evenly ($1/K$). ElasticNet (`l1_ratio` $\in (0, 1)$) stabilises Lasso when $D > N$ or multicollinearity is high.
- **Likely Follow-Up:** *What does `alpha = 0` correspond to?* Standard unregularised OLS.
- **Common Trap:** Leaving features unscaled before Ridge/Lasso—features with larger units will be under-penalised relative to smaller-unit features.
</details>

<details>
<summary>20. [Basic] Compare MAE, RMSE, $R^2$, Adjusted $R^2$, and MAPE for regression evaluation.</summary>

- **Concise Answer:** MAE measures average absolute error (robust to outliers, directly in target units); RMSE penalises large errors quadratically (sensitive to outliers); $R^2$ measures variance explained relative to predicting the mean; Adjusted $R^2$ penalises adding useless predictors; MAPE measures percentage error (explodes when $y \approx 0$).
- **Go Deeper:** Minimising MSE/RMSE predicts the **conditional mean** $\mathbb{E}[Y \mid X]$, whereas minimising MAE predicts the **conditional median**. Note that $R^2$ can be negative on held-out test sets if the model performs worse than a constant mean baseline.
- **Likely Follow-Up:** *If your business cares equally about a \$10 error on a \$20 item and a \$10 error on a \$1,000 item, which metric fits?* MAE; if relative percentage error matters and targets are strictly positive, use MAPE or RMSLE.
- **Common Trap:** Using MAPE on datasets where true $y$ can be `0` or near-zero (e.g., daily item sales), causing division by zero.
</details>

<details>
<summary>21. [Intermediate] Why does multicollinearity inflate OLS coefficient variance, and how do VIF and Ridge address it?</summary>

- **Concise Answer:** When predictors are linearly correlated, $X^T X$ becomes nearly singular, so $(X^T X)^{-1}$ blows up—tiny noise in $y$ causes wild opposing swings in correlated coefficients ($\text{Var}(\hat{\beta}_j) \propto \text{VIF}_j = \frac{1}{1 - R_j^2}$). Ridge adds $\alpha I$ to $X^T X$, bounding eigenvalues away from zero and slashing variance at the cost of small bias.
- **Go Deeper:** A Variance Inflation Factor ($\text{VIF} > 5$ or $10$) flags severe collinearity. Importantly, multicollinearity hurts **coefficient interpretability** (wrong signs, huge standard errors), even if out-of-sample *predictions* remain decent as long as the correlation structure holds at test time.
- **Likely Follow-Up:** *What if you need interpretable coefficients rather than just predictions?* Drop or combine redundant features (domain grouping, PCA) before fitting OLS, rather than relying on Ridge alone.
- **Common Trap:** Thinking multicollinearity violates OLS linearity assumptions or biases OLS estimates—OLS remains unbiased (BLUE), just with huge variance.
</details>

<details>
<summary>22. [Intermediate] When should you use Huber Loss or Quantile Regression instead of squared error?</summary>

- **Concise Answer:** Use Huber Loss when heavy-tailed outliers corrupt MSE/RMSE—it behaves quadratically for small residuals ($|r| \le \delta$) and linearly for large residuals ($|r| > \delta$), combining smooth gradients with outlier robustness. Use Quantile Regression (pinball loss) when you need prediction intervals (e.g., 10th and 90th percentiles) or asymmetric under-/over-prediction costs.
- **Go Deeper:** In `SGDRegressor(loss="huber")` or `HuberRegressor`, `epsilon` ($\delta$) controls the transition point. In `GradientBoostingRegressor(loss="quantile", alpha=0.9)` or LightGBM `objective="quantile"`, the pinball loss $\max(\tau(y-\hat{y}), (\tau-1)(y-\hat{y}))$ directly estimates conditional quantiles without assuming Gaussian homoscedastic errors.
- **Likely Follow-Up:** *Why not just use MAE (`absolute_error`) instead of Huber?* MAE has a discontinuous derivative at $0$ (constant gradient $\pm 1$ even near the optimum), slowing convergence without careful step-size decay.
- **Common Trap:** Fitting two independent quantile models ($\tau=0.1, \tau=0.9$) and forgetting that quantile crossing ($\hat{q}_{0.1} > \hat{q}_{0.9}$) can occur on sparse regions without sorting/postprocessing.
</details>

<details>
<summary>23. [Intermediate] How does Support Vector Regression (SVR) work, and what do `epsilon`, `C`, and `gamma` control?</summary>

- **Concise Answer:** SVR fits a flat function (in linear or kernel space) that ignores errors smaller than an `epsilon`-insensitive tube ($|y_i - \hat{y}_i| \le \epsilon$). `C` penalises points outside the tube, and `gamma` (for RBF kernel) controls how locally each support vector influences the curve.
- **Go Deeper:** Only points on or outside the $\epsilon$-tube become support vectors with non-zero dual weights, giving SVR sparse memory in terms of training samples. However, training scales roughly $O(N^2)$ to $O(N^3)$, making kernel `SVR` impractical beyond $N \approx 20{,}000\text{–}50{,}000$ rows (use `LinearSVR` or GBDTs above that).
- **Likely Follow-Up:** *What happens if you set `epsilon=0` in SVR?* Every training point becomes a potential support vector (no sparse tube), increasing variance and compute.
- **Common Trap:** Running RBF `SVR` without `StandardScaler`—unscaled features make default `gamma="scale"` brittle.
</details>

<details>
<summary>24. [Advanced] How do Gradient Boosted Trees for regression work, and how do `squared_error`, `absolute_error`, and `quantile` losses differ in leaf-value updates?</summary>

- **Concise Answer:** GBDT builds an additive ensemble $F_m(x) = F_{m-1}(x) + \eta \, h_m(x)$ where each tree $h_m$ fits the negative gradient (pseudo-residuals) of the loss function. For `squared_error`, leaf values equal the mean residual in each leaf; for `absolute_error`, leaf values equal the median residual; for `quantile`, leaf values equal the $\tau$-quantile of residuals.
- **Go Deeper:** In XGBoost/LightGBM, second-order Newton updates use both gradient $g_i$ and Hessian $h_i$: optimal leaf weight is $w_j^* = -\frac{\sum_{i \in j} g_i}{\sum_{i \in j} h_i + \lambda}$. Because `absolute_error` has Hessian $0$ everywhere except $0$, implementations either use constant Hessian $1$ or Huber approximation.
- **Likely Follow-Up:** *Why does lowering `learning_rate` ($\eta$) while increasing `n_estimators` usually improve generalisation?* Smaller shrinkage steps prevent any single tree from overfitting noisy residuals, acting like regularised stagewise descent.
- **Common Trap:** Tuning `n_estimators` to 5,000 without `early_stopping_rounds` on a validation set, causing severe overfitting on regression noise.
</details>

<details>
<summary>25. [Advanced] Why do tree-based regressors fail to extrapolate outside the training target range, and how do you fix it?</summary>

- **Concise Answer:** Decision trees partition feature space into axis-aligned boxes and output a constant (weighted leaf average) per region. Any test point outside the training feature bounds falls into an edge leaf and receives a flat clamped prediction—never extrapolating a trend.
- **Go Deeper:** This breaks time-series forecasting with upward trends (e.g., growing revenue) or physical systems outside historical bounds. Fixes include: (1) detrending / differencing the target first, (2) using a linear/Ridge baseline for the trend and boosting the residuals (hybrid linear + GBDT), or (3) using LightGBM's `linear_tree=True` (piecewise linear leaves).
- **Likely Follow-Up:** *Give a concrete symptom of this failure in production.* Predictions hit a hard ceiling at last year's maximum sales even though traffic grew 30% this quarter.
- **Common Trap:** Assuming XGBoost can extrapolate a linear trend just because it achieved $R^2 = 0.99$ on random-split historical data.
</details>

---

### Topic 4: Classification

> Related module: [`05-classification-models/`](../05-classification-models/README.md)

<details>
<summary>26. [Basic] Explain Logistic Regression's log-odds interpretation and why Binary Cross-Entropy (Log-Loss) is used instead of MSE.</summary>

- **Concise Answer:** Logistic Regression models the log-odds $\ln\frac{p}{1-p} = w^T x + b$ and maps it through the sigmoid $\sigma(z) = \frac{1}{1+e^{-z}}$. Binary Cross-Entropy ($-[y\ln p + (1-y)\ln(1-p)]$) is used because it is strictly convex in $(w, b)$ (guaranteeing a unique global minimum) and penalises confident wrong predictions logarithmically without vanishing gradients.
- **Go Deeper:** Using MSE with a sigmoid creates a non-convex loss surface with flat plateaus where $\sigma'(z) = \sigma(z)(1-\sigma(z)) \to 0$ stalls gradient descent. A unit increase in feature $x_j$ multiplies the odds $\frac{p}{1-p}$ by $e^{w_j}$.
- **Likely Follow-Up:** *Does Logistic Regression require feature scaling?* Unregularised MLE is scale-invariant in theory, but scikit-learn applies L2 regularisation by default (`penalty="l2", C=1.0`), so scaling is required for fair regularisation and fast `lbfgs` convergence.
- **Common Trap:** Interpreting $w_j$ as a direct change in probability $\Delta p$ rather than a change in log-odds.
</details>

<details>
<summary>27. [Basic] How does k-NN classify points, and what are its main bottlenecks in high dimensions and production?</summary>

- **Concise Answer:** k-NN is a lazy non-parametric learner that stores training data and predicts the majority class (or inverse-distance-weighted vote) among the $k$ closest points. It suffers from the Curse of Dimensionality (distances concentrate and lose contrast as $D$ grows) and $O(N \cdot D)$ inference latency without approximate nearest-neighbour indexes.
- **Go Deeper:** Small $k$ (e.g., $k=1$) gives jagged high-variance boundaries; large $k$ smooths boundaries (higher bias) and can be overwhelmed by the majority class in imbalanced data. `weights="distance"` mitigates majority-class dominance near boundaries.
- **Likely Follow-Up:** *How do you speed up k-NN inference at scale?* Use KD-Trees / Ball Trees (effective for $D \lesssim 20$) or approximate nearest neighbours (HNSW / FAISS) for high-dimensional embeddings.
- **Common Trap:** Forgetting `StandardScaler`—a feature in dollars ($0\text{–}100{,}000$) completely erases a feature in years ($0\text{–}10$).
</details>

<details>
<summary>28. [Basic] Why is Naive Bayes called "naive", and when do Gaussian, Multinomial, and Bernoulli variants apply?</summary>

- **Concise Answer:** It assumes all features are conditionally independent given the class label: $P(x_1, \dots, x_D \mid y) = \prod_{j=1}^D P(x_j \mid y)$. Use `GaussianNB` for continuous roughly normal features, `MultinomialNB` for non-negative word/event counts (TF-IDF/bag-of-words), and `BernoulliNB` for binary presence/absence indicators.
- **Go Deeper:** Despite the violated independence assumption, Naive Bayes often achieves strong classification accuracy because the decision boundary only depends on the *argmax* class, not calibrated probabilities. Laplace/Lidstone smoothing (`alpha=1.0`) prevents zero probabilities when an unseen word appears in test data.
- **Likely Follow-Up:** *Are Naive Bayes probabilities well-calibrated?* Typically no—correlated features get double-counted, pushing predicted probabilities toward extreme $0$ or $1$ values.
- **Common Trap:** Passing negative standardised values into `MultinomialNB` (raises `ValueError`).
</details>

<details>
<summary>29. [Intermediate] Explain SVM's maximum-margin objective, `C` vs. `gamma` in RBF kernels, and how SVMs produce probabilities.</summary>

- **Concise Answer:** SVM finds the hyperplane that maximises the geometric margin $\frac{2}{\|w\|}$ between classes using hinge loss $\max(0, 1 - y_i(w^Tx_i + b))$. `C` trades margin width for fewer violations; `gamma` controls RBF kernel width $K(x, x') = \exp(-\gamma \|x - x'\|^2)$ (high `gamma` = tight local islands, high variance). SVMs output signed distances, not probabilities—scikit-learn adds `probability=True` via 5-fold Platt scaling (logistic regression on margins).
- **Go Deeper:** Because only points on or inside the margin (support vectors) have non-zero dual multipliers $\alpha_i$, SVMs are memory-efficient in sparse-support regimes, but kernel SVM training scales $O(N^2\text{–}O(N^3))$. `probability=True` multiplies training time by 5x due to internal CV.
- **Likely Follow-Up:** *When do you use `LinearSVC` vs. `SVC(kernel="rbf")`?* Use `LinearSVC` (or `SGDClassifier`) when $D$ is very large (text/sparse) or $N > 50{,}000$; use RBF `SVC` on small-to-medium ($N < 20{,}000$) dense non-linear datasets.
- **Common Trap:** Calling `decision_function` values probabilities, or forgetting that `SVC(probability=True)` can slightly disagree with `SVC.predict()` because Platt scaling uses internal CV.
</details>

<details>
<summary>30. [Intermediate] Compare Gini Impurity vs. Entropy in Decision Trees, and pre-pruning vs. cost-complexity pruning (`ccp_alpha`).</summary>

- **Concise Answer:** Gini ($1 - \sum p_k^2$) and Entropy ($-\sum p_k \log_2 p_k$) both measure node impurity and usually yield nearly identical trees, with Gini slightly faster (no logarithm). Pre-pruning (`max_depth`, `min_samples_leaf`) stops growth early (fast, but risks horizon effect); cost-complexity pruning (`ccp_alpha`) grows a full tree and prunes weak subtrees bottom-up.
- **Go Deeper:** The "horizon effect" occurs when a weak first split unlocks a strong second split (e.g., XOR)—pre-pruning might stop before discovering it, whereas `ccp_alpha` evaluates the full subtree's gain per leaf added: $R_\alpha(T) = R(T) + \alpha |T|$.
- **Likely Follow-Up:** *Which hyperparameter is most effective for preventing overfitting in a single Decision Tree?* `min_samples_leaf` and `max_depth` (or tuning `ccp_alpha` via CV).
- **Common Trap:** Leaving `max_depth=None, min_samples_leaf=1` on noisy tabular data—the tree memorises every point ($100\%$ train accuracy, poor test accuracy).
</details>

<details>
<summary>31. [Intermediate] How do Random Forest and Extra-Trees reduce variance, and what is Out-of-Bag (OOB) error?</summary>

- **Concise Answer:** Random Forest combines bootstrap sampling (bagging) with random feature subsampling (`max_features="sqrt"`) at each split to decorrelate deep trees before averaging. Extra-Trees (`ExtraTreesClassifier`) goes further by picking split thresholds *randomly* instead of searching for the optimal cut, trading slightly higher bias for lower variance and faster training.
- **Go Deeper:** Each bootstrap sample draws $N$ rows with replacement, leaving $\approx 36.8\%$ ($e^{-1}$) of rows "Out-of-Bag" for that tree. `oob_score=True` evaluates each row using only the trees that did not train on it, giving a free validation estimate without a separate split.
- **Likely Follow-Up:** *Can Random Forest overfit as you increase `n_estimators`?* Increasing `n_estimators` averages more decorrelated trees and does *not* overfit (variance plateaus), though each individual tree can still overfit if `max_depth`/`min_samples_leaf` are unregularised.
- **Common Trap:** Using `oob_score=True` on grouped or time-series data—bootstrap sampling violates group/temporal independence just like random K-Fold.
</details>

<details>
<summary>32. [Intermediate] Compare GBDT, XGBoost, LightGBM, and CatBoost on tree growth, categoricals, and speed.</summary>

- **Concise Answer:** Classic `GradientBoostingClassifier` uses exact greedy splits (slow on large $N$). XGBoost uses histogram binning (`tree_method="hist"`), second-order Hessians, and L1/L2 leaf regularisation (level-wise by default). LightGBM uses leaf-wise (`max_depth=-1`, `num_leaves`) growth + GOSS/EFB for top speed on large tables. CatBoost uses symmetric (oblivious) trees and ordered target statistics for native categoricals.
- **Go Deeper:** Leaf-wise growth (LightGBM) splits whichever leaf yields the largest loss reduction, converging faster than level-wise growth—but overfits small datasets unless `num_leaves` and `min_child_samples` are constrained. CatBoost's ordered boosting prevents prediction shift on target-encoded categoricals (note: CatBoost 1.2.10 is unverified in our local scratch env, unlike XGBoost 3.4.1 and LightGBM 4.7.0).
- **Likely Follow-Up:** *When does LightGBM overfit faster than XGBoost?* On small datasets ($N < 5{,}000$) when `num_leaves=31` is left unconstrained with `max_depth=-1`.
- **Common Trap:** Leaving `num_leaves` at default while setting `max_depth=4` in LightGBM—you must set `num_leaves <= 2^max_depth` (and usually smaller, e.g., $15\text{–}31$) to regularise properly.
</details>

<details>
<summary>33. [Advanced] Compare class imbalance strategies: `class_weight="balanced"`, threshold tuning, focal loss, and SMOTE.</summary>

- **Concise Answer:** `class_weight="balanced"` (or `scale_pos_weight` in XGBoost) upweights minority-class loss gradients; threshold tuning adjusts the decision cutoff on predicted probabilities without altering training; focal loss downweights easy majority examples; SMOTE synthesises interpolated minority samples inside training folds.
- **Go Deeper:** Both `class_weight="balanced"` and SMOTE distort the learned prior $P(Y=1)$, **breaking probability calibration** (predicted probabilities are inflated upward). If calibrated probabilities are required, train unweighted (or recalibrate post-hoc with Platt/Isotonic) and tune the decision threshold using cost/F-score on validation folds. SMOTE also fails in high dimensions ($D > 50$) where linear interpolation lands off-manifold.
- **Likely Follow-Up:** *What happens if you apply SMOTE before `cross_val_score`?* Synthetic minority points generated from validation neighbours leak into training folds, artificially inflating CV PR-AUC.
- **Common Trap:** Reflexively reaching for SMOTE on 10:1 imbalanced tabular data when simple threshold tuning + LightGBM `scale_pos_weight` works better and preserves real data geometry.
</details>

<details>
<summary>34. [Advanced] Compare One-vs-Rest (OvR), One-vs-One (OvO), and Softmax (Multinomial Cross-Entropy) for $K$-class classification.</summary>

- **Concise Answer:** OvR trains $K$ binary classifiers (class $k$ vs. all others); OvO trains $\binom{K}{2}$ pairwise classifiers (used by `SVC` because $O(N^2)$ scales better on smaller subsets); Softmax trains a single joint model optimising $K$-class cross-entropy so probabilities sum to $1$.
- **Go Deeper:** OvR can suffer from severe class imbalance in each binary sub-problem when $K$ is large, and its raw scores are not jointly calibrated without normalisation. Softmax directly couples all $K$ logits via $\frac{e^{z_k}}{\sum_j e^{z_j}}$, yielding calibrated joint probabilities.
- **Likely Follow-Up:** *Why does `SVC` default to OvO while `LogisticRegression` defaults to Softmax (`multinomial`)?* `SVC` scales super-linearly with $N$, so $\binom{K}{2}$ smaller pairwise problems train faster than $K$ full-$N$ problems when $K$ is moderate.
- **Common Trap:** Using OvR for a 100-class problem with `SVC` without checking compute, or comparing raw OvR decision values across classes as if they were calibrated probabilities.
</details>

<details>
<summary>35. [Advanced] Derive the second-order Taylor objective used by XGBoost and LightGBM, and explain $\lambda$ and $\gamma$.</summary>

- **Concise Answer:** At boosting step $t$, XGBoost approximates the loss with a second-order Taylor expansion: $\tilde{\mathcal{L}}^{(t)} \approx \sum_{i=1}^n [g_i f_t(x_i) + \frac{1}{2} h_i f_t(x_i)^2] + \gamma T + \frac{1}{2}\lambda \sum_{j=1}^T w_j^2$, where $g_i = \partial_{\hat{y}} l$ and $h_i = \partial^2_{\hat{y}} l$. Minimising over leaf weight $w_j$ yields closed-form $w_j^* = -\frac{G_j}{H_j + \lambda}$ and split gain $\frac{1}{2}\left[\frac{G_L^2}{H_L+\lambda} + \frac{G_R^2}{H_R+\lambda} - \frac{(G_L+G_R)^2}{H_L+H_R+\lambda}\right] - \gamma$.
- **Go Deeper:** $\lambda$ (`reg_lambda`) shrinks leaf weights (especially in low-Hessian leaves with few samples or extreme confidence), preventing overfitting. $\gamma$ (`min_split_loss`) acts as a minimum gain threshold required to make a split, directly pruning weak branches.
- **Likely Follow-Up:** *What does `min_child_weight` mean in XGBoost?* It is the minimum sum of Hessians $H_j = \sum_{i \in j} h_i$ required in a child leaf—for log-loss, $h_i = p_i(1-p_i)$, so confident predictions ($p_i \approx 0.99$) have tiny Hessians and require *more* samples to split.
- **Common Trap:** Thinking `min_child_weight` in XGBoost is a raw row count—it is a Hessian sum (unlike `min_child_samples` in LightGBM, which is a row count).
</details>

---

### Topic 5: Clustering & Dimensionality Reduction

> Related modules: [`06-clustering-models/`](../06-clustering-models/README.md), [`07-dimensionality-reduction-models/`](../07-dimensionality-reduction-models/README.md)

<details>
<summary>36. [Basic] Explain k-Means (Lloyd's algorithm), k-Means++ initialisation, and its geometric assumptions.</summary>

- **Concise Answer:** k-Means alternates between assigning each point to its nearest centroid (Voronoi partition) and updating centroids to the cluster mean until inertia $\sum_k \sum_{x \in C_k} \|x - \mu_k\|^2$ converges. k-Means++ spreads initial centroids probabilistically proportional to squared distance $D(x)^2$, avoiding poor local minima.
- **Go Deeper:** Because it minimises squared Euclidean distance to a single mean, k-Means implicitly assumes **spherical, convex, roughly equal-variance, and similar-sized** clusters. It fails on elongated moons, concentric rings, or clusters with wildly different densities.
- **Likely Follow-Up:** *Does k-Means always converge to the global optimum?* No—Lloyd's algorithm only guarantees convergence to a local minimum, which is why `n_init="auto"` (or `10`) restarts are used.
- **Common Trap:** Running k-Means on unscaled features or one-hot encoded high-cardinality categories where Euclidean distance breaks down.
</details>

<details>
<summary>37. [Basic] Compare the Elbow Method (Inertia), Silhouette Score, and Gap Statistic for choosing $k$.</summary>

- **Concise Answer:** Inertia (within-cluster sum of squares) monotonically decreases with $k$, so you look for a subjective "elbow" bend. Silhouette Score $\frac{b - a}{\max(a, b)} \in [-1, 1]$ measures cohesion ($a$) vs. separation ($b$) and peaks at well-separated $k$. Gap Statistic compares observed log-inertia against a uniform null reference distribution.
- **Go Deeper:** Silhouette is $O(N^2)$ to compute exactly, so subsample (e.g., `sample_size=10_000`) on large datasets. Also remember that clustering is unsupervised: statistical scores must be paired with business interpretability (e.g., actionable customer segments).
- **Likely Follow-Up:** *What does a negative Silhouette Score for a point mean?* The point is closer on average to a neighbouring cluster than to its own assigned cluster—indicating misassignment or overlapping clusters.
- **Common Trap:** Picking $k$ solely by minimising inertia (which always picks $k = N$).
</details>

<details>
<summary>38. [Basic] How does PCA work (covariance eigendecomposition vs. SVD), and why is centering/scaling mandatory?</summary>

- **Concise Answer:** PCA projects centred data onto orthogonal directions (principal components) that sequentially maximise variance, equivalently computed via SVD of the centred data matrix $X = U \Sigma V^T$ where columns of $V$ are principal axes. Centering is mathematically required so the first component doesn't point toward the data mean; scaling is required so large-unit features don't dominate variance.
- **Go Deeper:** The explained variance of component $j$ is $\frac{\sigma_j^2}{N-1}$. Note that PCA is purely **unsupervised**: high-variance directions are not guaranteed to align with the supervised target $y$ (for supervised linear projection, consider LDA or PLS).
- **Likely Follow-Up:** *How do you choose `n_components` in practice?* Either set a variance threshold like `n_components=0.95` (95% cumulative variance) or inspect the scree plot / downstream CV score when PCA feeds a supervised pipeline.
- **Common Trap:** Fitting `PCA` before `train_test_split`, leaking test covariance structure into the projection.
</details>

<details>
<summary>39. [Intermediate] Compare DBSCAN and HDBSCAN: `eps`, `min_samples`, core/border/noise points, and varying-density clusters.</summary>

- **Concise Answer:** DBSCAN groups densely connected points using radius `eps` and density threshold `min_samples`, classifying points as **core** ($\ge \text{min\_samples}$ within `eps`), **border** (within `eps` of a core point), or **noise** (`-1`). HDBSCAN builds a hierarchy across all `eps` scales and extracts stable clusters, handling **varying-density** clusters without a single fragile `eps`.
- **Go Deeper:** DBSCAN requires no $k$ upfront and finds arbitrary shapes plus outliers, but fails when one cluster is tight and another is diffuse (no single `eps` fits both) and struggles in high dimensions where distances concentrate. Choose `eps` via a sorted $k$-distance plot ("knee").
- **Likely Follow-Up:** *Does DBSCAN have a `.predict(X_new)` method in scikit-learn?* No—DBSCAN is transductive; to label new points, assign them to the nearest core point within `eps` (or mark `-1` if none).
- **Common Trap:** Leaving `eps=0.5` default on unscaled features—almost all points collapse into `-1` noise or one giant cluster.
</details>

<details>
<summary>40. [Intermediate] How do Gaussian Mixture Models (GMM) work via EM, and how do AIC/BIC select the number of components?</summary>

- **Concise Answer:** GMM models data as a weighted sum of $K$ multivariate Gaussians $\sum_{k=1}^K \pi_k \mathcal{N}(x \mid \mu_k, \Sigma_k)$, fit via Expectation-Maximisation: the E-step computes soft posterior responsibilities $\gamma_{ik}$, and the M-step updates $\pi_k, \mu_k, \Sigma_k$. AIC and BIC penalise log-likelihood for parameter count to pick $K$ without overfitting.
- **Go Deeper:** Unlike k-Means, GMM supports elliptical clusters of varying sizes and orientations (`covariance_type="full"`, `"tied"`, `"diag"`, `"spherical"`) and outputs calibrated soft cluster probabilities (`predict_proba`). BIC ($-2\ln L + p \ln N$) penalises complexity harder than AIC and is usually preferred for parsimonious $K$.
- **Likely Follow-Up:** *What happens to `"full"` covariance GMM when $D$ is large and $N$ is small?* Covariance matrices ($D \times D$ per cluster) become singular or overfit; switch to `"diag"` or reduce dimension with PCA first.
- **Common Trap:** Confusing GMM's soft responsibilities with supervised class probabilities—cluster IDs are permutation-invariant latent labels.
</details>

<details>
<summary>41. [Intermediate] Compare Agglomerative Hierarchical Clustering linkage criteria: Single, Complete, Average, and Ward.</summary>

- **Concise Answer:** Agglomerative clustering starts with each point as a cluster and iteratively merges the closest pair: **Single** uses minimum pairwise distance (prone to "chaining" elongated clusters), **Complete** uses maximum pairwise distance (compact, outlier-sensitive), **Average** uses mean pairwise distance, and **Ward** merges the pair that minimises the increase in total within-cluster variance.
- **Go Deeper:** Ward linkage produces balanced, spherical clusters similar to k-Means and works only with Euclidean distance; Single/Complete/Average work with arbitrary precomputed distance matrices. Standard agglomerative clustering scales $O(N^2)$ memory and $O(N^2\text{–}N^3)$ time, making it unsuitable for $N > 20{,}000$ without connectivity constraints.
- **Likely Follow-Up:** *How do you read a dendrogram to pick $k$?* Cut horizontally across the longest vertical gap (largest merge distance jump) where no horizontal merge lines cross.
- **Common Trap:** Using Ward linkage with cosine or Manhattan distance—scikit-learn raises a `ValueError` because Ward requires Euclidean geometry.
</details>

<details>
<summary>42. [Advanced] Compare t-SNE, UMAP, and PCA: local vs. global structure, key hyperparameters, and out-of-sample projection.</summary>

- **Concise Answer:** PCA is a fast, deterministic linear projection preserving global variance. t-SNE is a non-linear stochastic embedding using Student-$t$ tails to preserve **local** neighbourhoods (`perplexity`), distorting global distances and cluster sizes. UMAP preserves local structure *and* better global topology (`n_neighbors`, `min_dist`), runs much faster, and supports `.transform(X_new)`.
- **Go Deeper:** In t-SNE (`sklearn.manifold.TSNE`), cluster sizes and inter-cluster distances on the 2D plot are largely meaningless—never interpret them quantitatively. Neither t-SNE nor UMAP should be used blindly as clustering inputs without care, because both can artificially fragment uniform noise into visual "clusters". (Note: `umap-learn 0.6.0` is unverified in our local scratch env.)
- **Likely Follow-Up:** *Why can't standard t-SNE transform unseen test points?* It optimises point coordinates directly via KL-divergence without learning a parametric mapping $f(x)$; you must re-run on combined data (transductive) or use parametric/openTSNE.
- **Common Trap:** Running t-SNE directly on 5,000 raw features—run PCA to ~50 dimensions first to denoise and speed up pairwise distance computation.
</details>

<details>
<summary>43. [Advanced] Why use `TruncatedSVD` instead of `PCA` on sparse TF-IDF or one-hot matrices?</summary>

- **Concise Answer:** `PCA` centres the data matrix ($X - \mu$) before SVD, which turns a sparse matrix (99% zeros) into a **dense** matrix and explodes memory. `TruncatedSVD` (Latent Semantic Analysis) computes SVD directly on the uncentred sparse matrix $X$, keeping memory $O(\text{nnz})$ and streaming cleanly.
- **Go Deeper:** In NLP/sparse tabular pipelines, `TruncatedSVD(n_components=100)` compresses high-dimensional TF-IDF features into dense low-rank representations suitable for linear models, k-NN, or GBDTs.
- **Likely Follow-Up:** *What is the sign-indeterminacy quirk of SVD/PCA?* Singular vectors are unique only up to a sign flip ($\pm v_k$); always fix `random_state` when using `randomized` SVD solver for reproducibility.
- **Common Trap:** Calling `StandardScaler(with_mean=True)` or `PCA()` on a `scipy.sparse.csr_matrix`—it either raises a `TypeError` or triggers an OOM crash if densified.
</details>

---

### Topic 6: Anomaly Detection

> Related module: [`08-anomaly-detection-models/`](../08-anomaly-detection-models/README.md)

<details>
<summary>44. [Basic] When should you choose unsupervised/one-class Anomaly Detection over supervised binary classification?</summary>

- **Concise Answer:** Choose unsupervised/one-class anomaly detection when labelled anomalies are absent or too rare ($< 10\text{–}50$ examples) to train a classifier, or when novel failure modes/attacks constantly evolve outside past labelled patterns. Once sufficient labelled anomalies exist and attack patterns are recurring, supervised classification (e.g., GBDT) almost always achieves higher precision.
- **Go Deeper:** In practice, mature fraud/security systems run a **hybrid**: a supervised GBDT catches known fraud patterns with high precision, while an unsupervised Isolation Forest / Autoencoder catches zero-day anomalies and feeds a human review queue.
- **Likely Follow-Up:** *What is the difference between Outlier Detection and Novelty Detection in scikit-learn?* Outlier detection (`fit_predict`) assumes training data contains contaminated anomalies; Novelty detection (`fit` on clean normal data only, then `predict` on new data) assumes a clean baseline.
- **Common Trap:** Training a one-class detector when you already have 5,000 clean fraud labels—throwing away labels discards massive discriminative signal.
</details>

<details>
<summary>45. [Basic] Explain how Isolation Forest works and why anomalies isolate near the root.</summary>

- **Concise Answer:** Isolation Forest builds an ensemble of random trees (`iTrees`) by picking a random feature and a random split value between its min and max at each node. Because anomalies are few and far from dense normal clusters, they require far fewer random splits to isolate, yielding a shorter average path length $h(x)$ from the root.
- **Go Deeper:** Path lengths are normalised by $c(n)$ (average path length of an unsuccessful BST search): $s(x, n) = 2^{-E[h(x)] / c(n)}$. Scores near $1$ indicate anomalies; scores $< 0.5$ indicate normal points. It scales linearly $O(t \cdot \psi \cdot \log \psi)$ with subsampling (`max_samples=256`), making it fast on large tabular datasets.
- **Likely Follow-Up:** *Why does Isolation Forest subsample `max_samples=256` instead of using all $N$ rows per tree?* Subsampling prevents "swamping" (normal points crowding anomalies) and "masking" (dense clusters of anomalies hiding each other) while keeping trees tiny and fast.
- **Common Trap:** Using Isolation Forest on high-dimensional sparse data ($D > 500$) without feature selection/PCA—random feature selection wastes most splits on uninformative dimensions.
</details>

<details>
<summary>46. [Intermediate] How does Local Outlier Factor (LOF) detect anomalies, and when does it beat Isolation Forest?</summary>

- **Concise Answer:** LOF compares the local reachability density of a point to the average local densities of its $k$ nearest neighbours. A point with much lower density than its neighbours has $\text{LOF} \gg 1$ and is flagged as an anomaly. It beats Isolation Forest when clusters have **vastly different densities**, where global isolation thresholds miss local outliers near a dense cluster.
- **Go Deeper:** Because LOF relies on $k$-NN distances, it requires feature scaling (`StandardScaler`/`RobustScaler`), scales $O(N^2)$ without spatial trees, and degrades in high dimensions. In scikit-learn, set `novelty=True` if you want to call `.predict(X_test)` on unseen production data after fitting on clean training data.
- **Likely Follow-Up:** *What happens if `n_neighbors` in LOF is set too small (e.g., `2`) vs. too large?* Too small makes LOF noisy to tiny micro-clusters; too large blurs local density into global density.
- **Common Trap:** Calling `LocalOutlierFactor().predict(X_test)` with default `novelty=False`, which raises `AttributeError` in scikit-learn.
</details>

<details>
<summary>47. [Intermediate] Compare One-Class SVM and Elliptic Envelope (Mahalanobis distance): assumptions and scaling.</summary>

- **Concise Answer:** Elliptic Envelope (`EllipticEnvelope`) fits a robust covariance ellipse (Minimum Covariance Determinant) and flags points with large Mahalanobis distance—assuming data is **unimodal Gaussian**. One-Class SVM (`OneClassSVM`) learns a flexible non-linear boundary (RBF kernel) enclosing normal data in feature space, handling multimodal shapes at $O(N^2\text{–}N^3)$ training cost.
- **Go Deeper:** Both require feature scaling. Elliptic Envelope breaks down on multimodal clusters (e.g., two separate normal regimes) or when $D > N$ (singular covariance). One-Class SVM's `nu` parameter upper-bounds the fraction of training outliers and lower-bounds the fraction of support vectors.
- **Likely Follow-Up:** *Which detector scales best to 1 million tabular rows?* Isolation Forest (or `SGDOneClassSVM` for linear/Nystroem approximations)—never standard RBF `OneClassSVM`.
- **Common Trap:** Running `EllipticEnvelope` on a dataset with 3 distinct normal customer segments, flagging the gap or outer segments as anomalies.
</details>

<details>
<summary>48. [Intermediate] How do you evaluate an anomaly detector when ground-truth labels are scarce or unavailable?</summary>

- **Concise Answer:** When a small labelled validation set exists (even 50–200 anomalies), evaluate **ranking quality** via PR-AUC and **Precision@K** (matching the ops team's daily review capacity $K$). Without labels, evaluate score stability across time/bootstrap folds, synthetic anomaly injection recall, and manual audit precision on top-$K$ flagged alerts.
- **Go Deeper:** Never rely on `accuracy` for anomaly detection—flagging nothing achieves 99.9% accuracy at 0.1% prevalence. Also inspect `decision_function` / `score_samples` distributions to ensure scores are well-separated rather than collapsed in a narrow band.
- **Likely Follow-Up:** *Why is Precision@K often more actionable than ROC-AUC for security/fraud ops?* An ops team can only investigate 100 alerts/day; Precision@100 directly measures how many of those 100 investigations find real incidents.
- **Common Trap:** Tuning `contamination` using unlabelled data and assuming the model's `predict()` output accuracy is validated.
</details>

<details>
<summary>49. [Advanced] How do Autoencoders detect anomalies in tabular or sequence data, and how should you set the reconstruction threshold?</summary>

- **Concise Answer:** An Autoencoder trained exclusively on normal data learns to compress inputs through a low-dimensional bottleneck and reconstruct them with low MSE/MAE. At inference, anomalous inputs violate the learned normal manifold and produce high reconstruction error $\|x - \hat{x}\|_2^2$. Set the threshold using a validation quantile (e.g., 99th percentile of clean validation errors) or Extreme Value Theory (POT/GPD), never on training errors.
- **Go Deeper:** Autoencoders capture complex non-linear feature correlations (e.g., valid sensor combinations) that univariate rules miss. However, an overly wide bottleneck or under-regularised network can learn the identity function and reconstruct anomalies too!
- **Likely Follow-Up:** *How do you handle mixed numeric + categorical features in a tabular Autoencoder?* Use embeddings or one-hot encoding with combined MSE (numeric) + Cross-Entropy (categorical) reconstruction losses.
- **Common Trap:** Training an Autoencoder on heavily contaminated data without filtering—it memorises the anomalies and fails to flag them.
</details>

<details>
<summary>50. [Advanced] Why is hardcoding `contamination` during training a production pitfall, and how do you decouple scoring from thresholding?</summary>

- **Concise Answer:** `contamination` only shifts the internal offset threshold used by `.predict()` (`-1` vs `1`)—it does not change the underlying anomaly ranking scores (`score_samples` / `decision_function`). Hardcoding `contamination=0.05` forces 5% alerts even if real anomaly prevalence drops to 0.1% or spikes to 10%.
- **Go Deeper:** Best practice is to persist raw continuous anomaly scores (`decision_function`) and apply a separate, configurable **alert-budget threshold** (e.g., top $K$ alerts/day or calibrated percentile on a clean baseline window) in postprocessing.
- **Likely Follow-Up:** *What happens if you monitor alert volume instead of score distribution?* A fixed top-$K$ rule masks sudden spikes in real attacks; pair top-$K$ capacity limits with an absolute score ceiling alert.
- **Common Trap:** Retraining an entire Isolation Forest just to change the alert rate from 2% to 1%.
</details>

---

### Topic 7: Time Series & Recommenders

> Related modules: [`09-recommenders-and-association/`](../09-recommenders-and-association/README.md), [`10-time-series-models/`](../10-time-series-models/README.md)

<details>
<summary>51. [Basic] What is Stationarity, how do ADF and KPSS tests differ, and how do ACF/PACF guide ARIMA($p, d, q$)?</summary>

- **Concise Answer:** A stationary series has constant mean, variance, and autocovariance over time. **ADF** tests the null hypothesis that a unit root exists (non-stationary; $p < 0.05$ rejects non-stationarity), while **KPSS** tests the null that the series *is* stationary ($p < 0.05$ rejects stationarity). Differencing order $d$ removes trend; **PACF** cutoff suggests AR order $p$, and **ACF** cutoff suggests MA order $q$.
- **Go Deeper:** Running both ADF and KPSS avoids false confidence: if ADF says non-stationary and KPSS says non-stationary, difference ($d=1$); if one says trend-stationary, detrending may beat differencing. Seasonal series add $(P, D, Q)_m$ (e.g., $m=7$ for daily data with weekly seasonality). (Note: `statsmodels 0.16.0` is unverified locally.)
- **Likely Follow-Up:** *What if variance grows over time (heteroscedasticity)?* Apply `np.log1p` or Box-Cox stabilisation *before* differencing.
- **Common Trap:** Over-differencing ($d=2$ or $3$), which injects artificial negative autocorrelation and inflates forecast variance.
</details>

<details>
<summary>52. [Basic] Compare Collaborative Filtering, Content-Based Filtering, and Hybrid Recommenders.</summary>

- **Concise Answer:** Collaborative Filtering (CF) recommends items based on user-item interaction patterns ("users like you liked X") without needing item metadata. Content-Based Filtering matches item attributes to a user's historical profile. Hybrid systems combine both (e.g., CF embeddings + item/user features in a GBDT/two-tower ranker) to get CF accuracy while solving cold-start.
- **Go Deeper:** Pure CF excels at serendipitous discovery across domains (movies, music) but suffers on brand-new users or items with zero interactions. Content-Based handles new items immediately via metadata/text embeddings, but risks filter bubbles.
- **Likely Follow-Up:** *How do you handle popularity bias in Collaborative Filtering?* Downweight popular items (inverse propensity / BM25-style weighting) or add diversity re-ranking (MMR) at the postprocessing stage.
- **Common Trap:** Evaluating a recommender with random K-Fold over interactions instead of temporal holdout (leaving future interactions out)—random split leaks future user preferences.
</details>

<details>
<summary>53. [Intermediate] How do you engineer lag, rolling, and calendar features for tabular time-series forecasting without lookahead leakage?</summary>

- **Concise Answer:** Shift targets strictly backward (`y.shift(1)` or `y.shift(horizon)`) before computing lags or rolling windows (`rolling(7).mean()`), and ensure only features known *at forecast issue time* $t$ are used to predict $t + h$. Calendar features (day-of-week, holidays, cyclical `sin`/`cos` encodings) are known ahead of time and safe.
- **Go Deeper:** A classic subtle bug is computing `df["rolling_7d"] = df["sales"].rolling(7).mean()` *without* `.shift(1)`—that includes today's target `y[t]` in `X[t]`, causing massive leakage. For multi-series panels (store $\times$ SKU), always `.groupby(["store", "sku"])` before `.shift()` and `.rolling()` so series don't bleed into adjacent SKUs.
- **Likely Follow-Up:** *What happens if you use a global `StandardScaler` on the full time series before `TimeSeriesSplit`?* Future scale/mean leaks into early folds, and trends break static scaling.
- **Common Trap:** Forgetting that if you forecast 7 days ahead (`h=7`) in one shot (direct strategy), `lag_1` is unavailable at inference time—your minimum safe lag is `lag_7`.
</details>

<details>
<summary>54. [Intermediate] Compare ETS / Holt-Winters, SARIMA, Prophet, and Global GBDT models for multi-series forecasting.</summary>

- **Concise Answer:** ETS and SARIMA fit one univariate model per series—strong on single clean series with clear seasonality, but don't share patterns across 10,000 SKUs and struggle with exogenous promos. Prophet decomposes trend + piecewise changepoints + Fourier seasonality + holidays cleanly. Global GBDTs (LightGBM across all series) share cross-series patterns, handle arbitrary exogenous features, and scale to millions of rows.
- **Go Deeper:** Global GBDTs require lag/rolling/calendar feature engineering and careful trend handling (e.g., predicting differences or detrended targets because trees cannot extrapolate upward trends). Hierarchical reconciliation (MinT / bottom-up) ensures SKU forecasts sum coherently to store/region totals.
- **Likely Follow-Up:** *When does a simple Seasonal Naive baseline beat LightGBM?* On very short, noisy, or intermittent-demand series ($< 2$ seasonal cycles) where GBDTs overfit.
- **Common Trap:** Deploying 50,000 separate SARIMA models in production without considering retraining latency vs. a single global LightGBM model.
</details>

<details>
<summary>55. [Intermediate] Explain Matrix Factorization (SVD / ALS) for implicit vs. explicit feedback and the Cold-Start problem.</summary>

- **Concise Answer:** Matrix Factorization approximates the sparse user-item matrix $R \approx U V^T$ with low-rank latent factors ($k \ll \min(M, N)$). Explicit feedback (1–5 star ratings) optimises observed MSE with L2 regularisation; implicit feedback (clicks, views—where missing $\ne$ dislike, just unobserved or negative preference) uses weighted confidence ALS (Hu–Koren–Volinsky) or BPR pairwise ranking loss.
- **Go Deeper:** Alternating Least Squares (ALS) alternates fixing $U$ and solving closed-form Ridge for $V$ (and vice versa), parallelising cleanly across millions of users. Cold-start (new users/items with 0 interactions) cannot be solved by pure $U V^T$—you mitigate it with popularity/contextual bandits, onboarding quizzes, or two-tower neural/GBDT models using side features.
- **Likely Follow-Up:** *Why shouldn't you impute missing entries in an explicit rating matrix with `0` before SVD?* `0` treats unrated items as strongly disliked, biasing recommendations toward popular items rather than high-affinity items.
- **Common Trap:** Treating implicit clicks with standard MSE where unclicked items are treated as hard `0` labels with equal confidence to clicks.
</details>

<details>
<summary>56. [Advanced] Compare Direct, Recursive, and Multi-Output strategies for multi-horizon ($h = 1 \dots H$) forecasting.</summary>

- **Concise Answer:** **Recursive** trains one 1-step model and feeds predictions back as lags for $h=2 \dots H$ (fast to train, but errors compound exponentially). **Direct** trains $H$ separate models (one per horizon $h$, zero error accumulation, $H\times$ training cost, ignores cross-horizon correlation). **Multi-Output** trains a single model (e.g., seq2seq / multi-target tree or NN) predicting all $H$ steps jointly.
- **Go Deeper:** In practice, **Direct with horizon as a feature** (stacking rows for $h=1 \dots H$ into one global LightGBM) gives a strong middle ground: one model, no recursive error compounding, and shared cross-horizon learning.
- **Likely Follow-Up:** *Which strategy breaks fastest when a sudden promotion spike happens at $h=1$?* Recursive, if the model over-reacts and feeds the inflated prediction into $h=2 \dots H$.
- **Common Trap:** Evaluating a recursive forecaster by passing *actual* ground-truth `y[t-1]` during test-set $h$-step evaluation instead of its own predicted $\hat{y}[t-1]$—massively overstating accuracy.
</details>

<details>
<summary>57. [Advanced] Explain Support, Confidence, and Lift in Association Rules (Apriori / FP-Growth), and why Confidence alone misleads.</summary>

- **Concise Answer:** For rule $A \to B$: **Support** is $P(A \cap B)$ (how frequent the basket is), **Confidence** is $P(B \mid A) = \frac{P(A \cap B)}{P(A)}$, and **Lift** is $\frac{P(B \mid A)}{P(B)} = \frac{P(A \cap B)}{P(A)P(B)}$. Confidence alone misleads whenever $B$ is universally popular (e.g., bananas/milk): $P(\text{milk} \mid \text{diapers}) = 0.85$ looks high even if $P(\text{milk}) = 0.90$ ($\text{Lift} < 1$, negative association!).
- **Go Deeper:** FP-Growth builds a compressed prefix tree (FP-tree) and mines frequent itemsets in 2 passes without Apriori's expensive candidate generation and repeated database scans. Filter rules by `Lift > 1.2` and minimum `Support` so rare 2-basket coincidences don't dominate.
- **Likely Follow-Up:** *Is Lift symmetric between $A \to B$ and $B \to A$?* Yes ($\frac{P(A \cap B)}{P(A)P(B)}$), whereas Confidence is asymmetric.
- **Common Trap:** Recommending top-Confidence rules in e-commerce without checking Lift, resulting in recommending the store's #1 bestseller on every product page.
</details>

<details>
<summary>58. [Advanced] Compare Precision@K, Recall@K, MAP@K, and NDCG@K for ranking, and explain position bias.</summary>

- **Concise Answer:** **Precision@K** measures the fraction of top-$K$ items that are relevant; **Recall@K** measures the fraction of all relevant items captured in top-$K$; **MAP@K** averages precision at each relevant hit (order-aware, binary relevance); **NDCG@K** (Normalised Discounted Cumulative Gain) supports graded relevance ($0, 1, 2, 3$) and discounts lower ranks by $\frac{1}{\log_2(i+1)}$.
- **Go Deeper:** Position bias occurs because users click rank 1 far more often than rank 5 regardless of true relevance. Training/evaluating on raw click logs without inverse propensity scoring (IPS) or randomised exploration buckets reinforces historical ranking order.
- **Likely Follow-Up:** *Why prefer NDCG@K over Precision@K in search/e-commerce?* Precision@K treats a hit at rank 1 and rank 10 identically, whereas users rarely scroll past rank 3; NDCG@K rewards putting the best items at the very top.
- **Common Trap:** Reporting NDCG@10 on a binary dataset without noting that `IDCG` normalises against the ideal ordering—if a user has 0 relevant items in the test window, handle `0/0` cleanly by excluding or defining convention consistently.
</details>

---

### Topic 8: Neural Networks & Reinforcement Learning

> Related modules: [`11-neural-network-models/`](../11-neural-network-models/README.md), [`12-reinforcement-learning-models/`](../12-reinforcement-learning-models/README.md)

<details>
<summary>59. [Basic] Explain Backpropagation, vanishing/exploding gradients, and why ReLU/GELU replaced Sigmoid/Tanh in hidden layers.</summary>

- **Concise Answer:** Backpropagation applies the chain rule layer-by-layer from loss to weights. Sigmoid ($\max \sigma' = 0.25$) and Tanh saturate at extreme inputs, causing gradients multiplied across $L$ layers to decay exponentially (**vanishing gradients**). ReLU ($\max(0, x)$) has derivative $1$ for $x > 0$, preserving gradient flow, while GELU smooths the threshold around $0$ for better optimisation in deep architectures.
- **Go Deeper:** Exploding gradients occur when layer Jacobians have singular values $> 1$ (common in RNNs or unnormalised deep MLPs), mitigated by **gradient clipping** (`torch.nn.utils.clip_grad_norm_`), proper initialisation, and residual connections. Dead ReLUs (neurons stuck at $x \le 0$ receiving $0$ gradient) are mitigated by LeakyReLU, SiLU, or GELU.
- **Likely Follow-Up:** *Should you put ReLU on the final output layer for binary classification or regression?* No—use raw logits with `BCEWithLogitsLoss` for binary classification (numerically stable) and a linear output for unbounded regression.
- **Common Trap:** Confusing vanishing gradients with exploding gradients—gradient clipping fixes exploding gradients, not vanishing gradients.
</details>

<details>
<summary>60. [Basic] Compare SGD + Momentum, RMSprop, Adam, and AdamW (decoupled weight decay).</summary>

- **Concise Answer:** **SGD + Momentum** accumulates an exponential moving average of gradients to damp oscillations; **RMSprop** scales steps by inverse root-mean-square of past gradients; **Adam** combines Momentum (first moment $m_t$) and RMSprop (second moment $v_t$) with bias correction; **AdamW** decouples L2 weight decay from the adaptive gradient division, improving generalisation.
- **Go Deeper:** In standard Adam with L2 penalty $\lambda w$, the penalty gets divided by $\sqrt{v_t}$, so weights with large historical gradients receive *less* regularisation. AdamW applies $w_{t+1} = w_t - \eta(\frac{\hat{m}_t}{\sqrt{\hat{v}_t}+\epsilon} + \lambda w_t)$ directly. Meanwhile, well-tuned SGD + Momentum + Cosine Annealing often generalises slightly better on CNNs, while AdamW dominates Transformers and tabular MLPs.
- **Likely Follow-Up:** *Why do Transformers need learning-rate warmup with AdamW?* Early in training, $v_t$ estimates are noisy on tiny initial gradients, so warmup prevents large unstable adaptive jumps before moments stabilise.
- **Common Trap:** Using `weight_decay` in `torch.optim.Adam` expecting true L2 regularisation behaviour—always use `AdamW`.
</details>

<details>
<summary>61. [Basic] Define a Markov Decision Process (MDP): State, Action, Reward, Transition, Discount factor $\gamma$, and the Markov Property.</summary>

- **Concise Answer:** An MDP is a tuple $(S, A, P, R, \gamma)$ where an agent observes state $s_t$, takes action $a_t$, receives reward $r_t$, and transitions to $s_{t+1} \sim P(\cdot \mid s_t, a_t)$ to maximise expected discounted return $\mathbb{E}[\sum_{k=0}^\infty \gamma^k r_{t+k}]$. The **Markov Property** states that the future depends only on $(s_t, a_t)$, not prior history.
- **Go Deeper:** $\gamma \in [0, 1)$ ensures infinite-horizon returns stay finite and trades off immediate vs. long-term rewards ($\gamma \to 0$ is myopic; $\gamma \to 1$ is far-sighted). If observations are partial (e.g., single video frame without velocity), the problem is a POMDP—fixed by stacking frames or adding recurrent state.
- **Likely Follow-Up:** *What happens if $\gamma = 1$ in a continuing (non-episodic) task?* The sum of rewards can diverge to $\infty$, breaking Bellman contraction guarantees.
- **Common Trap:** Designing sparse rewards without shaping or intermediate milestones and wondering why random exploration never finds the goal.
</details>

<details>
<summary>62. [Intermediate] Compare BatchNorm, LayerNorm, and Dropout, including `model.train()` vs. `model.eval()` behaviour.</summary>

- **Concise Answer:** **BatchNorm** normalises each feature across the mini-batch (using running mean/var at `eval()`), **LayerNorm** normalises across features *per sample* (identical in train and eval, independent of batch size), and **Dropout** randomly zeros activations with probability $p$ during `train()` (scaling by $\frac{1}{1-p}$) and acts as identity during `eval()`.
- **Go Deeper:** BatchNorm breaks when batch size is very small ($B \le 4$) because batch statistics become noisy, and fails on variable-length sequences. LayerNorm (and RMSNorm) avoids cross-batch dependencies entirely, making it standard in Transformers and RL.
- **Likely Follow-Up:** *What bug occurs if you forget `model.eval()` before PyTorch inference?* Dropout stays active (stochastic predictions!) and BatchNorm uses tiny test-batch stats (or crashes on batch size `1`).
- **Common Trap:** Applying `Dropout` *before* `BatchNorm`—variance shift between train and eval degrades accuracy; if combining both, place `Dropout` *after* activation/norm.
</details>

<details>
<summary>63. [Intermediate] Explain Xavier/Glorot vs. Kaiming/He initialisation and why Residual (Skip) Connections unlock deep networks.</summary>

- **Concise Answer:** **Xavier/Glorot** scales initial weights by $\text{Var}(W) = \frac{2}{n_{\text{in}} + n_{\text{out}}}$ to keep activation/gradient variance constant across linear/Tanh layers; **Kaiming/He** uses $\frac{2}{n_{\text{in}}}$ to account for ReLU zeroing half the activations. **Residual connections** ($y = F(x) + x$) give gradients an unimpeded identity highway ($\frac{\partial y}{\partial x} = 1 + \frac{\partial F}{\partial x}$), solving both vanishing gradients and deep degradation.
- **Go Deeper:** Without skip connections, a 50-layer network often has *higher* training error than a 20-layer network—not from overfitting, but because optimising identity mappings through 50 non-linear layers is hard. Residual blocks make learning $F(x) \approx 0$ (identity) trivial.
- **Likely Follow-Up:** *What happens if you initialise all weights to zero?* Every neuron in a layer computes identical outputs and receives identical gradients—complete symmetry failure (never breaks symmetry).
- **Common Trap:** Using Xavier initialisation with deep ReLU networks, causing activation variance to halve at every layer until signals vanish.
</details>

<details>
<summary>64. [Intermediate] Compare Q-Learning, SARSA, and Deep Q-Networks (DQN: Experience Replay + Target Network).</summary>

- **Concise Answer:** **SARSA** is on-policy ($Q(s,a) \leftarrow Q(s,a) + \alpha[r + \gamma Q(s',a') - Q(s,a)]$) using the actual next action $a'$ taken; **Q-Learning** is off-policy, updating toward $\max_{a'} Q(s', a')$. **DQN** approximates $Q(s,a;\theta)$ with a neural network and stabilises training using **Experience Replay** (breaking temporal correlation) and a frozen **Target Network** $\theta^-$ (preventing moving-target divergence).
- **Go Deeper:** Standard DQN overestimates Q-values because $\max_{a'} Q(s', a')$ picks noisy positive errors; **Double DQN** decouples action selection (online network $\theta$) from value evaluation (target network $\theta^-$). (Note: `gymnasium 1.4.0` and `stable-baselines3 2.10.0` are unverified locally.)
- **Likely Follow-Up:** *In a cliff-walking gridworld with $\epsilon$-greedy exploration, which learns the safer path: SARSA or Q-Learning?* SARSA learns the safer detour away from the cliff because it accounts for its own $\epsilon$-greedy exploration risk; Q-Learning learns the optimal risky edge path.
- **Common Trap:** Removing Experience Replay in DQN—consecutive correlated transitions cause catastrophic forgetting and divergence.
</details>

<details>
<summary>65. [Advanced] Why do GBDTs still outperform Deep Learning (MLP / TabNet / FT-Transformer) on most small-to-medium tabular datasets?</summary>

- **Concise Answer:** Tabular features are heterogeneous, uninformative-heavy, and have irregular axis-aligned decision boundaries. GBDTs naturally handle mixed scales, missing values, and sharp threshold discontinuities without needing feature scaling or huge $N$, while deep networks suffer from rotational invariance inductive bias (fitting smooth functions across irrelevant features) unless $N > 100{,}000$ or multimodal inputs exist.
- **Go Deeper:** Benchmarks consistently show LightGBM/XGBoost/CatBoost beating MLPs and TabNet on $N < 50{,}000$ tabular tables in both accuracy and tuning time ($10\text{–}100\times$ faster). Deep Learning wins when tabular data is paired with **images, raw text, or audio** (end-to-end multimodal embeddings) or massive $N > 1\text{M}$ click logs.
- **Likely Follow-Up:** *If you must build a tabular neural network, what preprocessing and architecture choices narrow the gap?* Quantile/power transforms + numerical embeddings (periodic/piecewise-linear encodings), `AdamW`, residual MLP (`ResNet-like` tabular blocks) or FT-Transformer, and strong dropout/weight decay.
- **Common Trap:** Deploying an FT-Transformer on a 3,000-row credit dataset without benchmarking against a 5-second LightGBM baseline.
</details>

<details>
<summary>66. [Advanced] Compare Policy Gradient (REINFORCE) vs. Actor-Critic (A2C / PPO) and explain PPO's clipped surrogate objective.</summary>

- **Concise Answer:** **REINFORCE** estimates policy gradients via full Monte Carlo returns $G_t$, suffering from high variance. **Actor-Critic** adds a learned Value Critic $V_\phi(s)$ to compute low-variance Advantage estimates $\hat{A}_t$ (via GAE). **PPO** constrains policy updates within a trust region using a clipped surrogate ratio $r_t(\theta) = \frac{\pi_\theta(a_t|s_t)}{\pi_{\theta_{\text{old}}}(a_t|s_t)}$ clipped to $[1-\epsilon, 1+\epsilon]$, preventing destructive policy collapses.
- **Go Deeper:** Unlike TRPO (expensive second-order Fisher-vector products), PPO achieves stable monotonic-like improvement with simple first-order SGD over multiple epochs per rollout batch. Generalised Advantage Estimation (GAE($\lambda$)) smoothly trades bias vs. variance between 1-step TD and full Monte Carlo returns.
- **Likely Follow-Up:** *Why does PPO clip the probability ratio instead of just using a tiny learning rate?* Even a small parameter step can cause a huge shift in action probabilities for specific states, collapsing exploration irreversibly.
- **Common Trap:** Applying PPO with `n_epochs=20` and large `clip_range=0.5`—excessive off-policy reuse of stale rollout data destabilises the critic and policy.
</details>

<details>
<summary>67. [Advanced] Compare Exploration strategies in Bandits & RL: $\epsilon$-greedy, UCB, Thompson Sampling, and Entropy Regularisation.</summary>

- **Concise Answer:** **$\epsilon$-greedy** explores uniformly at random with probability $\epsilon$ (wasteful on clearly bad arms). **UCB** picks the arm maximising $\hat{\mu}_a + c\sqrt{\frac{\ln t}{n_a}}$ (optimism under uncertainty). **Thompson Sampling** samples from each arm's posterior reward distribution and picks the winner (Bayes-optimal, naturally adapts). **Entropy Regularisation** adds $\beta H(\pi(\cdot|s))$ to policy loss to prevent premature deterministic collapse.
- **Go Deeper:** Contextual Bandits (LinUCB, Neural/Thompson Bandits) bridge single-state bandits and full RL—widely used in recommender systems, ad bidding, and clinical trials where actions don't alter future user states significantly.
- **Likely Follow-Up:** *When does Thompson Sampling beat UCB in production?* Under **delayed feedback** (e.g., conversions arriving hours later): UCB deterministically repeats the same arm until counts update, whereas Thompson Sampling's stochastic draws naturally diversify traffic.
- **Common Trap:** Keeping $\epsilon$ fixed at `0.1` forever in production without decaying or switching to contextual uncertainty—burning 10% of traffic on suboptimal actions indefinitely.
</details>

---

### Topic 9: Evaluation & Postprocessing

> Related modules: [`13-postprocessing-toolkit/`](../13-postprocessing-toolkit/README.md), [`14-evaluation-toolkit/`](../14-evaluation-toolkit/README.md)

<details>
<summary>68. [Basic] Define Confusion Matrix, Precision, Recall, $F_1$, $F_\beta$, and Specificity, and map each to business costs.</summary>

- **Concise Answer:** From TP, FP, FN, TN: **Precision** = $\frac{\text{TP}}{\text{TP}+\text{FP}}$ (minimise false alarms, e.g., spam filter); **Recall** = $\frac{\text{TP}}{\text{TP}+\text{FN}}$ (minimise missed positives, e.g., cancer screening); **Specificity** = $\frac{\text{TN}}{\text{TN}+\text{FP}}$; **$F_\beta$** = $(1+\beta^2)\frac{P \cdot R}{\beta^2 P + R}$ weights Recall $\beta$ times as much as Precision ($F_1$ sets $\beta=1$).
- **Go Deeper:** $F_1$ is the **harmonic mean** of Precision and Recall, so it punishes extreme imbalance between them (e.g., $P=1.0, R=0.01 \implies F_1 \approx 0.02$, whereas arithmetic mean would be $0.505$).
- **Likely Follow-Up:** *Can you compare two models on $F_1$ at the default `0.5` threshold?* Only if both are calibrated and `0.5` is your actual operating cutoff—otherwise compare threshold-independent PR-AUC or $F_1$ at each model's CV-tuned optimal threshold.
- **Common Trap:** Using `accuracy` on a 99:1 imbalanced dataset where a trivial all-negative dummy classifier scores 99%.
</details>

<details>
<summary>69. [Basic] Why does ROC-AUC look misleadingly optimistic under severe class imbalance, and why is PR-AUC preferred?</summary>

- **Concise Answer:** ROC-AUC plots TPR ($\frac{\text{TP}}{P}$) against FPR ($\frac{\text{FP}}{N}$). When negatives $N$ outnumber positives $P$ by 100:1, thousands of false positives barely move FPR ($\frac{1000}{100{,}000} = 0.01$), keeping ROC-AUC $> 0.95$ even when Precision is terrible. PR-AUC plots Precision ($\frac{\text{TP}}{\text{TP}+\text{FP}}$) vs. Recall, directly exposing false-positive dilution.
- **Go Deeper:** Random-guessing baseline for ROC-AUC is always `0.50`, whereas random-guessing baseline for PR-AUC equals the positive prevalence $P/(P+N)$ (e.g., `0.01` for 1% fraud). Use `average_precision_score` in scikit-learn (`ml_toolkit/evaluate.py`).
- **Likely Follow-Up:** *When is ROC-AUC still the right metric?* When you care equally about ranking both classes (balanced classes) or need a prevalence-invariant measure of pure discrimination across populations with shifting base rates.
- **Common Trap:** Reporting `ROC-AUC = 0.98` to stakeholders on a 0.2% fraud task when Precision at 80% Recall is only 3%.
</details>

<details>
<summary>70. [Basic] What is Probability Calibration, and how do Brier Score, ECE, and Reliability Diagrams measure it?</summary>

- **Concise Answer:** A model is calibrated if among all predictions assigned probability $p$, roughly fraction $p$ are actually positive. **Brier Score** $\frac{1}{N}\sum (p_i - y_i)^2$ measures both calibration and sharpness (proper scoring rule); **ECE** (Expected Calibration Error) bins predictions and takes the weighted average of $|\text{acc}(b) - \text{conf}(b)|$; **Reliability Diagrams** plot bin accuracy vs. confidence against the $y=x$ diagonal.
- **Go Deeper:** Tree ensembles (Random Forest, boosted trees) and SVMs often push probabilities away from or toward extremes (sigmoidal or under-confident distortion), while Logistic Regression trained with log-loss is usually well-calibrated out of the box.
- **Likely Follow-Up:** *Can a model have high ROC-AUC (0.95) and terrible calibration?* Yes—multiply all probabilities by `0.1`: rank order (ROC-AUC) is 100% unchanged, while Brier Score and ECE degrade badly.
- **Common Trap:** Evaluating Brier Score alone without checking a Reliability Diagram—a constant base-rate predictor can look decent on Brier while having zero discrimination.
</details>

<details>
<summary>71. [Intermediate] Compare Platt Scaling (`method="sigmoid"`) vs. Isotonic Regression (`method="isotonic"`) in `CalibratedClassifierCV`.</summary>

- **Concise Answer:** **Platt Scaling** fits a 2-parameter logistic sigmoid $\sigma(a \cdot z + b)$ on raw scores/log-odds—low variance, works well on small calibration sets ($N < 1{,}000$), assumes sigmoidal distortion. **Isotonic Regression** fits a non-parametric monotonic step function—flexible for arbitrary distortions (e.g., Naive Bayes, Random Forest), but overfits unless calibration $N \gtrsim 1{,}000\text{–}2{,}000$.
- **Go Deeper:** Never fit calibration on the same training rows used to fit the base classifier—it will overfit and worsen calibration! Use `CalibratedClassifierCV(estimator, cv=5)` (or `cv="prefit"` on a dedicated held-out calibration split).
- **Likely Follow-Up:** *Does calibration change ROC-AUC?* Strictly monotonic calibration preserves rank order (for Platt scaling, ROC-AUC is unchanged; for Isotonic step functions, ties can slightly alter ROC-AUC).
- **Common Trap:** Fitting `IsotonicRegression` on 150 validation rows, producing a jagged staircase that fails on test data.
</details>

<details>
<summary>72. [Intermediate] How do you perform cost-sensitive threshold optimisation (`ml_toolkit/postprocess.py`)?</summary>

- **Concise Answer:** Instead of defaulting to `0.5`, sweep thresholds $\tau \in (0, 1)$ on out-of-fold validation probabilities to maximise expected business utility (or minimise total cost $C_{\text{FP}} \cdot \text{FP}(\tau) + C_{\text{FN}} \cdot \text{FN}(\tau)$). With well-calibrated probabilities, Bayes-optimal threshold is $\tau^* = \frac{C_{\text{FP}}}{C_{\text{FP}} + C_{\text{FN}}}$.
- **Go Deeper:** For example, if a missed fraud costs $C_{\text{FN}} = \$500$ and a false-alarm manual review costs $C_{\text{FP}} = \$10$, $\tau^* = \frac{10}{510} \approx 0.0196$. Sweeping $\tau$ empirically on OOF predictions handles imperfect calibration and operational constraints (e.g., max 200 reviews/day).
- **Likely Follow-Up:** *Should you tune the threshold on the Test set?* Never—tune $\tau^*$ on CV out-of-fold or validation predictions, then evaluate once on the Test set.
- **Common Trap:** Hardcoding `0.5` on an imbalanced model trained with `class_weight="balanced"`, which shifts probabilities far from `0.5` optimality.
</details>

<details>
<summary>73. [Intermediate] What is Conformal Prediction, and how does it provide distribution-free prediction intervals?</summary>

- **Concise Answer:** Conformal Prediction wraps any point predictor to output prediction sets (classification) or intervals (regression) with a finite-sample **coverage guarantee** $P(Y_{\text{test}} \in C(X_{\text{test}})) \ge 1 - \alpha$ under exchangeability, without assuming Gaussian errors. Split Conformal computes non-conformity scores $s_i = |y_i - \hat{y}_i|$ on a held-out calibration set and sets interval width to the $(1-\alpha)(1 + \frac{1}{n_{\text{cal}}})$ quantile of $s_i$.
- **Go Deeper:** Standard split conformal gives constant-width intervals; **Conformalised Quantile Regression (CQR)** wraps quantile regressors ($\hat{q}_{\alpha/2}, \hat{q}_{1-\alpha/2}$) to produce **adaptive** intervals (wider in high-uncertainty regions, tighter in easy regions) while keeping the exact coverage guarantee.
- **Likely Follow-Up:** *When does Conformal Prediction's coverage guarantee break?* Under strong **distribution shift** (violating exchangeability between calibration and test data)—requiring adaptive/weighted conformal updates.
- **Common Trap:** Computing non-conformity residuals on the training set instead of a held-out calibration set, yielding severely under-covered intervals.
</details>

<details>
<summary>74. [Advanced] Compare Demographic Parity, Equalized Odds, and Equal Opportunity, and state the Fairness Impossibility Theorem.</summary>

- **Concise Answer:** **Demographic Parity** requires equal positive prediction rates across protected groups ($P(\hat{Y}=1 \mid A=a) = P(\hat{Y}=1 \mid A=b)$). **Equal Opportunity** requires equal True Positive Rates ($\text{TPR}_a = \text{TPR}_b$). **Equalized Odds** requires both equal TPR and equal FPR across groups. The **Impossibility Theorem** proves that when base rates $P(Y=1 \mid A)$ differ across groups, a non-trivial imperfect classifier cannot simultaneously satisfy calibration, Equalized Odds, and Demographic Parity.
- **Go Deeper:** In `ml_toolkit/explain.py`, group-sliced evaluation (`evaluate_by_group`) audits TPR, FPR, Precision, and positive rate across sensitive attributes. Simply dropping the sensitive column ("fairness through unawareness") fails because zip code, income, or browser agent act as correlated proxies.
- **Likely Follow-Up:** *How can postprocessing mitigate Equal Opportunity gaps?* Group-specific probability thresholds (e.g., `ThresholdOptimizer`) can equalise TPR across groups without retraining, though legal/domain rules govern whether group-aware thresholding is permitted.
- **Common Trap:** Claiming "we removed `gender` and `race` from the features, so our model is fair."
</details>

<details>
<summary>75. [Advanced] How do you statistically compare two models on the same dataset (McNemar's test, 5x2cv, Bootstrap CIs)?</summary>

- **Concise Answer:** Use **Bootstrap Confidence Intervals** on the test set (resample test rows with replacement $B=1{,}000$ times and compute $\Delta\text{metric}$) to check if $0$ lies outside the 95% CI. For binary classifiers on a single test set, **McNemar's test** compares discordant pairs ($n_{01}$ vs. $n_{10}$ via $\chi^2$). For small datasets with full retraining, **5x2cv paired $t$-test** accounts for training-set overlap variance.
- **Go Deeper:** Standard paired $t$-tests across 10-fold CV folds violate independence (folds share 80–90% of training data), inflating Type I error (false positives).
- **Likely Follow-Up:** *Why does a 0.002 ROC-AUC difference on 500 test rows usually mean nothing?* Bootstrap 95% CI width on $N=500$ is typically $\pm 0.02\text{–}0.04$, dwarfing a `0.002` difference.
- **Common Trap:** Running an independent two-sample $t$-test on 5-fold CV scores of Model A vs. Model B without pairing by fold or accounting for overlap.
</details>

<details>
<summary>76. [Advanced] How do you select a production model across competing metrics (accuracy vs. p99 latency vs. memory vs. fairness)?</summary>

- **Concise Answer:** Formulate hard SLA/compliance **constraints** (e.g., p99 latency $< 25\text{ ms}$, artifact $< 200\text{ MB}$, TPR gap $< 5\%$) to filter infeasible candidates, then pick the top primary-metric model along the **Pareto frontier** (where no candidate improves one objective without hurting another).
- **Go Deeper:** For example, a 500-tree LightGBM might score `0.862` PR-AUC at `4 ms` p99 latency, while a 20-model stacked ensemble scores `0.865` at `180 ms`—the 0.003 gain rarely justifies 45x latency and operational complexity.
- **Likely Follow-Up:** *How can you keep most of an ensemble's accuracy at linear/single-tree latency?* Knowledge distillation (training a compact GBDT or small MLP to mimic the ensemble's soft probabilities) or ONNX Runtime export.
- **Common Trap:** Optimising offline CV accuracy in isolation and discovering at deployment that the model misses the serving SLA by 10x.
</details>

---

### Topic 10: Tuning, Explainability & Production Serving/Drift

> Related modules: [`15-tuning-and-selection/`](../15-tuning-and-selection/README.md), [`16-explainability-and-fairness/`](../16-explainability-and-fairness/README.md), [`17-saving-serving-and-monitoring/`](../17-saving-serving-and-monitoring/README.md)

<details>
<summary>77. [Basic] Compare Grid Search, Random Search, Bayesian Optimisation (Optuna / TPE), and Successive Halving / Hyperband.</summary>

- **Concise Answer:** **Grid Search** tries every Cartesian combination (scales exponentially $O(k^d)$, wastes budget on unimportant hyperparameters). **Random Search** samples uniformly/log-uniformly and explores continuous/important dimensions much more efficiently. **Bayesian Optimisation (TPE)** models $P(\text{params} \mid \text{good score})$ to focus trials on promising regions. **Successive Halving / Hyperband** prunes poorly performing trials early at low budgets (fewer trees/epochs).
- **Go Deeper:** Always sample learning rates and regularisation strengths (`learning_rate`, `C`, `alpha`, `reg_lambda`) on a **log-uniform** scale. Note that `Optuna 5.1.0` is unverified in our local scratch env, whereas scikit-learn's `HalvingRandomSearchCV` is built-in and verified.
- **Likely Follow-Up:** *Which hyperparameters should you tune first in XGBoost/LightGBM?* Start with `learning_rate` + `n_estimators` (with early stopping), `max_depth` / `num_leaves`, and `min_child_samples` / `min_child_weight`, before fine-tuning `subsample`, `colsample_bytree`, and `reg_alpha`/`reg_lambda`.
- **Common Trap:** Tuning 12 hyperparameters with 5-value grids ($5^{12} \approx 244\text{ million}$ fits) instead of Random/TPE search with 50–100 trials.
</details>

<details>
<summary>78. [Basic] Compare Impurity-based Feature Importance (MDI) vs. Permutation Importance: cardinality bias and correlated features.</summary>

- **Concise Answer:** **MDI (Mean Decrease in Impurity)** sums split gains on the *training* set—it is fast, but heavily biased toward high-cardinality/continuous features and can assign high importance to noise features that overfit training data. **Permutation Importance** shuffles each column on *held-out validation data* and measures actual metric drop, reflecting true generalisation contribution.
- **Go Deeper:** Both methods struggle with **strongly correlated** features: if `feat_A` and `feat_B` are 0.99 correlated, permuting `feat_A` alone lets the model rely on `feat_B`, making *both* look artificially unimportant! Mitigate by clustering correlated features or using conditional/SHAP attributions.
- **Likely Follow-Up:** *What does a negative Permutation Importance mean?* Shuffling that feature slightly *improved* validation score—indicating the feature is pure noise that hurt generalisation.
- **Common Trap:** Computing Permutation Importance on `X_train` instead of `X_val`—it will just confirm which features the model memorised.
</details>

<details>
<summary>79. [Basic] Why are `pickle` and `joblib` unsafe for untrusted model artifacts, and how do `skops` and ONNX solve this?</summary>

- **Concise Answer:** Python's `pickle` (and `joblib`, which wraps `pickle`) executes arbitrary `__reduce__` opcodes during `load()`, enabling **Remote Code Execution (RCE)** if an artifact is tampered with or downloaded from an untrusted source. **`skops`** persists scikit-learn objects in a ZIP/JSON format and requires explicit allow-listing of untrusted types on load; **ONNX** exports a static computation graph of operators with zero Python code execution.
- **Go Deeper:** In `ml_toolkit/persist.py`, every saved artifact is paired with structured `ModelMetadata` (library versions, feature schema, SHA-256 checksum, training timestamp) so version mismatches fail loudly at startup. (Note: `skops 0.16.0` is unverified locally, while `onnxruntime 1.31.1` is scratch-verified.)
- **Likely Follow-Up:** *Besides security, what is another major advantage of ONNX over `pickle`?* Cross-language, low-latency inference (`onnxruntime` in C++/Rust/Go/Java) and immunity to Python/scikit-learn minor-version pickle incompatibilities.
- **Common Trap:** Loading a `joblib` file from an external S3 bucket or user upload inside a production API without checksum verification or format sandboxing.
</details>

<details>
<summary>80. [Intermediate] Compare SHAP (TreeSHAP / KernelSHAP), LIME, Partial Dependence Plots (PDP), and ICE.</summary>

- **Concise Answer:** **SHAP** computes additive game-theoretic Shapley values guaranteeing local accuracy (attributions sum to $f(x) - \mathbb{E}[f(X)]$) and consistency; `TreeSHAP` is exact and fast ($O(TLD^2)$) for trees, while `KernelSHAP` is model-agnostic and slower. **LIME** fits a local linear surrogate around perturbed samples (can be unstable across random seeds). **PDP** shows global average marginal effect; **ICE** plots per-row curves to reveal heterogeneous interactions that PDP averages away.
- **Go Deeper:** Classical PDP assumes features are independent—averaging over impossible feature combinations (e.g., `age=5, income=$500k`) creates extrapolation artifacts; **ALE (Accumulated Local Effects)** fixes this by integrating local differences. (Note: `shap 0.54.1` is unverified locally.)
- **Likely Follow-Up:** *When can `TreeSHAP` disagree with intuition on correlated features?* Under `tree_path_dependent` vs. `interventional` background perturbation—interventional SHAP breaks feature correlations, while path-dependent spreads credit across correlated splits.
- **Common Trap:** Treating SHAP values as **causal** effects ("increasing feature X by 1 will cause outcome Y")—SHAP explains the *model's* correlation-based predictions, not real-world causality.
</details>

<details>
<summary>81. [Intermediate] How do you detect Data Drift and Missingness Spikes in production (`ml_toolkit/monitor.py`)?</summary>

- **Concise Answer:** Compare live production windows against the training/validation baseline using **Population Stability Index (PSI)** on binned distributions ($\text{PSI} < 0.1$: stable; $0.1\text{–}0.25$: moderate; $\ge 0.25$: significant shift), two-sample **Kolmogorov–Smirnov (KS) test** for continuous features, Chi-Square/TVD for categoricals, and **missing-rate delta** checks for upstream pipeline breakages.
- **Go Deeper:** On huge sample sizes ($N > 100{,}000$), the KS test $p$-value becomes hypersensitive ($p < 10^{-10}$ for tiny irrelevant shifts), so pair $p$-values with effect-size metrics like **PSI** or **Wasserstein distance**. Also monitor prediction score drift $P(\hat{Y})$—often the earliest signal when multiple small feature shifts compound.
- **Likely Follow-Up:** *A single unimportant feature has $\text{PSI} = 0.40$—should you trigger an immediate retrain?* Not necessarily: weight drift alerts by **feature importance / SHAP** so noisy low-impact columns don't page on-call engineers.
- **Common Trap:** Setting `bins` dynamically on the *production* window instead of freezing baseline quantile bin edges—shifting bin edges invalidates PSI.
</details>

<details>
<summary>82. [Intermediate] Compare Online FastAPI Serving vs. Chunked Batch Scoring: latency budgets, caching, and idempotency.</summary>

- **Concise Answer:** **Online serving** (e.g., FastAPI `lifespan` loading model once into memory, Redis caching for repeated entity lookups, `< 50 ms` SLA) handles real-time user-facing decisions (fraud at checkout, dynamic pricing). **Chunked batch scoring** processes millions of rows offline via Parquet/SQL chunks on a schedule (churn risk, nightly recommendations) with **idempotency keys** so retries never duplicate downstream actions.
- **Go Deeper:** Keep ML training/preprocessing logic cleanly separated from HTTP/queue boilerplate: the ML module exports a versioned `Pipeline`/ONNX artifact + schema contract, while the FastAPI service handles request validation, timeouts, Redis caching, and async background queues.
- **Likely Follow-Up:** *What happens if you load a 500 MB model inside the FastAPI route handler instead of `lifespan`?* Every HTTP request reloads 500 MB from disk, destroying latency and crashing memory under concurrency.
- **Common Trap:** Running synchronous heavy batch predictions inside a FastAPI async event loop without offloading to a worker/threadpool, blocking all concurrent health checks and requests.
</details>

<details>
<summary>83. [Advanced] Compare Scheduled vs. Drift-Triggered vs. Performance-Triggered retraining, and Shadow vs. Canary rollouts.</summary>

- **Concise Answer:** **Scheduled** retraining (weekly/monthly) is simple and predictable; **Drift-triggered** reacts early to covariate shifts before business KPIs degrade; **Performance-triggered** retrains only when delayed ground-truth metrics (PR-AUC, MAE) drop below SLA. Before full promotion, **Shadow** mirrors live traffic to the candidate silently to verify latency/errors/score distribution, and **Canary** routes a small live fraction (e.g., 5%) with automated rollback gates.
- **Go Deeper:** Always compare the retrained candidate against the current production champion on a **fresh recent holdout window** (champion-challenger gate)—never auto-promote a model just because a cron job finished.
- **Likely Follow-Up:** *Why can blind automated retraining on drift be dangerous?* If a short-lived upstream bug (e.g., `age` sent as `0` for 2 hours) triggers retraining, you bake corrupted data into the new champion model.
- **Common Trap:** Promoting a challenger model based solely on offline CV without running a shadow latency/schema check on real production payloads.
</details>

<details>
<summary>84. [Advanced] What is Training-Serving Skew, and how do Feature Stores, `Pipeline` bundling, and schema contracts prevent it?</summary>

- **Concise Answer:** Training-Serving Skew occurs when feature values, preprocessing transforms, or data types differ between offline training and online serving (e.g., SQL training query uses `7-day` rolling mean with different timezone/null handling than the Python serving service). Prevent it by bundling all transforms inside a single serialized `Pipeline`/ONNX graph, enforcing strict schema contracts (column names, dtypes, ranges), and reading point-in-time consistent features from a shared Feature Store.
- **Go Deeper:** Subtle skew sources include: training on backfilled/corrected historical tables while serving sees raw uncleaned events, integer vs. float casting, and category string casing (`"US"` vs `"us"`).
- **Likely Follow-Up:** *How do you test for training-serving skew in CI?* Log a sample of live production feature vectors, run the offline training feature pipeline on the same entity/timestamps, and assert exact numerical parity (`np.allclose`) between online and offline vectors.
- **Common Trap:** Re-implementing `StandardScaler` or `OneHotEncoder` math manually in a Go/Java/TypeScript microservice instead of exporting the fitted transform or ONNX graph.
</details>

<details>
<summary>85. [Advanced] How do you monitor model quality in production when ground-truth labels are delayed by weeks or months (e.g., 90-day loan default)?</summary>

- **Concise Answer:** You cannot wait 90 days to discover a broken model. Combine **immediate proxy signals**—input feature drift (PSI/KS weighted by SHAP importance), missingness/range contract violations, and prediction score distribution drift $P(\hat{Y})$—with **early leading indicators** (e.g., 7-day missed first payment) and **stratified human audit sampling** of high-confidence and borderline predictions.
- **Go Deeper:** When delayed labels finally mature, join them back by `prediction_id` + `timestamp` to compute **cohort-based** performance (PR-AUC, ECE, business cost by cohort week) and check whether calibration has drifted even if ranking held.
- **Likely Follow-Up:** *Why is monitoring prediction drift $P(\hat{Y})$ so valuable under label delay?* If the average predicted default probability jumps from 3% to 18% overnight, either the world changed dramatically or an upstream feature broke—giving you an instant alarm on day 0.
- **Common Trap:** Treating "zero alerts on HTTP 200 latency" as proof that a label-delayed ML model is still accurate.
</details>

---

**Navigation:** [Prev: Module 19 Index](./README.md) | [Module Index](./README.md) | [Next: CS Fundamentals ML Bank](../../../07-cs-fundamentals/machine-learning-core/10-interview-bank/00-ml-interview-bank.md)
