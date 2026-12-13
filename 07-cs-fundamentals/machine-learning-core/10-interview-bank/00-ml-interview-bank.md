# Machine Learning Interview Question Bank

> **Target Count:** 128 graded `<details>` Q&As + 45 rapid-fire one-liners | **Editorial Importance:** Core

---

## 1. How to Structure Your Answer

1. **Direct Answer First:** State the definition, decision, or outcome in 1–2 crisp sentences.
2. **Mechanism:** Explain *why* or *how* it works internally (formula, architecture, or concrete example).
3. **Trade-Offs ("It Depends"):** Name the deciding factors, failure modes, and edge cases.

---

## 2. Rapid-Fire One-Liners

| # | Question | One-Line Answer |
| :-: | :--- | :--- |
| 1 | What is the Bias-Variance Trade-off? | Total error decomposes into irreducible noise plus $\text{Bias}^2$ (underfitting) and $\text{Variance}$ (overfitting). |
| 2 | What is Data Leakage? | Information from outside the training split (or future/target) inadvertently entering model training. |
| 3 | Why split into Train / Val / Test? | Train fits weights, Val tunes hyperparameters, and Test gives an unbiased final generalisation estimate. |
| 4 | What is $k$-fold Cross-Validation? | Splitting data into $k$ folds, training on $k-1$ and validating on $1$ repeatedly to average performance. |
| 5 | When is Stratified K-Fold required? | Classification with imbalanced classes so every fold preserves the class ratio. |
| 6 | What is L1 vs. L2 regularisation? | L1 ($\sum \|w_i\|$) drives weights to exact zero (sparsity); L2 ($\sum w_i^2$) shrinks weights smoothly toward zero. |
| 7 | Why do linear models need feature scaling? | Gradient descent converges faster and L1/L2 penalties treat features fairly only when scales match. |
| 8 | Do tree-based models need feature scaling? | No—decision trees split on monotonic feature thresholds and are invariant to monotonic scaling. |
| 9 | One-Hot Encoding vs. Target Encoding? | One-Hot creates binary columns (high-dim); Target Encoding maps categories to smoothed target means (risk of leakage). |
| 10 | What is SMOTE? | Synthetic Minority Over-sampling Technique that interpolates new minority samples in feature space (fit inside CV only). |
| 11 | Why use PCA? | Orthogonal linear projection onto directions of maximum variance to reduce dimensionality and multicollinearity. |
| 12 | What is the Curse of Dimensionality? | As features $D$ grow, data becomes exponentially sparse and Euclidean distances lose contrast. |
| 13 | What is OLS's closed-form solution? | $\hat{\beta} = (X^T X)^{-1} X^T y$, which is $O(D^3)$ and fails if $X^T X$ is singular. |
| 14 | Why use Log-Loss (BCE) instead of MSE for classification? | BCE is convex for logistic regression and penalises confident wrong predictions logarithmically without vanishing gradients. |
| 15 | What does the SVM hyperparameter $C$ control? | Trade-off between a wide margin (low $C$, higher bias) and fewer margin violations (high $C$, higher variance). |
| 16 | What is the Kernel Trick? | Computing inner products in a high-dimensional feature space $K(x_i, x_j)$ without explicitly materialising the coordinates. |
| 17 | Bagging vs. Boosting? | Bagging trains independent trees in parallel to cut variance (Random Forest); Boosting trains sequential trees on residuals to cut bias (GBDT). |
| 18 | Why does Random Forest subsample features (`max_features`)? | To decorrelate trees so averaging them reduces variance more effectively. |
| 19 | What makes XGBoost/LightGBM fast? | Histogram binning, second-order Taylor gradients (Hessians), and sparsity-aware split finding. |
| 20 | Why is Naive Bayes "naive"? | It assumes features are conditionally independent given the class label. |
| 21 | k-Means vs. DBSCAN? | k-Means finds $k$ spherical clusters; DBSCAN finds arbitrary-shaped dense clusters and labels outliers as noise. |
| 22 | What is Silhouette Score? | $(b - a) / \max(a, b) \in [-1, 1]$, measuring cluster cohesion vs. separation. |
| 23 | Precision vs. Recall? | Precision is $\text{TP}/(\text{TP}+\text{FP})$ (quality of positive predictions); Recall is $\text{TP}/(\text{TP}+\text{FN})$ (coverage of actual positives). |
| 24 | ROC-AUC vs. PR-AUC? | ROC-AUC evaluates TPR vs. FPR across thresholds; PR-AUC focuses on Precision vs. Recall and is better for rare positives. |
| 25 | What is Calibration? | Predicted probability $p$ matches the empirical true positive frequency $p$ (measured via Brier score / ECE). |
| 26 | What is Simpson's Paradox? | A trend appearing in aggregated data reverses when stratified into subgroups due to a confounding variable. |
| 27 | Adam vs. AdamW? | AdamW decouples L2 weight decay from the adaptive gradient moment update, improving generalisation. |
| 28 | Why use Cosine Annealing + Warmup? | Warmup prevents early gradient explosion in Transformers; cosine decay smoothly settles weights into flat minima. |
| 29 | Why did ReLU replace Sigmoid in hidden layers? | ReLU ($\max(0, x)$) avoids vanishing gradients for $x > 0$ and is cheap to compute. |
| 30 | What is Dead ReLU? | Neurons stuck outputting $0$ for all inputs receive zero gradient and never recover (mitigated by LeakyReLU/GELU). |
| 31 | BatchNorm vs. LayerNorm? | BatchNorm normalises across the batch dimension (CNNs); LayerNorm normalises across features per token (Transformers). |
| 32 | What do Residual (Skip) Connections solve? | Vanishing gradients and degradation in deep networks by giving gradients an unimpeded identity highway. |
| 33 | Why do LSTMs beat vanilla RNNs? | Gated cell state (forget, input, output gates) preserves long-range gradients across time steps. |
| 34 | What is Scaled Dot-Product Attention? | $\text{softmax}(QK^T / \sqrt{d_k})V$, where $\sqrt{d_k}$ prevents dot products from saturating softmax. |
| 35 | Why use Positional Encodings in Transformers? | Self-attention is permutation-equivariant and has no built-in notion of token order. |
| 36 | Encoder vs. Decoder-only LLMs? | Encoders (BERT) use bidirectional attention for representation; Decoders (GPT) use causal masked attention for generation. |
| 37 | What is LoRA? | Low-Rank Adaptation: freezing base LLM weights and training tiny low-rank adapter matrices $BA$ ($r \ll d$). |
| 38 | What is RAG? | Retrieval-Augmented Generation: fetching relevant external chunks at query time to ground LLM responses and cut hallucinations. |
| 39 | What is Perplexity? | $\exp(\text{cross-entropy loss})$, measuring how surprised a language model is by a sequence. |
| 40 | What is IoU in Object Detection? | Intersection over Union between predicted and ground-truth bounding boxes. |
| 41 | What is the Markov Property? | The next state depends only on the current state and action, not on prior history. |
| 42 | Q-Learning vs. SARSA? | Q-Learning is off-policy ($\max_{a'}$); SARSA is on-policy (uses actual next action $a'$). |
| 43 | Data Drift vs. Concept Drift? | Data drift shifts $P(X)$; Concept drift shifts $P(Y \mid X)$. |
| 44 | What does PSI ≥ 0.25 mean? | Significant distribution shift between baseline and production data requiring investigation. |
| 45 | SHAP vs. LIME? | SHAP uses consistent game-theoretic Shapley values; LIME fits a local linear surrogate around perturbed samples. |

---

## 3. Questions by Topic & Difficulty

### Topic 1: Foundations, Bias-Variance & Data Leakage

<details>
<summary>1. [Basic] Explain the Bias-Variance Trade-off and how it relates to underfitting and overfitting.</summary>

- **Concise Answer:** Bias is error from overly rigid model assumptions (underfitting), while variance is error from excessive sensitivity to training noise (overfitting). As model complexity increases, bias decreases and variance increases; optimal generalisation sits at the minimum of $\text{Bias}^2 + \text{Variance} + \text{Noise}$.
- **Go Deeper:** For squared error, $\mathbb{E}[(y - \hat{f}(x))^2] = (\mathbb{E}[\hat{f}(x)] - f(x))^2 + \mathbb{E}[(\hat{f}(x) - \mathbb{E}[\hat{f}(x)])^2] + \sigma^2$. Bagging reduces variance; boosting reduces bias.
- **Likely Follow-Up:** *Can a model have both high bias and high variance?* Yes—e.g., an unregularised high-degree polynomial trained on the wrong feature subset or heavily corrupted data.
- **Common Trap:** Saying "irreducible noise can be eliminated with a bigger neural network"—$\sigma^2$ is inherent in the data-generating process.
</details>

<details>
<summary>2. [Basic] What is data leakage, and what are the three most common ways it happens?</summary>

- **Concise Answer:** Data leakage occurs when information unavailable at prediction time—or from the validation/test split—leaks into training, inflating offline metrics while failing in production. The three classic sources are: (1) fitting scalers/imputers/encoders before splitting, (2) using future target-derived features, and (3) splitting grouped/temporal data randomly.
- **Go Deeper:** Example of target leakage: including `loan_late_fee_amount` when predicting whether a loan will default at origination time.
- **Likely Follow-Up:** *How do you prevent preprocessing leakage?* Wrap all transforms in a `Pipeline` and fit strictly inside each training fold.
- **Common Trap:** Checking for leakage only in features and forgetting that `StandardScaler.fit_transform(X)` before `train_test_split` leaks test mean/variance.
</details>

<details>
<summary>3. [Basic] Why do we need a separate Validation set in addition to Train and Test sets?</summary>

- **Concise Answer:** If you tune hyperparameters or select models directly on the Test set, information about the Test set leaks into your choices, making Test performance an optimistically biased estimate. The Validation set guides model selection, while the Test set is touched once at the end for an unbiased evaluation.
- **Go Deeper:** With small datasets, $k$-fold CV on the training split replaces a single fixed validation split, while keeping a held-out test set untouched.
- **Likely Follow-Up:** *What if you iterate on the test set 20 times?* You effectively overfit the test set ("adaptive overfitting") and need a fresh holdout.
- **Common Trap:** Reporting validation CV score as the final unbiased metric after tuning 50 hyperparameter configs on it.
</details>

<details>
<summary>4. [Basic] When must you use GroupKFold or TimeSeriesSplit instead of standard K-Fold?</summary>

- **Concise Answer:** Use `GroupKFold` when multiple rows share an entity (e.g., multiple scans per patient or transactions per user) so the same entity never appears in both train and validation. Use `TimeSeriesSplit` for temporal data so the model never trains on future timestamps to predict the past.
- **Go Deeper:** Standard K-Fold assumes i.i.d. rows; violating independence lets the model memorise patient IDs or future market regimes.
- **Likely Follow-Up:** *Should you use a gap/embargo in time-series splits?* Yes, if labels have a horizon (e.g., 7-day forward return), add a 7-day gap between train end and validation start.
- **Common Trap:** Using `StratifiedKFold` on stock-price or clickstream logs, which leaks future autocorrelation into past folds.
</details>

<details>
<summary>5. [Basic] Distinguish Parametric vs. Non-Parametric models with examples.</summary>

- **Concise Answer:** Parametric models assume a fixed functional form with a bounded number of parameters regardless of dataset size (e.g., Linear/Logistic Regression, Naive Bayes). Non-parametric models grow their effective capacity with the data (e.g., k-NN, Decision Trees, RBF SVM).
- **Go Deeper:** Parametric models train fast and need less data, but suffer high bias if the true relationship violates the assumed form. Non-parametric models are flexible but need more data and regularisation to avoid overfitting.
- **Likely Follow-Up:** *Are Neural Networks parametric?* Technically yes (fixed architecture = fixed parameter count), though over-parameterised NNs behave flexibly like non-parametric smoothers.
- **Common Trap:** Thinking "non-parametric" means "has zero parameters"—it means the number of parameters is not fixed a priori.
</details>

<details>
<summary>6. [Intermediate] How do you diagnose whether a model is suffering from high bias or high variance using learning curves?</summary>

- **Concise Answer:** Plot training error and validation error against training set size. High bias shows both training and validation errors converging to a high, unacceptable plateau with a small gap between them. High variance shows low training error but a large persistent gap to validation error.
- **Go Deeper:** For high bias, add features, reduce regularisation, or increase model capacity; adding more rows will not help. For high variance, collect more data, increase regularisation, or reduce feature count.
- **Likely Follow-Up:** *What if training error is low and validation error is also low, yet production fails?* Check for data leakage or distribution shift.
- **Common Trap:** Collecting 10x more training data when the model is already underfitting (high bias).
</details>

<details>
<summary>7. [Intermediate] Explain Discriminative vs. Generative models.</summary>

- **Concise Answer:** Discriminative models learn the decision boundary or conditional probability $P(Y \mid X)$ directly (e.g., Logistic Regression, SVM, Random Forest). Generative models learn the joint distribution $P(X, Y) = P(X \mid Y)P(Y)$ and use Bayes' rule to classify (e.g., Naive Bayes, LDA, GMM).
- **Go Deeper:** Discriminative models usually achieve higher classification accuracy with large data because they don't waste capacity modelling $P(X)$. Generative models handle missing features naturally, detect out-of-distribution samples, and can synthesise new $X$.
- **Likely Follow-Up:** *How do Logistic Regression and Naive Bayes compare asymptotically?* Ng & Jordan showed Naive Bayes converges faster at very small $N$, while Logistic Regression wins asymptotically as $N \to \infty$.
- **Common Trap:** Thinking "generative" only refers to LLMs/diffusion models—classical statistical models like LDA and Naive Bayes are generative too.
</details>

<details>
<summary>8. [Intermediate] Why is MLE equivalent to minimising Cross-Entropy / MSE under common noise assumptions?</summary>

- **Concise Answer:** Maximising the Bernoulli log-likelihood of binary labels yields the exact negative Binary Cross-Entropy loss. Maximising the Gaussian log-likelihood of continuous targets (assuming homoscedastic Gaussian noise $\epsilon \sim \mathcal{N}(0, \sigma^2)$) yields the exact Mean Squared Error loss.
- **Go Deeper:** Similarly, Laplace noise $\epsilon \sim \text{Laplace}(0, b)$ corresponds to L1 (MAE) loss, explaining why MAE is outlier-robust.
- **Likely Follow-Up:** *What happens if you add a Gaussian prior on weights to MLE?* You get Maximum A Posteriori (MAP) estimation, which equals L2 (Ridge) regularisation.
- **Common Trap:** Forgetting that MSE implicitly assumes constant variance (homoscedastic) Gaussian residuals.
</details>

<details>
<summary>9. [Intermediate] What is Double Descent in modern deep learning?</summary>

- **Concise Answer:** Classical U-shaped bias-variance curves predict test error rises indefinitely once model capacity passes the interpolation threshold (zero training error). Double descent shows that pushing capacity *far* beyond the interpolation threshold (over-parameterisation) causes test error to drop a second time, because gradient descent / implicit regularisation finds smooth minimum-norm interpolators.
- **Go Deeper:** Observed by Belkin et al. (2019) in both neural networks and random features; peak test error occurs right at the interpolation threshold where parameters $\approx$ training samples.
- **Likely Follow-Up:** *Does this mean regularisation is obsolete?* No—explicit regularisation (weight decay, dropout) still smooths out the interpolation peak and improves generalisation.
- **Common Trap:** Claiming double descent invalidates the bias-variance trade-off; it refines how effective complexity behaves in over-parameterised regimes.
</details>

<details>
<summary>10. [Intermediate] How do you handle a dataset where $D \gg N$ (e.g., 50,000 gene features, 200 patients)?</summary>

- **Concise Answer:** Use strong regularisation (Lasso/Elastic Net for sparse feature selection, or Ridge/Linear SVM), dimensionality reduction (PCA), and nested cross-validation to prevent overfitting the validation split. Avoid deep neural nets or deep unregularised trees that easily memorise 200 samples.
- **Go Deeper:** Ensure feature selection is performed strictly *inside* each CV fold; selecting top-100 genes on the full dataset before CV is a classic bioinformatics leakage bug.
- **Likely Follow-Up:** *Why Elastic Net over pure Lasso when $D \gg N$?* Lasso can select at most $N$ features and picks arbitrarily among correlated genes; Elastic Net's L2 term groups correlated features together.
- **Common Trap:** Running OLS without regularisation—$X^T X$ is singular (non-invertible) whenever $D > N$.
</details>

<details>
<summary>11. [Advanced] What is Nested Cross-Validation, and when is it necessary?</summary>

- **Concise Answer:** Nested CV uses an inner loop for hyperparameter tuning/model selection and an outer loop for unbiased performance evaluation. It is necessary on small datasets where tuning on a single CV loop overfits the hyperparameter search to that specific split.
- **Go Deeper:** If you have 5 outer folds and 5 inner folds with 10 hyperparameter configs, you train $5 \times 5 \times 10 + 5 = 255$ models—computationally expensive, so reserve it for small $N$ (<10k rows).
- **Likely Follow-Up:** *Does Nested CV return a single final model?* No, it estimates the expected performance of the *tuning procedure*; to deploy, you run the inner tuning procedure on 100% of the data.
- **Common Trap:** Reporting the best inner-loop CV score as the final generalisation metric.
</details>

<details>
<summary>12. [Advanced] Explain the difference between Predictive Modelling and Causal Inference.</summary>

- **Concise Answer:** Predictive modelling estimates $\mathbb{E}[Y \mid X]$ (correlation) to forecast outcomes under unchanged conditions, whereas causal inference estimates $\mathbb{E}[Y \mid \text{do}(X)]$ (intervention) to determine what happens if we actively change a variable. Confounders can make a strong predictor completely useless—or harmful—as an intervention lever.
- **Go Deeper:** Example: people carrying umbrellas correlate with rain, but banning umbrellas won't stop rain. Uplift modelling (CATE) estimates the causal treatment effect $\tau(x) = \mathbb{E}[Y(1) - Y(0) \mid X=x]$ for targeted marketing or medicine.
- **Likely Follow-Up:** *How do you estimate causal effects without an A/B test?* Difference-in-Differences, Propensity Score Matching, Instrumental Variables, or Regression Discontinuity.
- **Common Trap:** Using SHAP or feature importance from a predictive model to recommend business interventions.
</details>

<details>
<summary>13. [Advanced] Why does multicollinearity hurt linear regression interpretability even if predictions stay accurate?</summary>

- **Concise Answer:** When two features are highly correlated, $X^T X$ becomes nearly singular (ill-conditioned), causing OLS coefficient estimates to have huge variance—flipping signs or exploding in opposite directions while summing to nearly the same prediction.
- **Go Deeper:** Diagnose with Variance Inflation Factor ($\text{VIF}_j = \frac{1}{1 - R_j^2}$; $\text{VIF} > 5\text{–}10$ signals severe collinearity). Fix by dropping redundant features, combining them via PCA, or applying Ridge/Elastic Net.
- **Likely Follow-Up:** *Does multicollinearity affect tree-based models' accuracy?* No, though it splits feature importance arbitrarily between the correlated columns.
- **Common Trap:** Assuming a small $p$-value or large coefficient on a collinear feature means it is uniquely important.
</details>

<details>
<summary>14. [Advanced] How do you establish a meaningful baseline before building complex ML models?</summary>

- **Concise Answer:** Build a three-tier baseline: (1) a heuristic/dummy rule (majority class, mean/median, or last-value carry-forward), (2) a simple interpretable model (Logistic/Ridge Regression on basic features), and (3) an existing business rule if one exists. Complex models must beat these on both the primary metric and latency/maintenance cost.
- **Go Deeper:** On imbalanced fraud (0.1% positive), a dummy classifier gets 99.9% accuracy—immediately exposing if your metric is broken.
- **Likely Follow-Up:** *What if a simple heuristic beats your GBDT?* You likely have a bug, data leakage in your expectations, or insufficient signal in the features.
- **Common Trap:** Spending two weeks tuning a Transformer before verifying a 5-line Logistic Regression baseline.
</details>

---

### Topic 2: Data Preprocessing, Feature Engineering & Imbalanced Data

<details>
<summary>15. [Basic] Compare Mean/Median/Mode imputation vs. Model-based imputation (KNN/MICE), and when should you add a missingness indicator?</summary>

- **Concise Answer:** Mean/median imputation is fast and simple (prefer median for skewed data) but shrinks variance and ignores feature correlations. KNN/MICE imputes using other features, preserving relationships at higher compute cost. Add a binary `is_missing` indicator whenever missingness is informative (Missing Not At Random, e.g., unreported income).
- **Go Deeper:** Tree frameworks like XGBoost and LightGBM learn optimal default directions for `NaN` values automatically during splitting, often beating manual imputation.
- **Likely Follow-Up:** *What are MCAR, MAR, and MNAR?* Missing Completely At Random, Missing At Random (depends on observed features), and Missing Not At Random (depends on the missing value itself).
- **Common Trap:** Computing the median on the entire dataset before train/test splitting.
</details>

<details>
<summary>16. [Basic] Standardisation (Z-score) vs. Min-Max Normalisation vs. RobustScaler—when to use each?</summary>

- **Concise Answer:** Standardisation ($z = (x-\mu)/\sigma$) centres at 0 with unit variance and handles unbounded features well (default for Linear/Logistic, SVM, PCA, NNs). Min-Max scales to $[0, 1]$ and is useful for bounded inputs like image pixels or NNs expecting $[0,1]$, but is crushed by outliers. `RobustScaler` uses median and IQR, making it best when heavy outliers exist.
- **Go Deeper:** If a single outlier is 1,000x larger than normal values, Min-Max squeezes all normal points into $[0, 0.001]$, destroying resolution.
- **Likely Follow-Up:** *Do you scale one-hot encoded binary columns?* Usually unnecessary, and scaling sparse matrices destroys sparsity unless `with_mean=False`.
- **Common Trap:** Applying `StandardScaler` to target labels in classification (never scale class labels!).
</details>

<details>
<summary>17. [Basic] How should you encode high-cardinality categorical features (e.g., 10,000 ZIP codes)?</summary>

- **Concise Answer:** Avoid One-Hot Encoding (creates 10k sparse columns). Use **Out-of-Fold Smoothed Target Encoding** (for GBDTs/linear models), **Frequency/Count Encoding**, **Entity Embeddings** (for neural networks), or **Feature Hashing** (fixed memory budget when new categories appear at serving time).
- **Go Deeper:** Smoothed Target Encoding blends the category's mean target with the global mean: $\frac{n_c \bar{y}_c + m \bar{y}_{\text{global}}}{n_c + m}$, preventing rare categories from overfitting.
- **Likely Follow-Up:** *What happens if an unseen category appears in production?* Map rare/unseen categories to an `UNK` bucket or fall back to the global prior.
- **Common Trap:** Computing Target Encoding across the whole training set without out-of-fold smoothing—this leaks the row's own label into its feature!
</details>

<details>
<summary>18. [Basic] How do you encode cyclical features like hour-of-day (0–23) or day-of-week?</summary>

- **Concise Answer:** Map them onto a circle using sine and cosine transforms: $\sin(2\pi t / T)$ and $\cos(2\pi t / T)$ (where $T=24$ for hours). This preserves continuity so hour 23 and hour 0 are adjacent in feature space rather than maximally far apart.
- **Go Deeper:** You need *both* $\sin$ and $\cos$ because $\sin$ alone maps two different hours (e.g., 3 AM and 9 AM) to the same value.
- **Likely Follow-Up:** *Do tree models need sin/cos cyclical encoding?* Less critically than linear/NN models, though it still helps trees avoid needing two splits to isolate midnight.
- **Common Trap:** Leaving hour-of-day as an integer 0–23 in a linear model, implying 11 PM is "23x larger" than midnight.
</details>

<details>
<summary>19. [Intermediate] Compare Oversampling (SMOTE), Undersampling, and Class Weights for imbalanced classification.</summary>

- **Concise Answer:** **Class weights** (`class_weight='balanced'`) reweight the loss function without duplicating data or discarding majority samples—usually the cleanest first step. **Undersampling** speeds up training on massive datasets but discards information. **SMOTE** synthesises minority neighbours to help linear/kNN boundaries, but can amplify noise in high dimensions.
- **Go Deeper:** Note that changing class weights or oversampling shifts the model's predicted probabilities (calibration) upward toward the minority class; recalibrate or adjust thresholds afterward if true probabilities are needed.
- **Likely Follow-Up:** *Should you apply SMOTE to the validation/test set?* Never! Validation and test sets must reflect the true production class distribution.
- **Common Trap:** Applying SMOTE *before* cross-validation splitting, which leaks synthetic near-duplicates of validation points into training folds.
</details>

<details>
<summary>20. [Intermediate] Why are log transforms ($x \mapsto \ln(1+x)$) and Box-Cox/Yeo-Johnson transforms useful?</summary>

- **Concise Answer:** Real-world features like income, transaction size, or session duration are heavily right-skewed. Log/power transforms compress extreme right tails, approximate normality, stabilise variance, and turn multiplicative relationships into additive ones for linear models and neural networks.
- **Go Deeper:** Use `log1p` ($\ln(1+x)$) when zeros exist; use Yeo-Johnson when negative values exist (Box-Cox requires strictly positive inputs).
- **Likely Follow-Up:** *If you log-transform the target $y$ in regression, how do you invert predictions?* Exponentiate ($\exp(\hat{y}) - 1$), noting that $\exp(\mathbb{E}[\ln y])$ predicts the geometric mean (median) rather than the arithmetic mean unless a Duan smearing / $\sigma^2/2$ correction is applied.
- **Common Trap:** Applying `log(x)` directly to features containing `0` or negative numbers (`-inf` / `NaN`).
</details>

<details>
<summary>21. [Intermediate] Compare Filter, Wrapper, and Embedded feature selection methods.</summary>

- **Concise Answer:** **Filter** methods score features independently of any model (Pearson correlation, Mutual Information, Chi-Square)—fast, but miss feature interactions. **Wrapper** methods search feature subsets by retraining a model (RFE, Forward Selection)—accurate, but $O(2^D)$ expensive. **Embedded** methods select features during training (Lasso L1, Tree split importance).
- **Go Deeper:** Mutual Information captures non-linear dependencies that Pearson correlation misses, making it a strong fast filter for tabular pipelines.
- **Likely Follow-Up:** *Why can tree-based MDI (Mean Decrease Impurity) feature importance be misleading?* It is biased toward high-cardinality continuous or categorical features; prefer Permutation Importance or TreeSHAP on a validation set.
- **Common Trap:** Running feature selection before CV splitting, which inflates CV accuracy.
</details>

<details>
<summary>22. [Intermediate] How does PCA work mathematically, and what are its limitations?</summary>

- **Concise Answer:** PCA standardises features, computes the covariance matrix $\Sigma = \frac{1}{n-1}X^T X$ (or SVD of $X$), and projects data onto the top-$k$ eigenvectors (principal components) corresponding to the largest eigenvalues. Its limitations are linearity (misses curved manifolds), scale sensitivity, and loss of feature interpretability.
- **Go Deeper:** Choosing $k$ via cumulative explained variance ratio (e.g., $\ge 95\%$) or a scree plot elbow. PCA is unsupervised—the direction of maximum variance is not guaranteed to be the most predictive of $Y$!
- **Likely Follow-Up:** *Why use SVD instead of computing $X^T X$ explicitly?* SVD is numerically more stable and avoids squaring the condition number of $X$.
- **Common Trap:** Running PCA without standardising features first—a feature measured in millimetres will dominate one measured in kilometres.
</details>

<details>
<summary>23. [Intermediate] How should you handle outliers: drop, clip (Winsorise), or keep?</summary>

- **Concise Answer:** First determine if the outlier is a **data error** (e.g., `age = -5` or `999`) or a **valid extreme event** (e.g., a billionaire's income or a true fraud spike). Drop/fix data errors; clip (Winsorise at 1st/99th percentile) or log-transform valid extremes for linear/NN models; or keep them if using robust models (trees, Huber/MAE loss).
- **Go Deeper:** Never delete outliers from the test set just to make test RMSE look better—test data must represent production reality.
- **Likely Follow-Up:** *How does $z$-score outlier detection fail on skewed data?* The outlier itself inflates $\mu$ and $\sigma$ (masking effect); use MAD (Median Absolute Deviation) or IQR ($Q_3 + 1.5 \cdot \text{IQR}$) instead.
- **Common Trap:** Automatically dropping all points with $|z| > 3$ in a fraud detection dataset—those "outliers" are often the fraud cases you are trying to detect!
</details>

<details>
<summary>24. [Intermediate] Explain how CatBoost's Ordered Target Encoding prevents target leakage.</summary>

- **Concise Answer:** Standard target encoding uses the full dataset's labels, leaking target info into features. CatBoost permutes the training rows and computes each row's category target statistic using *only* the rows that appear before it in that random permutation, plus a prior smoothing term.
- **Go Deeper:** Combined with oblivious (symmetric) trees, this makes CatBoost exceptionally strong on datasets rich in categorical features with minimal tuning.
- **Likely Follow-Up:** *Can you replicate this in scikit-learn?* Yes, `sklearn.preprocessing.TargetEncoder` uses internal cross-fitting (out-of-fold) with smoothing by default.
- **Common Trap:** Using `category_encoders.TargetEncoder` on the training set without cross-fitting, causing massive overfitting on high-cardinality IDs.
</details>

<details>
<summary>25. [Advanced] Why do distance-based models (k-NN, k-Means, RBF SVM) degrade in high dimensions?</summary>

- **Concise Answer:** Due to the **curse of dimensionality**, volume grows exponentially with dimension $D$, making samples sparse. For $D \to \infty$, the ratio of the distance to the nearest neighbour vs. the farthest neighbour approaches 1 ($\frac{d_{\max} - d_{\min}}{d_{\min}} \to 0$), so Euclidean distance loses discriminative power.
- **Go Deeper:** Additionally, most volume of a high-dimensional hypersphere concentrates in its thin outer shell. Cosine similarity or dimensionality reduction (PCA/autoencoders) + tree/linear models mitigate this.
- **Likely Follow-Up:** *How many samples are needed to maintain constant density as $D$ doubles?* Exponentially more ($N^2$ if scaling volume).
- **Common Trap:** Thinking k-NN works well on raw 10,000-dimensional TF-IDF vectors without dimensionality reduction or cosine distance.
</details>

<details>
<summary>26. [Advanced] What is Feature Hashing (the Hashing Trick), and what is its main trade-off?</summary>

- **Concise Answer:** Feature hashing applies a deterministic hash function $h(\text{token}) \bmod B$ to map arbitrary string/categorical features directly into a fixed-size vector of dimension $B$, requiring zero vocabulary memory. The trade-off is **hash collisions** (two distinct features mapping to the same bucket) and loss of human interpretability.
- **Go Deeper:** Using a second sign hash $\xi(\text{token}) \in \{-1, +1\}$ makes the inner product unbiased in expectation. Widely used in Vowpal Wabbit and large-scale ad-click models.
- **Likely Follow-Up:** *How do you reduce collision impact?* Increase $B$ (e.g., $2^{20}$) or use Bloom-style multiple hashes.
- **Common Trap:** Using `hash()` in Python (which is salted per process via `PYTHONHASHSEED`) instead of a deterministic hash like MurmurHash3/SHA—breaking reproducibility across serving restarts.
</details>

---

### Topic 3: Supervised Learning (Linear, Trees, Ensembles, SVM, kNN, Naive Bayes)

<details>
<summary>27. [Basic] Why can't we use Linear Regression for binary classification?</summary>

- **Concise Answer:** Linear regression outputs unbounded values in $(-\infty, +\infty)$ rather than valid probabilities in $[0, 1]$, and its MSE loss is heavily distorted by confident correct predictions far from the decision boundary, shifting the threshold. Logistic regression applies the sigmoid function $\sigma(w^T x + b)$ and optimises log-loss.
- **Go Deeper:** Furthermore, binary targets violate linear regression's homoscedastic Gaussian residual assumption.
- **Likely Follow-Up:** *How does Logistic Regression extend to $K > 2$ classes?* Softmax (Multinomial) Regression optimises Categorical Cross-Entropy over $K$ logits.
- **Common Trap:** Saying "Linear Regression can never classify"—it can if thresholded at 0.5, and in fact LDA is closely related, but it is brittle to outliers and uncalibrated.
</details>

<details>
<summary>28. [Basic] Interpret the coefficients of Logistic Regression (log-odds vs. probabilities).</summary>

- **Concise Answer:** A coefficient $\beta_j$ represents the change in **log-odds** ($\ln \frac{p}{1-p}$) for a 1-unit increase in $x_j$, holding other features constant. Equivalently, $e^{\beta_j}$ is the multiplicative **odds ratio**.
- **Go Deeper:** Because sigmoid is non-linear, a 1-unit change in $x_j$ does *not* change probability $p$ by a constant amount—the probability shift is largest near $p = 0.5$ and tiny near $0$ or $1$.
- **Likely Follow-Up:** *What happens to coefficients if features are perfectly linearly separable?* Without L1/L2 regularisation, weights diverge toward $\pm\infty$ to drive sigmoid outputs to exact $0$ and $1$.
- **Common Trap:** Interpreting $\beta_j = 0.5$ as "increasing $x_j$ by 1 increases probability by 50%."
</details>

<details>
<summary>29. [Basic] How does a Decision Tree choose where to split (Gini Impurity vs. Entropy vs. MSE)?</summary>

- **Concise Answer:** At each node, the tree greedily evaluates all features and thresholds to maximise impurity reduction (Information Gain). Classification trees use Gini Impurity ($1 - \sum p_k^2$) or Entropy ($-\sum p_k \log_2 p_k$); regression trees minimise weighted MSE (variance reduction) of the child nodes.
- **Go Deeper:** Gini and Entropy yield nearly identical trees (~98% agreement), though Gini is slightly faster because it avoids $\log$ calculations.
- **Likely Follow-Up:** *Why is tree training greedy?* Finding the globally optimal decision tree is NP-complete.
- **Common Trap:** Thinking decision trees output smooth linear interpolations—their predictions are piecewise-constant step functions and **cannot extrapolate** beyond the training target range.
</details>

<details>
<summary>30. [Basic] Why can't Decision Trees extrapolate on regression tasks?</summary>

- **Concise Answer:** A regression tree predicts the average (or median) of training targets inside each leaf. Any test point outside the training feature range falls into the outermost leaf and receives that leaf's constant training average—it cannot continue an upward or downward trend.
- **Go Deeper:** This is critical in time-series forecasting with a growing trend (e.g., revenue growing YoY): trees will flatline at last year's max unless you detrend the series or use a linear/hybrid model.
- **Likely Follow-Up:** *How do you fix this in tabular forecasting?* Predict the *difference* / residual after a linear trend model, or use Linear Trees.
- **Common Trap:** Feeding raw `year` into XGBoost to forecast 2030 sales when training data only covers 2015–2024.
</details>

<details>
<summary>31. [Basic] How does k-NN work, and what is the effect of $k=1$ vs. large $k$?</summary>

- **Concise Answer:** k-NN is a lazy, non-parametric learner that stores training data and predicts for a query point by majority vote (classification) or average (regression) of its $k$ closest neighbours. $k=1$ has zero bias and very high variance (memorises noise); large $k$ smooths boundaries (higher bias, lower variance).
- **Go Deeper:** Inference is $O(ND)$ brute-force, sped up with KD-Trees/Ball-Trees in low $D$ or Approximate Nearest Neighbours (HNSW, FAISS) in high $D$.
- **Likely Follow-Up:** *Why use odd $k$ in binary classification?* To avoid ties in majority voting.
- **Common Trap:** Using k-NN without feature scaling—a feature with range $[0, 10000]$ completely dominates one in $[0, 1]$.
</details>

<details>
<summary>32. [Intermediate] Explain Random Forest: why do both Bootstrap Sampling and Feature Subsampling matter?</summary>

- **Concise Answer:** Random Forest averages many deep, high-variance trees trained on **bootstrap samples** (bagging) and **random feature subsets** (`max_features`, typically $\sqrt{D}$ for classification, $D/3$ for regression) at each split. Bootstrap sampling diversifies training data, while feature subsampling prevents one dominant feature from making all trees structurally identical—decorrelating them so averaging slashes variance.
- **Go Deeper:** The ~36.8% of rows left out of each bootstrap sample form the **Out-of-Bag (OOB)** set, providing a built-in validation estimate.
- **Likely Follow-Up:** *Does increasing `n_estimators` cause Random Forest to overfit?* No—averaging more i.i.d. trees monotonically reduces variance toward an asymptote without increasing bias.
- **Common Trap:** Confusing Random Forest with Gradient Boosting—adding too many trees *can* overfit in GBDT, whereas it doesn't in Random Forest.
</details>

<details>
<summary>33. [Intermediate] Compare Gradient Boosted Decision Trees (GBDT) and Random Forest.</summary>

- **Concise Answer:** Random Forest trains deep trees **in parallel** on bootstrap samples and averages them to reduce **variance**. GBDT trains shallow trees **sequentially**, where each tree fits the negative gradient (pseudo-residuals) of the previous ensemble's loss to reduce **bias**.
- **Go Deeper:** GBDT typically achieves higher accuracy on structured tabular data, especially with tuned learning rate + early stopping, whereas Random Forest is more robust to label noise and easier to parallelise/tune.
- **Likely Follow-Up:** *Why do GBDTs use shallow trees (depth 3–8) while Random Forests use deep trees?* GBDT needs weak learners with high bias so sequential residuals refine predictions gradually without memorising noise.
- **Common Trap:** Saying GBDT "reweights misclassified samples"—that's AdaBoost; GBDT fits the *gradient of the loss function* (residuals for MSE).
</details>

<details>
<summary>34. [Intermediate] What innovations make XGBoost and LightGBM faster and more accurate than vanilla GBDT?</summary>

- **Concise Answer:** **XGBoost** uses second-order Taylor expansion (gradients + Hessians) for split scoring, explicit L1/L2 leaf regularisation, sparsity-aware default split directions for missing values, and block-based parallel split finding. **LightGBM** adds **histogram binning**, **leaf-wise** (best-first) tree growth instead of level-wise, **GOSS** (gradient-based one-side sampling), and **EFB** (exclusive feature bundling).
- **Go Deeper:** Leaf-wise growth converges faster and achieves lower loss, but can overfit small datasets unless `num_leaves` and `min_child_samples` are constrained.
- **Likely Follow-Up:** *When do you prefer CatBoost over LightGBM?* When the dataset has many high-cardinality categorical columns or small-to-medium $N$ where symmetric trees resist overfitting.
- **Common Trap:** Setting `max_depth` high in LightGBM without also capping `num_leaves` (since $2^{\text{depth}}$ leaves can explode).
</details>

<details>
<summary>35. [Intermediate] Explain Support Vector Machines (SVM): margins, support vectors, and the RBF kernel.</summary>

- **Concise Answer:** SVM finds the hyperplane maximising the geometric margin $\frac{2}{\|w\|}$ between classes, depending only on the boundary-defining **support vectors**. When data is non-linearly separable, the **RBF kernel** $K(x_i, x_j) = \exp(-\gamma \|x_i - x_j\|^2)$ implicitly maps inputs into an infinite-dimensional space to find a linear separator.
- **Go Deeper:** High $\gamma$ creates tight local decision islands around support vectors (high variance); low $\gamma$ produces smooth broad boundaries (high bias).
- **Likely Follow-Up:** *Why is SVM memory/compute-heavy on 1M rows?* Kernel SVM scales $O(N^2)$ to $O(N^3)$ in training time and stores support vectors; use LinearSVC, SGDClassifier, or GBDT for large $N$.
- **Common Trap:** Treating raw SVM decision-function distances as probabilities—SVM requires Platt scaling (`probability=True`) to output calibrated probabilities.
</details>

<details>
<summary>36. [Intermediate] Why does Naive Bayes work surprisingly well on text classification despite its independence assumption?</summary>

- **Concise Answer:** Even though words in a document are correlated (violating conditional independence), classification only requires the *correct class to have the highest posterior* (ranking), not exact probability calibration. Naive Bayes also has very few parameters ($O(V \cdot K)$), avoiding overfitting on high-dimensional sparse TF-IDF/BoW vocabularies.
- **Go Deeper:** Always apply **Laplace (add-$\alpha$) smoothing** so an unseen word in a test document doesn't multiply the entire class likelihood by zero.
- **Likely Follow-Up:** *Multinomial vs. Gaussian Naive Bayes?* Multinomial is for discrete word counts/TF-IDF; Gaussian assumes continuous features follow a normal distribution per class.
- **Common Trap:** Using Naive Bayes outputs as well-calibrated probabilities—they tend to push toward extreme $0$ and $1$ due to double-counting correlated evidence.
</details>

<details>
<summary>37. [Intermediate] What is the difference between Ridge (L2), Lasso (L1), and Elastic Net?</summary>

- **Concise Answer:** Ridge adds $\lambda \sum w_j^2$, shrinking correlated weights smoothly toward zero (never exact zero) and making $X^T X + \lambda I$ invertible. Lasso adds $\lambda \sum |w_j|$, driving irrelevant weights to exact zero for automatic feature selection. Elastic Net combines both ($\lambda_1 \sum |w_j| + \lambda_2 \sum w_j^2$) to get sparsity while grouping correlated features.
- **Go Deeper:** Geometrically, Lasso's L1 constraint ball is a diamond with sharp corners on the axes, so level sets of the MSE ellipse hit corners first (zeroing coordinates).
- **Likely Follow-Up:** *Do you regularise the intercept/bias term $b$?* No—penalising the intercept shifts predictions away from the target mean.
- **Common Trap:** Comparing L1/L2 feature weights without standardising features first.
</details>

<details>
<summary>38. [Intermediate] How do you handle multi-class classification with binary classifiers (OvR vs. OvO)?</summary>

- **Concise Answer:** **One-vs-Rest (OvR)** trains $K$ binary classifiers (class $k$ vs. all others) and picks the highest confidence score—fast at $O(K)$, but each classifier faces severe class imbalance. **One-vs-One (OvO)** trains $\binom{K}{2}$ classifiers for every pair of classes and uses majority voting—better for slow $O(N^2)$ models like Kernel SVM since each pair has smaller $N$, but scales quadratically in $K$.
- **Go Deeper:** Logistic regression, neural networks (Softmax), and Random Forests support native multi-class directly without OvR/OvO.
- **Likely Follow-Up:** *Why does scikit-learn's `SVC` use OvO by default?* Because SVM training is super-linear in $N$, so $\binom{K}{2}$ small problems are faster than $K$ full-dataset problems.
- **Common Trap:** Summing OvR binary probabilities assuming they sum to 1 without normalisation.
</details>

<details>
<summary>39. [Advanced] Why does Gradient Boosting use Shrinkage (learning rate $\eta$) + Subsampling (Stochastic GBDT)?</summary>

- **Concise Answer:** Shrinkage scales each new tree's contribution by $\eta \in (0.01, 0.1)$, forcing the ensemble to take many small corrective steps rather than letting early trees dominate—consistently improving generalisation at the cost of more trees. Subsampling (`subsample < 1.0`, `colsample_bytree < 1.0`) injects randomness like Random Forest, reducing variance and speeding up training.
- **Go Deeper:** Pairing a small $\eta$ with **early stopping** on a validation set automatically finds the optimal number of trees before overfitting begins.
- **Likely Follow-Up:** *What happens if $\eta$ is too large (e.g., 1.0)?* Each tree over-corrects residuals and the ensemble overfits or oscillates.
- **Common Trap:** Tuning `n_estimators` with a fixed high learning rate instead of lowering `learning_rate` and using early stopping.
</details>

<details>
<summary>40. [Advanced] Explain how XGBoost derives its optimal leaf weight and split gain using a second-order Taylor expansion.</summary>

- **Concise Answer:** XGBoost approximates any twice-differentiable loss at step $t$ as $\sum_i [g_i f_t(x_i) + \frac{1}{2} h_i f_t(x_i)^2] + \Omega(f_t)$, where $g_i$ and $h_i$ are the first and second derivatives (gradient and Hessian) of the loss. Solving for the optimal weight of leaf $j$ gives $w_j^* = -\frac{\sum_{i \in I_j} g_i}{\sum_{i \in I_j} h_i + \lambda}$, and split gain measures the reduction in this quadratic objective minus tree-complexity penalty $\gamma$.
- **Go Deeper:** Using $h_i$ acts like Newton's method, automatically adapting step sizes by curvature (e.g., for log-loss, $h_i = p_i(1 - p_i)$).
- **Likely Follow-Up:** *What is `min_child_weight` in XGBoost?* The minimum sum of Hessians $\sum h_i$ required in a leaf; for log-loss, high-confidence points have tiny $h_i$, preventing splits on tiny uncertain groups.
- **Common Trap:** Thinking `min_child_weight` is literally "minimum number of samples"—that's only true for MSE where $h_i = 1$.
</details>

<details>
<summary>41. [Advanced] Compare Linear Discriminant Analysis (LDA) and Logistic Regression.</summary>

- **Concise Answer:** Both produce linear decision boundaries, but LDA is **generative** (assumes each class is Gaussian with a shared covariance matrix $\Sigma$), whereas Logistic Regression is **discriminative** (models $P(Y \mid X)$ directly with no distributional assumption on $X$).
- **Go Deeper:** When the Gaussian + shared-covariance assumptions hold, LDA is more statistically efficient (needs fewer samples); when features are non-Gaussian or skewed/binary, Logistic Regression is more robust.
- **Likely Follow-Up:** *What if each class has its own covariance matrix $\Sigma_k$?* That becomes **QDA (Quadratic Discriminant Analysis)**, yielding a quadratic decision boundary.
- **Common Trap:** Confusing LDA (Linear Discriminant Analysis) with Latent Dirichlet Allocation (topic modelling).
</details>

<details>
<summary>42. [Advanced] How do GBDTs handle custom asymmetric loss functions, and when would you write one?</summary>

- **Concise Answer:** GBDTs only require the first derivative $g_i$ and second derivative $h_i$ of any loss function with respect to raw predictions. You write a custom loss when business costs are asymmetric—for example, **Quantile (Pinball) loss** for demand forecasting (understocking costs 3x more than overstocking) or **Focal loss** for extreme class imbalance.
- **Go Deeper:** For quantile $\tau \in (0, 1)$, Pinball loss penalises under-prediction by $\tau$ and over-prediction by $1 - \tau$, predicting the $\tau$-th conditional quantile.
- **Likely Follow-Up:** *What happens if a custom loss has zero second derivative (like MAE)?* Set $h_i = 1$ (or use Huber/Pseudo-Huber smooth approximation) and update leaf values to the median.
- **Common Trap:** Writing a custom loss in Python without verifying gradient/Hessian signs, causing the model to maximise loss instead of minimising it.
</details>

<details>
<summary>43. [Advanced] Why do tree ensembles still beat Deep Learning on most medium-sized tabular datasets?</summary>

- **Concise Answer:** Tabular data has heterogeneous features, uninformative columns, irregular target functions (sharp thresholds), and lacks spatial/sequential translation invariance. Tree ensembles naturally ignore uninformative features via axis-aligned splits, handle mixed scales/missingness natively, and regularise well on $10^3\text{–}10^6$ rows, whereas MLPs/Transformers struggle with rotationally invariant inductive biases and require heavy tuning.
- **Go Deeper:** Deep learning overtakes trees when tabular rows are paired with **multi-modal inputs** (images, raw text, audio) or massive $N$ with rich temporal/sequential structure.
- **Likely Follow-Up:** *What neural architectures are designed for tabular data?* TabNet, FT-Transformer, and TabPFN (in-context learning for small tabular datasets).
- **Common Trap:** Reaching for a 10-layer MLP on a 50k-row CSV before benchmarking LightGBM/CatBoost.
</details>

<details>
<summary>44. [Advanced] How does Conformal Prediction add distribution-free uncertainty guarantees to any classifier or regressor?</summary>

- **Concise Answer:** Conformal Prediction uses a held-out calibration split to compute nonconformity scores (e.g., $|y_i - \hat{y}_i|$ for regression, or $1 - \hat{p}_{y_i}$ for classification) and takes their $(1-\alpha)$ quantile $\hat{q}$. For a new test point, it outputs a prediction interval $[\hat{y}-\hat{q}, \hat{y}+\hat{q}]$ (or prediction set) guaranteed to contain the true label with probability $\ge 1 - \alpha$ under exchangeability.
- **Go Deeper:** It works as a wrapper around *any* black-box model (XGBoost, NNs) without retraining or parametric Gaussian assumptions.
- **Likely Follow-Up:** *When does the coverage guarantee break?* Under distribution shift (violating exchangeability between calibration and test data).
- **Common Trap:** Confusing conformal prediction intervals (marginal coverage of $Y$) with confidence intervals of the mean $\hat{f}(x)$.
</details>

---

### Topic 4: Unsupervised Learning, Clustering & Recommenders

<details>
<summary>45. [Basic] Walk through Lloyd's algorithm for k-Means and explain why initialisation matters.</summary>

- **Concise Answer:** k-Means initialises $k$ centroids, then alternates between (1) assigning each point to its nearest centroid (Euclidean distance) and (2) updating each centroid to the mean of its assigned points until convergence. Random initialisation can trap k-Means in poor local optima; **k-Means++** spreads initial centroids probabilistically proportional to $D(x)^2$ for better, faster convergence.
- **Go Deeper:** k-Means minimises within-cluster sum of squares (Inertia). Always run multiple restarts (`n_init=10`) and scale features first.
- **Likely Follow-Up:** *What is the time complexity of k-Means?* $O(N \cdot k \cdot D \cdot t)$ where $t$ is the number of iterations.
- **Common Trap:** Using the Elbow method blindly—inertia *always* decreases as $k$ increases up to $k=N$.
</details>

<details>
<summary>46. [Basic] Compare Agglomerative Hierarchical Clustering linkage criteria (Single, Complete, Average, Ward).</summary>

- **Concise Answer:** Single linkage merges by minimum pairwise distance (handles elongated shapes, but suffers from "chaining" noise). Complete linkage uses maximum pairwise distance (compact spherical clusters, sensitive to outliers). Average uses mean distance, and **Ward** merges clusters that minimise the increase in total within-cluster variance (producing balanced, k-Means-like clusters).
- **Go Deeper:** Standard agglomerative clustering costs $O(N^2 \log N)$ to $O(N^3)$ time and $O(N^2)$ memory for the distance matrix, limiting it to $N \lesssim 50\text{k}$.
- **Likely Follow-Up:** *Advantage of hierarchical clustering over k-Means?* Produces a full dendrogram so you don't need to pick $k$ before running.
- **Common Trap:** Running Ward linkage with cosine/Manhattan distance—Ward strictly requires Euclidean distance.
</details>

<details>
<summary>47. [Basic] How does DBSCAN work, and when does it outperform k-Means?</summary>

- **Concise Answer:** DBSCAN groups points that have at least `min_samples` neighbours within radius `eps` (core points), expands clusters through density-reachable neighbours, and marks sparse points as noise (`-1`). It outperforms k-Means when clusters are non-convex (crescents, rings), when $k$ is unknown, or when outliers should be excluded rather than forced into clusters.
- **Go Deeper:** Choose `eps` via a $k$-distance plot (sort distances to the $k$-th nearest neighbour and look for the sharp "knee").
- **Likely Follow-Up:** *What is DBSCAN's biggest weakness?* It cannot handle clusters of widely varying densities with a single global `eps`; **HDBSCAN** solves this by building a density hierarchy.
- **Common Trap:** Running DBSCAN in high dimensions without dimensionality reduction—Euclidean `eps` neighbourhoods become empty or include everything.
</details>

<details>
<summary>48. [Intermediate] Compare k-Means and Gaussian Mixture Models (GMM).</summary>

- **Concise Answer:** k-Means performs **hard** assignment using spherical Euclidean distance (implicitly assuming equal-variance isotropic clusters). GMM performs **soft** probabilistic assignment using Expectation-Maximisation (EM), fitting elliptical clusters with full covariance matrices and estimating cluster probabilities $P(z_i = k \mid x_i)$.
- **Go Deeper:** k-Means is actually the limiting case of GMM as covariance matrices shrink to $\epsilon I$ with $\epsilon \to 0$. Use BIC/AIC to choose $k$ in GMM.
- **Likely Follow-Up:** *What happens in EM if a Gaussian component collapses onto a single data point?* Its variance goes to 0 and likelihood goes to $\infty$; regularise covariance (`reg_covar`) to prevent singularities.
- **Common Trap:** Using Silhouette Score alone for GMM—BIC/AIC better reflects probabilistic likelihood vs. parameter count.
</details>

<details>
<summary>49. [Intermediate] Compare t-SNE and UMAP for visualising high-dimensional data.</summary>

- **Concise Answer:** Both preserve local neighbourhood structure in 2D/3D, but **UMAP** is much faster on large datasets, scales to general dimensionality reduction (not just 2D/3D), and preserves more global cluster-to-cluster structure. **t-SNE** is slower ($O(N \log N)$ with Barnes-Hut) and distorts global distances and cluster sizes.
- **Go Deeper:** Never interpret cluster sizes or distances between far-apart clusters in t-SNE literally; tuning `perplexity` (t-SNE) or `n_neighbors` (UMAP) dramatically changes the plot.
- **Likely Follow-Up:** *Should you run k-Means on top of t-SNE coordinates?* Generally no—t-SNE distorts density and distances; cluster in the original/PCA/autoencoder space and only use t-SNE/UMAP to visualise.
- **Common Trap:** Comparing two t-SNE plots with different perplexities or random seeds as if coordinates are fixed.
</details>

<details>
<summary>50. [Intermediate] How does Isolation Forest detect anomalies?</summary>

- **Concise Answer:** Isolation Forest builds random trees by picking a random feature and a random split value between its min and max. Anomalies are few and different, so they get **isolated near the root** with short average path lengths, whereas normal points require many splits deep in the tree.
- **Go Deeper:** Complexity is $O(N \log N)$ with small subsamples (default 256 per tree), making it fast and memory-light without needing distance matrices.
- **Likely Follow-Up:** *When does Local Outlier Factor (LOF) beat Isolation Forest?* When anomalies are *local* (normal globally, but anomalous relative to a dense nearby cluster).
- **Common Trap:** Expecting Isolation Forest to find anomalies in high-dimensional noisy data where irrelevant features dilute random splits.
</details>

<details>
<summary>51. [Intermediate] Explain Apriori / Association Rules (Support, Confidence, Lift).</summary>

- **Concise Answer:** Association rule mining discovers item co-occurrences $A \Rightarrow B$ in transactional baskets. **Support** is $P(A \cap B)$ (frequency); **Confidence** is $P(B \mid A)$ (conditional probability); **Lift** is $\frac{P(B \mid A)}{P(B)}$ (how much more likely $B$ is given $A$ than by chance; $\text{Lift} > 1$ means positive association).
- **Go Deeper:** High Confidence alone is misleading if $B$ is already bought by 90% of shoppers (e.g., milk); Lift corrects for $B$'s baseline popularity. FP-Growth avoids Apriori's costly candidate generation passes.
- **Likely Follow-Up:** *What is the Apriori property?* Every subset of a frequent itemset must also be frequent, enabling search-space pruning.
- **Common Trap:** Ranking rules solely by Confidence and recommending universally popular items to everyone.
</details>

<details>
<summary>52. [Intermediate] Compare Content-Based Filtering vs. Collaborative Filtering in Recommender Systems.</summary>

- **Concise Answer:** **Content-Based Filtering** recommends items similar to those a user liked based on item metadata (genre, text, embeddings)—solving item cold-start, but risking filter bubbles. **Collaborative Filtering** uses the user–item interaction matrix (e.g., Matrix Factorisation / ALS) to find latent taste patterns across users—discovering serendipitous cross-category items, but failing on cold-start users/items.
- **Go Deeper:** Production systems combine both in a **hybrid two-tower neural network** or feed collaborative embeddings + content features into a GBDT/DNN ranker.
- **Likely Follow-Up:** *How do you handle implicit feedback (clicks, watch time) vs. explicit ratings?* Implicit feedback lacks negative labels; use weighted ALS (Hu et al.) or BPR (Bayesian Personalized Ranking) pairwise loss.
- **Common Trap:** Treating missing entries in a click matrix as "user dislikes item" rather than "unobserved".
</details>

<details>
<summary>53. [Advanced] How does Matrix Factorisation (SVD / ALS) work for recommendations, and why use ALS over SGD?</summary>

- **Concise Answer:** Matrix Factorisation approximates the sparse rating matrix $R \approx U V^T$ where $U \in \mathbb{R}^{m \times k}$ (user embeddings) and $V \in \mathbb{R}^{n \times k}$ (item embeddings). **Alternating Least Squares (ALS)** fixes $U$ and solves a convex ridge problem for $V$, then fixes $V$ and solves for $U$—making it trivially parallelisable across Spark workers and ideal for implicit feedback matrices.
- **Go Deeper:** Unlike classical exact SVD (which requires a dense matrix and fails on missing entries), regularised MF/ALS optimises only over observed entries (or weighted implicit confidence).
- **Likely Follow-Up:** *How do you serve recommendations for 10M items in <20 ms?* Index item vectors $V$ in an ANN index (FAISS/ScaNN) and query with user vector $u_i$ using Maximum Inner Product Search (MIPS).
- **Common Trap:** Imputing missing ratings with `0` and running standard `np.linalg.svd`—that forces the model to predict `0` for unseen items.
</details>

<details>
<summary>54. [Advanced] Why do modern large-scale Recommenders use a Two-Stage (Retrieval + Ranking) architecture?</summary>

- **Concise Answer:** Scoring millions of items with a heavy deep/GBDT ranker per request is impossible within a 50 ms SLA. **Stage 1 (Candidate Generation/Retrieval)** uses fast approximate nearest neighbours (two-tower embeddings + BM25) to narrow millions down to ~500 candidates in <10 ms; **Stage 2 (Ranking)** scores those 500 with rich cross-features and context; an optional **Stage 3 (Re-ranking)** enforces diversity, freshness, and business rules.
- **Go Deeper:** Always monitor **recall@500** at Stage 1—if a great item is missed by retrieval, the ranker can never show it.
- **Likely Follow-Up:** *How do you prevent popularity bias in two-tower retrieval?* Apply in-batch negative sampling with log-Q correction (sampling probability debiasing).
- **Common Trap:** Evaluating the ranker only offline on AUC without checking Stage 1 retrieval recall or position bias.
</details>

<details>
<summary>55. [Advanced] How do you evaluate clustering quality when no ground-truth labels exist?</summary>

- **Concise Answer:** Combine internal geometric metrics—**Silhouette Score** (cohesion vs. separation), **Davies-Bouldin Index** (lower is better), and **Calinski-Harabasz Index**—with **cluster stability** (measuring Adjusted Rand Index across bootstrap subsamples) and **domain/downstream utility** (do clusters have distinct actionable profiles?).
- **Go Deeper:** Note that Silhouette Score favours convex spherical clusters and penalises DBSCAN's non-convex shapes; use **DBCV** (Density-Based Clustering Validation) for density clusters.
- **Likely Follow-Up:** *What if ground-truth labels exist for benchmarking?* Use **Adjusted Rand Index (ARI)** or **Normalized Mutual Information (NMI)**, which are invariant to cluster label permutations.
- **Common Trap:** Picking $k$ purely because Silhouette Score is 0.02 higher without checking if the clusters make business sense.
</details>

<details>
<summary>56. [Advanced] What is Position Bias in Search & Recommendations, and how do you correct it?</summary>

- **Concise Answer:** Users click top-ranked results far more often regardless of true relevance (examination bias). Training a ranker naively on raw clicks reinforces whatever the old ranker showed at position 1. Mitigate via **Inverse Propensity Scoring (IPS)** (weighting clicks by $1 / P(\text{examine at rank } r)$), **Position-as-a-Feature** during training (set to 1 at serving), or small randomised exploration.
- **Go Deeper:** Propensities $P(\text{examine at } r)$ are estimated via swap experiments (randomly swapping pairs of results).
- **Likely Follow-Up:** *What is the downside of IPS?* High variance when propensities are very small; clip weights (SNIPS) to stabilise.
- **Common Trap:** Assuming a model trained on historical clicks learns true user relevance without debiasing rank position.
</details>

---

### Topic 5: Evaluation Metrics, CV Pitfalls & A/B Testing

<details>
<summary>57. [Basic] Why is Accuracy a terrible metric for imbalanced datasets, and what should you use instead?</summary>

- **Concise Answer:** If 99.9% of transactions are legitimate, a trivial model predicting "not fraud" for everything gets 99.9% accuracy while catching zero fraud. Use **Precision, Recall, $F_1$/$F_\beta$, PR-AUC, or Matthews Correlation Coefficient (MCC)** depending on false-positive vs. false-negative costs.
- **Go Deeper:** MCC is especially strong because it yields a high score only if the model performs well on *all four* confusion matrix cells (TP, TN, FP, FN).
- **Likely Follow-Up:** *When is Accuracy actually fine?* Balanced classes with roughly equal cost for FP and FN.
- **Common Trap:** Using Macro-$F_1$ when you care about the rare class without checking per-class $F_1$ (the majority class can mask poor minority $F_1$ in Weighted-$F_1$).
</details>

<details>
<summary>58. [Basic] Contrast ROC-AUC and PR-AUC.</summary>

- **Concise Answer:** **ROC-AUC** plots TPR against FPR across all thresholds and is invariant to class balance, which can look optimistically high (e.g., 0.95) on rare-positive datasets because TN is huge. **PR-AUC** plots Precision against Recall, ignores TN, and directly exposes false-positive bloat on imbalanced problems (0.1%–5% positives).
- **Go Deeper:** A random classifier gets ROC-AUC = 0.50 regardless of imbalance, whereas a random classifier's PR-AUC equals the positive base rate $P(Y=1)$.
- **Likely Follow-Up:** *Does ROC-AUC care about probability calibration?* No—ROC-AUC is purely rank-based; multiplying all probabilities by 0.1 leaves ROC-AUC unchanged.
- **Common Trap:** Reporting ROC-AUC = 0.98 on a 0.1% fraud dataset and assuming Precision at 80% Recall is high.
</details>

<details>
<summary>59. [Basic] Compare MSE, RMSE, MAE, and $R^2$ for regression.</summary>

- **Concise Answer:** **MSE** squares errors (penalising large outliers heavily); **RMSE** takes $\sqrt{\text{MSE}}$ to restore target units; **MAE** averages $|y - \hat{y}|$ (robust to outliers, predicts conditional median). **$R^2$** measures the fraction of target variance explained relative to predicting the mean $\bar{y}$.
- **Go Deeper:** $R^2$ can be **negative** on a test set if your model performs worse than simply predicting the constant mean. Adding useless features always increases training $R^2$; use **Adjusted $R^2$** for linear models.
- **Likely Follow-Up:** *Why not use MAE everywhere if it's outlier-robust?* MAE's gradient is constant ($\pm 1$) and undefined at 0; Huber loss combines quadratic smoothness near 0 with linear robustness in tails.
- **Common Trap:** Using MAPE when true targets $y_i$ can be zero or near zero (division by zero explodes MAPE).
</details>

<details>
<summary>60. [Intermediate] How do you choose the optimal classification threshold instead of defaulting to 0.5?</summary>

- **Concise Answer:** The 0.5 threshold assumes equal FP/FN costs and balanced priors. In practice, sweep thresholds on a validation set to maximise a business expected-value function ($\text{benefit}\cdot\text{TP} - \text{cost}_{\text{FP}}\cdot\text{FP} - \text{cost}_{\text{FN}}\cdot\text{FN}$), maximise $F_\beta$, or hit a hard operational constraint (e.g., Precision $\ge 90\%$ for auto-blocking, or Recall $\ge 95\%$ for cancer screening).
- **Go Deeper:** Threshold tuning is a post-processing step; never tune the threshold on the test set!
- **Likely Follow-Up:** *What is the Bayes-optimal threshold given cost matrix $(C_{\text{FP}}, C_{\text{FN}})$?* Predict positive when $P(Y=1 \mid x) \ge \frac{C_{\text{FP}}}{C_{\text{FP}} + C_{\text{FN}}}$.
- **Common Trap:** Changing the decision threshold when the underlying probabilities are uncalibrated without checking calibration first.
</details>

<details>
<summary>61. [Intermediate] What is Probability Calibration, and how do you measure and fix it?</summary>

- **Concise Answer:** A model is calibrated if among predictions with score $0.7$, roughly 70% are truly positive. Measure calibration using a **Reliability Diagram**, **Brier Score** ($\frac{1}{N}\sum (p_i - y_i)^2$), or **Expected Calibration Error (ECE)**. Fix uncalibrated models (like SVMs, Naive Bayes, or deep nets) using **Platt Scaling** (logistic fit) or **Isotonic Regression** on a held-out calibration split.
- **Go Deeper:** Logistic regression is naturally well-calibrated; Random Forests and SVMs tend to push probabilities away from 0 and 1 (sigmoid-shaped distortion).
- **Likely Follow-Up:** *Platt Scaling vs. Isotonic Regression?* Platt Scaling has 2 parameters (works for small $N$, assumes sigmoid distortion); Isotonic Regression is non-parametric (more flexible, needs $N \gtrsim 1000$ to avoid overfitting).
- **Common Trap:** Fitting calibration on the training set instead of a separate calibration split.
</details>

<details>
<summary>62. [Intermediate] Explain NDCG@k and MRR for ranking and search.</summary>

- **Concise Answer:** **MRR (Mean Reciprocal Rank)** averages $1 / \text{rank}_1$ of the *first* relevant item—ideal when only one right answer matters (e.g., QA or navigational search). **NDCG@k (Normalized Discounted Cumulative Gain)** handles **graded relevance** (0, 1, 2, 3), discounts lower positions by $\log_2(i+1)$, and normalises by the ideal ordering IDCG@k—standard for e-commerce and web search.
- **Go Deeper:** Recall@k measures whether relevant items appear in top-$k$ regardless of order, whereas NDCG@k rewards putting the most relevant items at rank 1 and 2.
- **Likely Follow-Up:** *What happens to NDCG@k if a query has zero relevant items?* IDCG@k = 0; define NDCG = 0 (or exclude empty queries) consistently.
- **Common Trap:** Using binary classification Accuracy or ROC-AUC to evaluate a top-10 search ranker.
</details>

<details>
<summary>63. [Intermediate] Explain A/B Testing for ML models: p-value, statistical power, and MDE.</summary>

- **Concise Answer:** An A/B test randomly splits live traffic into Control (v1) and Treatment (v2) to measure causal lift on business KPIs. Before launching, compute required sample size using significance level $\alpha$ (false positive rate, e.g., 0.05), **statistical power** $1-\beta$ (true positive rate, e.g., 0.80), baseline variance, and **Minimum Detectable Effect (MDE)**.
- **Go Deeper:** Required sample size scales roughly as $n \propto \frac{\sigma^2}{\text{MDE}^2}$—halving the MDE requires **4x** the traffic!
- **Likely Follow-Up:** *What is peeking, and why is it bad?* Checking $p$-values daily and stopping as soon as $p < 0.05$ inflates the false-positive rate far above 5%; use fixed horizons or sequential testing (e.g., always-valid $p$-values).
- **Common Trap:** Stopping an A/B test after 2 days because "v2 is +15% ahead"—novelty effects and day-of-week seasonality haven't stabilised.
</details>

<details>
<summary>64. [Intermediate] What is Sample Ratio Mismatch (SRM) in an A/B test, and why must you halt if it occurs?</summary>

- **Concise Answer:** SRM occurs when the observed traffic split (e.g., 51.2% vs. 48.8%) deviates significantly (Chi-square $p < 0.001$) from the configured 50/50 split. It signals a broken randomisation pipeline, bot filtering asymmetry, or differential crash/latency drop-off—invalidating all test results until fixed.
- **Go Deeper:** SRM is the #1 automated sanity check in mature experimentation platforms; even a 1% mismatch can completely flip conversion metrics.
- **Likely Follow-Up:** *What can cause SRM in an ML rollout?* If the new model times out for heavy-cart users, their browser retries or drops off, skewing logged exposures.
- **Common Trap:** Ignoring a 52/48 split and celebrating a +2% lift that is actually caused by selection bias.
</details>

<details>
<summary>65. [Intermediate] What is Network Interference (SUTVA violation) in A/B testing, and how do you handle it?</summary>

- **Concise Answer:** Standard A/B tests assume **SUTVA** (one user's treatment doesn't affect another user). In social networks, ridesharing, or marketplaces, treating half the riders steals drivers from control riders (**cannibalisation**), biasing the lift estimate. Solve this via **Cluster Randomisation** (by city/graph community) or **Switchback Experiments** (alternating treatment/control by time windows).
- **Go Deeper:** Marketplace experiments often alternate 30-minute time blocks in a city (switchback) to measure true equilibrium supply/demand effects.
- **Likely Follow-Up:** *What is the trade-off of cluster randomisation?* Fewer independent units (cities instead of users) means much lower statistical power.
- **Common Trap:** User-level randomisation for a surge-pricing or feed-ranking algorithm in a shared marketplace.
</details>

<details>
<summary>66. [Intermediate] Explain Simpson's Paradox with an ML evaluation example.</summary>

- **Concise Answer:** Simpson's Paradox occurs when Model A beats Model B in *every* individual subgroup (e.g., Desktop and Mobile separately), yet Model B appears to beat Model A in the aggregated dataset because of uneven subgroup proportions (a confounding variable).
- **Go Deeper:** Always inspect **sliced evaluation** across key segments (device, geography, user tenure, class) rather than trusting a single global average.
- **Likely Follow-Up:** *How do you fix it in an A/B test?* Stratified randomisation or CUPED/regression adjustment for pre-experiment covariates.
- **Common Trap:** Reporting a global accuracy gain when the model actually regressed on every single user segment.
</details>

<details>
<summary>67. [Advanced] What is CUPED, and how does it speed up A/B tests?</summary>

- **Concise Answer:** **CUPED (Controlled-experiment Using Pre-Experiment Data)** reduces metric variance by subtracting a correlated pre-experiment covariate $X_i$ (e.g., each user's spend in the 2 weeks *before* the test): $Y_i^{\text{adj}} = Y_i - \theta(X_i - \bar{X})$, where $\theta = \frac{\text{Cov}(Y, X)}{\text{Var}(X)}$. Lower variance directly shrinks required sample size and test duration by 20–50%.
- **Go Deeper:** Because $X_i$ is measured *before* randomisation, $\mathbb{E}[X_i]$ is identical across control and treatment, so CUPED remains completely unbiased.
- **Likely Follow-Up:** *Can you use ML predictions as the CUPED covariate?* Yes—using a pre-experiment ML forecast $\hat{Y}_i$ as $X_i$ maximises correlation and variance reduction.
- **Common Trap:** Using a *post*-treatment variable as the covariate—that introduces bias!
</details>

<details>
<summary>68. [Advanced] Explain the Multiple Comparisons Problem in ML evaluation and A/B testing.</summary>

- **Concise Answer:** Testing 20 metrics or 20 subgroups simultaneously at $\alpha = 0.05$ gives a $1 - 0.95^{20} \approx 64\%$ chance of at least one false positive purely by luck. Control this using **Bonferroni correction** ($\alpha / m$, conservative) or **Benjamini–Hochberg (FDR)** (controls expected proportion of false discoveries).
- **Go Deeper:** Best practice in A/B tests: pre-register 1–2 primary OEC (Overall Evaluation Criterion) metrics and treat secondary slices as exploratory guardrails.
- **Likely Follow-Up:** *Bonferroni vs. Benjamini–Hochberg?* Bonferroni controls Family-Wise Error Rate (very strict, loses power); BH controls False Discovery Rate (much higher power for exploratory analysis).
- **Common Trap:** Fishing through 50 user segments until one shows $p = 0.03$ and shipping the model based on it.
</details>

<details>
<summary>69. [Advanced] How do you evaluate a model offline when you only have logged data from an old policy (Off-Policy Evaluation)?</summary>

- **Concise Answer:** Logged clicks/rewards are biased toward actions the old policy $\pi_0$ took. Use **Inverse Propensity Scoring (IPS)**—weighting each logged reward $r_i$ by $\frac{\pi_{\text{new}}(a_i \mid x_i)}{\pi_0(a_i \mid x_i)}$—or **Doubly Robust (DR)** estimation, which combines IPS with a reward model $\hat{r}(x, a)$ so the estimate is unbiased if *either* the propensity model or the reward model is accurate.
- **Go Deeper:** Requires logging the old policy's action probabilities $\pi_0(a \mid x)$ at serving time and ensuring $\pi_0$ had non-zero exploration support everywhere $\pi_{\text{new}}$ acts.
- **Likely Follow-Up:** *What if $\pi_0$ was deterministic?* IPS fails (division by zero on unchosen actions); you must fall back to the Direct Method (reward model) or collect exploratory data.
- **Common Trap:** Evaluating a new contextual bandit policy on historical logs without propensity weighting.
</details>

<details>
<summary>70. [Advanced] Why can offline metric improvements (e.g., +3% AUC) fail to translate into online A/B test gains?</summary>

- **Concise Answer:** Common causes include: (1) **metric mismatch** (AUC measures ranking, whereas business cares about revenue or long-term retention), (2) **latency regression** (a heavier model slows page load, hurting conversion), (3) **training-serving skew or feedback loops**, and (4) **offline data leakage**.
- **Go Deeper:** High-performing ML teams align offline proxy metrics closely with online OEC (e.g., revenue-weighted NDCG) and enforce latency budgets during offline selection.
- **Likely Follow-Up:** *What if offline AUC is +5% and online latency is identical, yet CTR drops?* Check for popularity/clickbait bias or calibration shifts distorting downstream ranking thresholds.
- **Common Trap:** Treating offline test-set AUC as the final proof of business impact.
</details>

---

### Topic 6: Optimisation, Loss Functions & Regularisation

<details>
<summary>71. [Basic] Compare Batch GD, Stochastic GD (SGD), and Mini-Batch GD.</summary>

- **Concise Answer:** Batch GD computes exact gradients over all $N$ samples per step (smooth, $O(N)$ per update, slow on large data). SGD updates on 1 sample per step (fast, noisy updates that can escape shallow local minima, hard to vectorise). Mini-Batch GD (e.g., batch size 32–512) balances noisy exploration with GPU vectorisation.
- **Go Deeper:** Larger batches reduce gradient variance and improve hardware utilisation, but often require scaling up the learning rate (linear scaling rule) and adding warmup to avoid sharp minima.
- **Likely Follow-Up:** *What if a batch doesn't fit in GPU VRAM?* Use **Gradient Accumulation**—sum gradients over $k$ micro-batches before calling `optimizer.step()`.
- **Common Trap:** Confusing epochs with iterations/steps (1 epoch = $\lceil N / \text{batch\_size} \rceil$ steps).
</details>

<details>
<summary>72. [Basic] Why is Huber Loss preferred over MSE and MAE in noisy regression?</summary>

- **Concise Answer:** Huber loss behaves quadratically ($\frac{1}{2}e^2$) for small errors $|e| \le \delta$ (smooth, differentiable at 0, fast convergence) and linearly ($\delta(|e| - \frac{1}{2}\delta)$) for large errors $|e| > \delta$ (bounded gradient $\pm\delta$, robust to outliers).
- **Go Deeper:** In PyTorch, `SmoothL1Loss` is a closely related variant widely used in object detection bounding-box regression.
- **Likely Follow-Up:** *How do you tune $\delta$?* Set $\delta$ near the boundary between normal residual noise and true outliers (e.g., 90th percentile of validation errors).
- **Common Trap:** Using MSE on datasets with extreme sensor glitches, causing gradients to explode.
</details>

<details>
<summary>73. [Basic] Explain Focal Loss and when it is used.</summary>

- **Concise Answer:** Focal Loss multiplies Cross-Entropy by $(1 - p_t)^\gamma$, down-weighting easy, well-classified examples ($p_t \to 1$) so training focuses on hard, misclassified minority examples. Originally introduced for dense object detection (RetinaNet) where background boxes outnumber objects 1000:1.
- **Go Deeper:** Setting $\gamma = 0$ recovers standard Cross-Entropy; $\gamma = 2$ is the classic default.
- **Likely Follow-Up:** *Does Focal Loss preserve probability calibration?* No—it shifts predicted probabilities away from true priors; recalibrate if needed.
- **Common Trap:** Using Focal Loss on balanced datasets where it unnecessarily ignores confident samples.
</details>

<details>
<summary>74. [Intermediate] How do Momentum, RMSProp, and Adam work?</summary>

- **Concise Answer:** **Momentum** maintains an exponential moving average (EMA) of past gradients $v_t = \beta v_{t-1} + g_t$ to accelerate through flat valleys and damp oscillations. **RMSProp** divides the learning rate by an EMA of squared gradients $\sqrt{s_t + \epsilon}$ to adapt step sizes per parameter. **Adam** combines both (first moment $m_t$ + second moment $v_t$) with bias correction for early steps.
- **Go Deeper:** Adam's bias correction $\hat{m}_t = \frac{m_t}{1 - \beta_1^t}$ prevents moments initialised at $0$ from staying artificially tiny during the first few iterations.
- **Likely Follow-Up:** *Why do some vision papers still use SGD + Momentum over Adam?* SGD + Momentum often generalises slightly better on CNNs with tuned cosine schedules, while Adam/AdamW dominates Transformers and NLP.
- **Common Trap:** Assuming Adam never needs a learning rate schedule—decaying LR still boosts Adam's final accuracy.
</details>

<details>
<summary>75. [Intermediate] Explain the difference between Adam and AdamW.</summary>

- **Concise Answer:** In standard Adam, adding L2 regularisation to the loss scales the penalty by Adam's adaptive denominator $\sqrt{\hat{v}_t}$, weakening weight decay on parameters with large historical gradients. **AdamW** decouples weight decay from the gradient update, applying $-\lambda \eta \theta_t$ directly to weights—improving generalisation and making `weight_decay` independent of `lr` scaling.
- **Go Deeper:** AdamW is the standard optimiser for virtually all modern Transformers (GPT, BERT, ViT).
- **Likely Follow-Up:** *Should weight decay be applied to bias and LayerNorm parameters?* No—standard practice excludes 1D bias and normalisation scale/shift parameters from weight decay.
- **Common Trap:** Using `torch.optim.Adam(..., weight_decay=0.01)` thinking it implements decoupled weight decay.
</details>

<details>
<summary>76. [Intermediate] Why do Transformers need Learning Rate Warmup followed by Cosine Annealing?</summary>

- **Concise Answer:** At step 0, Adam's second-moment estimate $v_t$ is noisy and attention weights can have large gradient variance in deep layers; starting with a full learning rate causes divergence. **Linear warmup** ramps LR from $0 \to \eta_{\max}$ over the first 1–5% of steps, and **Cosine Annealing** smoothly decays LR toward $\eta_{\min}$ so the model settles into wide, flat minima.
- **Go Deeper:** For LLM pre-training, **WSD (Warmup-Stable-Decay)** is also popular because it allows continuing training from a stable checkpoint before decaying.
- **Likely Follow-Up:** *What is the 1cycle policy?* Warmup to max LR then cosine decay below initial LR in a single cycle, acting as regularisation ("super-convergence").
- **Common Trap:** Dropping LR to 0 too early before the model has learned coarse representations.
</details>

<details>
<summary>77. [Intermediate] Contrast Convex vs. Non-Convex optimisation in ML.</summary>

- **Concise Answer:** In convex problems (Linear/Ridge/Lasso Regression, Logistic Regression, linear SVM), any local minimum is a global minimum, so optimisation is deterministic and independent of weight initialisation. Neural networks have non-convex loss landscapes with saddle points and many local minima, making initialisation, momentum, and LR schedules critical.
- **Go Deeper:** In high-dimensional deep networks, true poor local minima are rare—most critical points are **saddle points** where some eigenvalues of the Hessian are positive and others negative; SGD noise helps escape saddle points.
- **Likely Follow-Up:** *Why do different random seeds in deep learning still achieve similar test loss?* Over-parameterised networks have many symmetric, nearly equivalent flat basins connected by low-loss paths (mode connectivity).
- **Common Trap:** Thinking non-convexity means neural networks get stuck in terrible high-loss local minima.
</details>

<details>
<summary>78. [Intermediate] What is Label Smoothing, and why is it used in classification and LLMs?</summary>

- **Concise Answer:** Label smoothing replaces hard one-hot targets $(0, 1)$ with soft targets $(\frac{\epsilon}{K}, 1 - \epsilon + \frac{\epsilon}{K})$ (e.g., $\epsilon = 0.1$). This prevents logits from growing toward $\pm\infty$ to match exact $0/1$ targets, reducing overconfidence and acting as a regulariser.
- **Go Deeper:** It improves calibration on noisy datasets, though if overdone it can slightly hurt knowledge distillation from a teacher model.
- **Likely Follow-Up:** *What happens to Cross-Entropy loss at the optimum with label smoothing?* It no longer goes to 0; its minimum equals the entropy of the smoothed target distribution.
- **Common Trap:** Using label smoothing when you specifically need sharp, unsmoothed log-probabilities for downstream distillation without adjusting temperature.
</details>

<details>
<summary>79. [Advanced] Why does L1 regularisation produce sparse weights while L2 does not?</summary>

- **Concise Answer:** The gradient of L2 ($\lambda w_j$) shrinks linearly toward 0 as $w_j \to 0$, so updates become tiny and never hit exact zero. The subgradient of L1 ($\lambda \cdot \text{sign}(w_j)$) has constant magnitude $\lambda$ all the way to $w_j = 0$, pushing small weights across zero where the loss gradient is smaller than $\lambda$.
- **Go Deeper:** Geometrically, the L1 constraint region is a diamond/cross-polytope with sharp vertices on the coordinate axes; elliptical loss contours are far more likely to intersect a vertex (zeroing other coordinates) than on a smooth L2 circle.
- **Likely Follow-Up:** *How do you optimise L1 without gradient oscillation at 0?* Coordinate descent (used in `sklearn.linear_model.Lasso`) or Proximal Gradient Descent (soft-thresholding operator).
- **Common Trap:** Trying to differentiate $|w|$ with standard calculus at $w=0$ without using subgradients or proximal operators.
</details>

<details>
<summary>80. [Advanced] What is Gradient Clipping, and when is it essential?</summary>

- **Concise Answer:** Gradient clipping caps gradient norms (`clip_grad_norm_(params, max_norm)`) whenever $\|g\|_2 > \tau$, rescaling $g \leftarrow \frac{\tau}{\|g\|_2} g$ while preserving gradient direction. It is essential in RNNs/LSTMs (steep "cliff" regions in recurrent unrolling) and LLM pre-training to prevent occasional bad batches from causing NaN loss spikes.
- **Go Deeper:** Prefer **clip-by-global-norm** over element-wise value clipping (`clip_grad_value`), because global norm clipping preserves the true direction of the gradient vector.
- **Likely Follow-Up:** *Does gradient clipping fix vanishing gradients?* No—it only prevents exploding gradients; use residual connections, LayerNorm, or gating for vanishing gradients.
- **Common Trap:** Setting `max_norm` too small so every normal step gets clipped, slowing convergence.
</details>

<details>
<summary>81. [Advanced] What is Sharpness-Aware Minimization (SAM) or flat minima intuition?</summary>

- **Concise Answer:** Wide, flat minima in the loss landscape generalise better than sharp, narrow minima because slight shifts between train and test loss surfaces cause huge test-loss jumps in sharp basins. SAM explicitly minimises the worst-case loss in an $\epsilon$-neighbourhood around weights: $\min_w \max_{\|\epsilon\| \le \rho} L(w + \epsilon)$.
- **Go Deeper:** Requires two forward-backward passes per step (one to find the adversarial perturbation $\epsilon^*$, one to update $w$), doubling compute cost for improved generalisation.
- **Likely Follow-Up:** *What cheaper techniques also bias toward flat minima?* Larger learning rates, smaller batch sizes, Stochastic Weight Averaging (SWA), and Cosine Annealing.
- **Common Trap:** Assuming any zero-training-loss point generalises equally well.
</details>

<details>
<summary>82. [Advanced] Why do Second-Order methods (Newton's method, L-BFGS) rarely scale to deep neural networks?</summary>

- **Concise Answer:** Newton's method computes and inverts the $P \times P$ Hessian matrix $H^{-1} g$, which takes $O(P^2)$ memory and $O(P^3)$ time—impossible when $P = 10^8\text{–}10^{11}$ parameters. Even L-BFGS struggles with noisy mini-batch gradients. Thus deep learning uses first-order adaptive methods (AdamW) or cheap diagonal/Kronecker approximations (Shampoo/Muon).
- **Go Deeper:** L-BFGS *does* shine on convex full-batch problems like Logistic Regression or small-to-medium scientific ML (PINNs).
- **Likely Follow-Up:** *How does Adam approximate second-order information?* Its EMA of squared gradients $v_t$ approximates the diagonal of the empirical Fisher Information Matrix.
- **Common Trap:** Calling Adam a full second-order optimiser—it only tracks diagonal gradient variances, ignoring off-diagonal parameter curvature.
</details>

---

### Topic 7: Deep Learning, CNNs, RNNs & Transformers

<details>
<summary>83. [Basic] Why can't a single-layer Perceptron solve XOR, and how does an MLP solve it?</summary>

- **Concise Answer:** A single Perceptron computes a linear threshold $\sigma(w^T x + b)$, which can only separate linearly separable classes; XOR is not linearly separable in 2D. Adding a hidden layer with a non-linear activation (e.g., ReLU) warps the input space into a new representation where XOR becomes linearly separable.
- **Go Deeper:** By the Universal Approximation Theorem, a feedforward network with a single sufficiently wide hidden layer and non-polynomial activation can approximate any continuous function on a compact domain.
- **Likely Follow-Up:** *What happens if you stack 10 hidden layers with linear activations?* It collapses into a single linear matrix multiplication $W_{\text{eff}} x + b_{\text{eff}}$—no better than a 1-layer Perceptron.
- **Common Trap:** Thinking Universal Approximation guarantees gradient descent will *find* the weights with finite data—it is an existence theorem, not a learnability guarantee.
</details>

<details>
<summary>84. [Basic] Compare Sigmoid, Tanh, ReLU, LeakyReLU, and GELU activations.</summary>

- **Concise Answer:** **Sigmoid** squashes to $(0, 1)$ (used for binary output probabilities, suffers vanishing gradients in hidden layers). **Tanh** is zero-centred $(-1, 1)$ (better than sigmoid in RNNs, still saturates). **ReLU** ($\max(0, x)$) avoids positive saturation and is fast, but can suffer Dead ReLUs. **LeakyReLU** keeps a small slope ($0.01x$) for $x < 0$, and **GELU** ($x \Phi(x)$) provides a smooth probabilistic gate used in Transformers.
- **Go Deeper:** Zero-centred activations prevent "zig-zagging" weight updates where all gradients for a layer's weights have the same sign.
- **Likely Follow-Up:** *Why use Softmax at the multi-class output?* It normalises $K$ logits into a valid probability distribution summing to 1 while amplifying the largest logit smoothly.
- **Common Trap:** Putting ReLU on the final output layer of a regression model that can predict negative values.
</details>

<details>
<summary>85. [Basic] Explain Backpropagation in three sentences.</summary>

- **Concise Answer:** Backpropagation computes the exact gradient of the loss with respect to every weight in a neural network by applying the **chain rule** of calculus recursively from the output layer back to the input layer. During the forward pass, intermediate activations are cached; during the backward pass, upstream gradients are multiplied by local derivatives and accumulated.
- **Go Deeper:** Its computational cost is roughly 2x the forward pass, regardless of parameter count—reverse-mode automatic differentiation is efficient whenever outputs (scalar loss) are far fewer than inputs (millions of weights).
- **Likely Follow-Up:** *Why do gradients vanish in very deep networks without skip connections?* Multiplying many local derivatives $< 1$ (e.g., sigmoid max derivative $0.25$) shrinks the gradient exponentially with depth.
- **Common Trap:** Calling backpropagation an "optimiser"—backprop only *computes* gradients; SGD/Adam *updates* the weights.
</details>

<details>
<summary>86. [Intermediate] How do Residual (Skip) Connections in ResNets solve vanishing gradients and degradation?</summary>

- **Concise Answer:** A residual block computes $y = F(x) + x$ instead of $F(x)$. During backpropagation, $\frac{\partial \mathcal{L}}{\partial x} = \frac{\partial \mathcal{L}}{\partial y} \left(\frac{\partial F}{\partial x} + I\right)$—the identity term $+I$ creates an unimpeded gradient highway directly to earlier layers, and makes it trivial for redundant layers to learn the identity mapping ($F(x) \to 0$).
- **Go Deeper:** Before ResNets, adding more layers beyond ~20 actually *increased* training error (the degradation problem) due to optimisation difficulty, not overfitting.
- **Likely Follow-Up:** *What if $x$ and $F(x)$ have different channel dimensions?* Use a $1\times 1$ convolution projection $W_s x$ on the skip branch.
- **Common Trap:** Thinking skip connections only pass activations forward—their biggest impact is the additive $+I$ gradient highway backward.
</details>

<details>
<summary>87. [Intermediate] Compare BatchNorm and LayerNorm (including inference behaviour).</summary>

- **Concise Answer:** **BatchNorm** normalises each feature channel across the **batch** (and spatial dims) and uses running mean/variance estimates at inference time—ideal for CNNs with large batches, but fails for tiny batches or variable-length sequences. **LayerNorm** normalises across all **features** independently per sample, behaving identically at train and inference time—making it the standard for Transformers.
- **Go Deeper:** Both include learnable scale $\gamma$ and shift $\beta$ parameters so the network can undo normalisation if needed. **RMSNorm** simplifies LayerNorm by skipping mean-centring (used in Llama/modern LLMs).
- **Likely Follow-Up:** *What happens if you forget `model.eval()` during PyTorch inference with BatchNorm?* BatchNorm normalises using single-sample test batch statistics (or crashes on batch size 1) instead of running averages!
- **Common Trap:** Using BatchNorm in a distributed multi-GPU Transformer with micro-batch size 2 per GPU.
</details>

<details>
<summary>88. [Intermediate] How does Dropout work at training vs. inference time (Inverted Dropout)?</summary>

- **Concise Answer:** During training, Dropout randomly zeroes each activation with probability $p$ and scales remaining activations by $\frac{1}{1-p}$ (**Inverted Dropout**) so expected activation magnitude stays unchanged. At inference (`model.eval()`), Dropout is disabled completely with no extra scaling needed.
- **Go Deeper:** Dropout prevents co-adaptation of neurons and acts like training an exponential ensemble of sub-networks sharing weights.
- **Likely Follow-Up:** *Why is Dropout less common in modern CNNs and large LLMs?* BatchNorm/weight decay/data augmentation regularise CNNs, and massive pre-training datasets rarely overfit in a single epoch for LLMs.
- **Common Trap:** Leaving Dropout active during evaluation, making test predictions stochastic and under-performing.
</details>

<details>
<summary>89. [Intermediate] Explain Weight Initialisation (Xavier/Glorot vs. Kaiming/He) and why all-zero init fails.</summary>

- **Concise Answer:** Initialising all weights to `0` causes **symmetry breaking failure**: every neuron in a layer computes the exact same output and receives the exact same gradient forever. **Xavier/Glorot** ($\text{Var} = \frac{2}{n_{\text{in}} + n_{\text{out}}}$) preserves variance for linear/tanh activations; **Kaiming/He** ($\text{Var} = \frac{2}{n_{\text{in}}}$) accounts for ReLU zeroing half the activations.
- **Go Deeper:** Biases *can* be safely initialised to `0` because asymmetric random weights already break neuron symmetry.
- **Likely Follow-Up:** *What happens if initial weights are too large?* Activations explode or saturate sigmoid/tanh immediately, killing gradients.
- **Common Trap:** Using Xavier initialisation with deep ReLU networks, causing activation variance to halve at every layer.
</details>

<details>
<summary>90. [Intermediate] Explain how Convolutions work in CNNs (receptive field, stride, padding, $1\times 1$ convs).</summary>

- **Concise Answer:** A 2D convolution slides a small learnable kernel (e.g., $3\times 3$) across spatial dimensions, sharing weights across locations for translation equivariance and drastically fewer parameters than an MLP. **Stride** controls downsampling step size, **padding** preserves spatial dimensions at borders, and **$1\times 1$ convolutions** mix/compress channels cheaply across depth.
- **Go Deeper:** Stacking two $3\times 3$ convs achieves the same $5\times 5$ **receptive field** with fewer parameters ($18$ vs. $25$) and an extra non-linearity. Depthwise Separable Convs (MobileNet) split spatial and channel mixing for mobile speed.
- **Likely Follow-Up:** *Output spatial size formula?* $\lfloor \frac{W - K + 2P}{S} \rfloor + 1$.
- **Common Trap:** Thinking a $3\times 3$ conv over a 64-channel feature map has only $9$ parameters—it has $3 \times 3 \times 64$ weights per output filter!
</details>

<details>
<summary>91. [Intermediate] How does an LSTM solve the vanishing gradient problem of vanilla RNNs?</summary>

- **Concise Answer:** A vanilla RNN repeatedly multiplies hidden states by $W_{hh}$ at every step, causing gradients to decay or explode exponentially over long sequences. An **LSTM** introduces a separate **cell state** $C_t$ updated additively via **Forget ($f_t$), Input ($i_t$), and Output ($o_t$) gates**: $C_t = f_t \odot C_{t-1} + i_t \odot \tilde{C}_t$, allowing gradients to flow unchanged when $f_t \approx 1$.
- **Go Deeper:** **GRU** simplifies LSTM by merging cell and hidden states with just Update and Reset gates (fewer parameters, similar performance).
- **Likely Follow-Up:** *Why did Transformers still replace LSTMs?* RNNs/LSTMs process tokens sequentially ($O(T)$ sequential steps, preventing parallel training across sequence length) and still struggle over thousands of tokens.
- **Common Trap:** Claiming LSTMs have zero vanishing gradient—if $f_t$ stays near $0$, gradients still vanish; it simply gives the network a learnable way to preserve them.
</details>

<details>
<summary>92. [Intermediate] Walk through Scaled Dot-Product Attention and explain why we divide by $\sqrt{d_k}$.</summary>

- **Concise Answer:** Given Queries $Q$, Keys $K$, and Values $V$, attention computes $\text{Attention}(Q, K, V) = \text{softmax}\left(\frac{Q K^T}{\sqrt{d_k}}\right) V$. Dividing by $\sqrt{d_k}$ is critical because if $q$ and $k$ have unit variance, their dot product has variance $d_k$; without scaling, large $d_k$ pushes dot products into softmax's flat saturation tails where gradients vanish.
- **Go Deeper:** **Multi-Head Attention** runs $h$ parallel attention heads on projected subspaces ($d_k = d_{\text{model}} / h$) so the model can simultaneously attend to syntax, coreference, and semantics.
- **Likely Follow-Up:** *What is the time and memory complexity of standard self-attention?* $O(N^2 d)$ time and $O(N^2)$ memory in sequence length $N$.
- **Common Trap:** Thinking Self-Attention has no learnable weights—$W_Q, W_K, W_V, W_O$ are all learned projection matrices!
</details>

<details>
<summary>93. [Intermediate] Compare Sinusoidal, Learned, and Rotary Positional Embeddings (RoPE).</summary>

- **Concise Answer:** Self-attention is permutation-equivariant, so Transformers inject token order via positional encodings. Absolute **learned** embeddings (GPT-2/BERT) are capped at max training context length; **sinusoidal** encodings use fixed frequencies; **RoPE** rotates $Q$ and $K$ vectors by position-dependent angles so their dot product depends purely on **relative distance** $(m - n)$, enabling better length generalisation.
- **Go Deeper:** RoPE is the standard in modern open-weights LLMs (Llama, Mistral, Qwen) and supports context-length extension via frequency scaling (YaRN / NTK-aware scaling).
- **Likely Follow-Up:** *Where is RoPE applied compared to absolute positional embeddings?* Applied directly to $Q$ and $K$ inside every attention layer, rather than added once to token embeddings at the input.
- **Common Trap:** Assuming a Transformer with causal masking doesn't need positional embeddings (causal masking leaks some position via attention count, but still fails on exact order).
</details>

<details>
<summary>94. [Advanced] Explain KV-Caching in autoregressive LLM inference and its memory trade-off.</summary>

- **Concise Answer:** During autoregressive generation, computing attention for token $t$ only needs the new query $q_t$ against all past keys $K_{1:t}$ and values $V_{1:t}$. **KV-Caching** stores past $K$ and $V$ tensors in GPU VRAM so each new token takes $O(N)$ instead of $O(N^2)$ recomputation—trading significant VRAM memory for massive generation speedup.
- **Go Deeper:** KV-cache size scales linearly with batch size, sequence length, layers, and KV heads. **GQA (Grouped-Query Attention)** and **MQA (Multi-Query Attention)** share $K/V$ heads across multiple query heads to slash KV-cache memory by 4–8x.
- **Likely Follow-Up:** *Why is LLM prefill compute-bound while decode is memory-bandwidth-bound?* Prefill processes all prompt tokens in parallel (high arithmetic intensity); decode generates 1 token at a time while streaming huge model weights and KV-cache from HBM.
- **Common Trap:** Thinking KV-cache helps during *training*—during training, all tokens are processed in parallel with teacher forcing, so there is no KV-cache.
</details>

<details>
<summary>95. [Advanced] How does FlashAttention compute exact attention faster without $O(N^2)$ HBM memory?</summary>

- **Concise Answer:** Standard attention materialises the huge $N \times N$ attention matrix in slow GPU HBM (High-Bandwidth Memory). **FlashAttention** uses **tiling** and **online softmax** to keep blocks of $Q, K, V$ inside fast on-chip SRAM, computing exact attention in a single fused kernel with $O(N)$ memory and dramatic wall-clock speedup.
- **Go Deeper:** It is **exact** (not an approximation), and during the backward pass it recomputes attention blocks from SRAM rather than storing the $N \times N$ matrix.
- **Likely Follow-Up:** *Does FlashAttention change the $O(N^2)$ FLOPs?* No—FLOPs remain $O(N^2 d)$, but memory I/O drops dramatically, and I/O was the real bottleneck.
- **Common Trap:** Confusing FlashAttention with sparse/linear attention approximations.
</details>

<details>
<summary>96. [Advanced] Compare Pre-LN vs. Post-LN Transformer architectures.</summary>

- **Concise Answer:** Post-LN (original 2017 Transformer) places LayerNorm *after* the residual addition ($x + \text{Sublayer}(x)$), which attenuates gradients near the output and requires careful LR warmup to avoid divergence. **Pre-LN** applies LayerNorm *before* the sublayer ($x + \text{Sublayer}(\text{LN}(x))$), preserving an uninterrupted residual highway for gradients and training far more stably in deep LLMs.
- **Go Deeper:** Virtually all modern LLMs use Pre-LN (often with RMSNorm).
- **Likely Follow-Up:** *Does Pre-LN have any downside?* Very deep Pre-LN layers can slightly under-utilise top layers compared to well-tuned Post-LN, though stability wins overwhelmingly in practice.
- **Common Trap:** Forgetting a final LayerNorm right before the output LM head in Pre-LN architectures.
</details>

<details>
<summary>97. [Advanced] Explain Mixture of Experts (MoE) in modern Transformers.</summary>

- **Concise Answer:** MoE replaces the dense FFN layer with $E$ parallel expert FFNs and a lightweight learned **router** that sends each token to only the top-$k$ (e.g., $k=2$) experts. This decouples **total parameter count** (knowledge capacity) from **active FLOPs per token** (inference speed).
- **Go Deeper:** Needs an **auxiliary load-balancing loss** during training so the router doesn't collapse to sending all tokens to the same 1–2 experts.
- **Likely Follow-Up:** *What is MoE's main deployment bottleneck?* Memory (VRAM)—you must still hold *all* $E$ experts in memory even though only $k$ are active per token.
- **Common Trap:** Assuming an 8x7B MoE model uses 8x the inference FLOPs of a 7B dense model.
</details>

<details>
<summary>98. [Advanced] What is Transfer Learning (Feature Extraction vs. Full Fine-Tuning vs. PEFT/LoRA)?</summary>

- **Concise Answer:** **Feature extraction** freezes the pretrained backbone and trains only a new linear head (fast, prevents overfitting on tiny data). **Full fine-tuning** updates all weights with a small learning rate (best accuracy when domain differs, expensive). **PEFT/LoRA** freezes base weights and injects tiny trainable low-rank matrices $W + BA$ ($r \ll d$), cutting VRAM by >3–10x while matching full fine-tuning on most tasks.
- **Go Deeper:** **QLoRA** quantises the frozen base model to 4-bit NormalFloat (NF4) while training 16-bit LoRA adapters, enabling 70B fine-tuning on a single GPU.
- **Likely Follow-Up:** *Can LoRA adapters be merged at inference time?* Yes: $W_{\text{merged}} = W + BA$ adds **zero** extra inference latency!
- **Common Trap:** Using the same high learning rate ($10^{-3}$) for fine-tuning a pretrained backbone as for training a head from scratch—this causes **catastrophic forgetting**.
</details>

---

### Topic 8: NLP, Computer Vision & GenAI / LLMs

<details>
<summary>99. [Basic] Compare TF-IDF, BM25, and Dense Embeddings for text retrieval.</summary>

- **Concise Answer:** **TF-IDF** weights terms by frequency $\times$ inverse document frequency (exact lexical match). **BM25** improves TF-IDF with term-frequency saturation and document-length normalisation—still the lexical gold standard. **Dense Embeddings** (Bi-Encoders) map text into semantic vectors, matching synonyms/paraphrases via cosine similarity but sometimes missing rare exact IDs or part numbers.
- **Go Deeper:** Production search uses **Hybrid Search** (BM25 + Dense Embeddings fused via Reciprocal Rank Fusion, followed by a Cross-Encoder reranker).
- **Likely Follow-Up:** *Bi-Encoder vs. Cross-Encoder?* Bi-Encoder embeds query and doc separately (fast vector search, $O(1)$ per doc); Cross-Encoder feeds `[query; doc]` jointly into BERT (far more accurate, $O(N)$ slow, used only to rerank top-50).
- **Common Trap:** Replacing BM25 completely with dense embeddings for SKU/error-code search where exact lexical match is mandatory.
</details>

<details>
<summary>100. [Basic] How does Byte-Pair Encoding (BPE) tokenisation work, and why do LLMs use subword tokens?</summary>

- **Concise Answer:** BPE starts with a character/byte vocabulary and iteratively merges the most frequent adjacent symbol pairs until reaching a target vocabulary size (e.g., 50k–128k). Subword tokenisation avoids the massive vocabulary/OOV failures of word-level tokenisation and the overly long sequences of character-level tokenisation.
- **Go Deeper:** Common words stay single tokens (`"apple"`), while rare words split into meaningful subwords (`"un-believ-able"`). Byte-level BPE guarantees zero `<UNK>` tokens on any Unicode text.
- **Likely Follow-Up:** *Why do LLMs struggle with character-level tasks like counting `'r'`s in `"strawberry"`?* Because the model sees subword token IDs (e.g., `["straw", "berry"]`), not individual characters!
- **Common Trap:** Estimating LLM cost/context limits by word count instead of token count (1 token $\approx 0.75$ English words, but 2–4x more tokens for code or non-Latin scripts).
</details>

<details>
<summary>101. [Basic] Explain IoU and Non-Maximum Suppression (NMS) in Object Detection.</summary>

- **Concise Answer:** **IoU (Intersection over Union)** measures bounding-box overlap: $\frac{\text{Area}(A \cap B)}{\text{Area}(A \cup B)} \in [0, 1]$, used to match predictions to ground truth (e.g., $\text{IoU} \ge 0.5$) and compute **mAP**. **NMS** cleans up duplicate detections of the same object by picking the highest-confidence box and suppressing all overlapping boxes with $\text{IoU} > \tau_{\text{nms}}$.
- **Go Deeper:** Modern end-to-end detectors like **DETR** use bipartite matching (Hungarian algorithm) during training and eliminate NMS completely.
- **Likely Follow-Up:** *What is mAP@0.5:0.95 (COCO mAP)?* Average Precision averaged across all classes and 10 IoU thresholds from $0.50$ to $0.95$ in $0.05$ steps.
- **Common Trap:** Setting the NMS IoU threshold too low (e.g., 0.2), which suppresses valid adjacent objects in crowded scenes.
</details>

<details>
<summary>102. [Intermediate] Compare Pre-training, Supervised Fine-Tuning (SFT), and RLHF / DPO in the LLM lifecycle.</summary>

- **Concise Answer:** **Pre-training** trains next-token prediction on trillions of raw tokens to learn world knowledge and language fluency. **SFT** fine-tunes on curated instruction–response pairs to teach conversational format and task following. **RLHF (PPO) / DPO** aligns the model with human preferences (helpfulness, harmlessness, honesty) using ranked comparison pairs.
- **Go Deeper:** DPO (Direct Preference Optimization) optimises a closed-form loss directly on `(prompt, chosen, rejected)` pairs without training a separate reward model or running online PPO rollouts.
- **Likely Follow-Up:** *Why isn't SFT alone enough?* SFT mimics average human demonstrations via cross-entropy, whereas preference tuning explicitly penalises dispreferred/hallucinated/unsafe continuations relative to preferred ones.
- **Common Trap:** Trying to teach an LLM large amounts of *new factual knowledge* via LoRA/RLHF—use RAG or continued pre-training for knowledge injection; use SFT/RLHF for style, format, and behaviour.
</details>

<details>
<summary>103. [Intermediate] Explain Temperature, Top-k, and Top-p (Nucleus) sampling in LLM decoding.</summary>

- **Concise Answer:** **Temperature ($T$)** scales logits before softmax ($z_i / T$): $T \to 0$ becomes greedy/deterministic; $T > 1$ flattens probabilities for more randomness. **Top-k** restricts sampling to the $k$ highest-probability tokens. **Top-p (Nucleus)** dynamically selects the smallest set of top tokens whose cumulative probability $\ge p$ (e.g., $0.9$).
- **Go Deeper:** Top-p adapts automatically: when the model is confident (1–2 valid tokens), the nucleus is tiny; when many continuations are plausible, the nucleus widens—avoiding Top-k's fixed-cutoff trap.
- **Likely Follow-Up:** *What decoding setting for code generation or JSON extraction?* Low temperature ($0.0\text{–}0.2$) + constrained/structured decoding (grammar/JSON-schema masking).
- **Common Trap:** Thinking `temperature=0` guarantees 100% deterministic outputs on hosted APIs—floating-point non-associativity in GPU batching or MoE routing can still introduce minor non-determinism.
</details>

<details>
<summary>104. [Intermediate] Design a production RAG pipeline and explain how to evaluate it (RAG Triad).</summary>

- **Concise Answer:** A RAG pipeline ingests and chunks documents, embeds them into a vector DB (paired with BM25 for hybrid search), retrieves top-$k$ chunks, reranks with a Cross-Encoder, and injects them into the LLM prompt with citation instructions. Evaluate it with the **RAG Triad**: (1) **Context Relevance** (did retrieval fetch the right chunks?), (2) **Groundedness/Faithfulness** (is the answer supported by the context?), and (3) **Answer Relevance** (did it answer the user's question?).
- **Go Deeper:** Separating retrieval metrics (Recall@k, MRR) from generation metrics (Faithfulness) tells you immediately whether a failure came from bad search or LLM hallucination.
- **Likely Follow-Up:** *How do you choose chunk size?* Smaller chunks (200–500 tokens) improve retrieval precision; larger chunks (or **parent-document retrieval**—search small chunks, pass parent section) preserve surrounding context for generation.
- **Common Trap:** Blaming the LLM for hallucinating when the retriever never fetched the relevant document in the first place.
</details>

<details>
<summary>105. [Intermediate] How do Vision Transformers (ViT) and CLIP work?</summary>

- **Concise Answer:** **ViT** splits an image into fixed patches (e.g., $16\times 16$ pixels), linearly projects each patch into a token embedding, adds positional embeddings, and feeds them into a standard Transformer encoder. **CLIP** trains an image encoder and a text encoder jointly via **contrastive loss** (InfoNCE) on 400M `(image, caption)` pairs, aligning both modalities in one embedding space for zero-shot classification.
- **Go Deeper:** Unlike CNNs, ViT lacks built-in spatial inductive bias (translation equivariance/locality), so it needs much more pre-training data (or distillation/strong augmentation) to beat CNNs.
- **Likely Follow-Up:** *How does CLIP perform zero-shot classification on unseen classes?* Embed `"a photo of a {class_name}"` for all candidate classes and pick the class with highest cosine similarity to the image embedding.
- **Common Trap:** Feeding raw $224\times 224$ pixels one-by-one into a Transformer ($50{,}176$ tokens)—patchifying reduces sequence length to $14 \times 14 = 196$ tokens!
</details>

<details>
<summary>106. [Intermediate] Compare Semantic Segmentation, Instance Segmentation, and Panoptic Segmentation.</summary>

- **Concise Answer:** **Semantic segmentation** labels every pixel with a class (`car`, `road`) without distinguishing separate objects. **Instance segmentation** (e.g., Mask R-CNN) detects and masks each countable object instance separately (`car_1`, `car_2`). **Panoptic segmentation** unifies both—assigning semantic classes to background "stuff" (`sky`, `road`) and instance IDs to countable "things" (`car_1`, `person_1`).
- **Go Deeper:** Semantic/instance masks are typically evaluated with **mIoU** or **Dice coefficient** ($\frac{2|A \cap B|}{|A|+|B|}$, standard in medical imaging).
- **Likely Follow-Up:** *Why use Dice Loss instead of pixel-wise Cross-Entropy in medical segmentation?* When a tumour occupies <1% of pixels, Dice Loss directly optimises overlap and resists background class dominance.
- **Common Trap:** Using mAP (bounding-box metric) when mask pixel overlap (mIoU / mask AP) is required.
</details>

<details>
<summary>107. [Advanced] Why do LLMs hallucinate, and what are the concrete engineering mitigations?</summary>

- **Concise Answer:** Hallucinations arise because pre-training rewards fluent next-token continuation even when knowledge is absent, exacerbated by outdated training cutoffs, exposure bias, and ambiguous prompts. Mitigate via: (1) **RAG** with strict citation grounding, (2) **Tool Use / Code Execution** for math and live data, (3) **Structured/Constrained Decoding**, (4) **Low temperature + Self-Consistency**, and (5) **Post-generation NLI/LLM-as-a-Judge verification**.
- **Go Deeper:** Prompting alone ("do not lie") reduces but never eliminates hallucinations—architectural grounding (RAG + refusal/abstention calibration) is mandatory for high-stakes apps.
- **Likely Follow-Up:** *How do you measure hallucination rate automatically?* Faithfulness / NLI entailment checks splitting the answer into atomic claims and verifying each against retrieved context.
- **Common Trap:** Assuming a higher parameter count eliminates hallucinations—larger models often hallucinate *more persuasively*.
</details>

<details>
<summary>108. [Advanced] Compare BLEU, ROUGE, BERTScore, pass@k, and LLM-as-a-Judge for GenAI evaluation.</summary>

- **Concise Answer:** **BLEU/ROUGE** measure $n$-gram overlap (cheap, fast, but fail on valid paraphrases). **BERTScore** compares contextual embedding similarity. **pass@k** measures functional correctness via unit tests on code/math. **LLM-as-a-Judge** scores open-ended quality/helpfulness using a rubric—correlating well with humans if calibrated against position bias and verbosity bias.
- **Go Deeper:** For LLM-as-a-Judge, always use **pairwise A/B comparisons with position swapping** (A-then-B and B-then-A) and a binary/rubric-anchored scale rather than arbitrary 1–10 scores.
- **Likely Follow-Up:** *Why can't Perplexity evaluate instruction-tuned chat quality?* Perplexity only measures token likelihood on a fixed reference corpus, not helpfulness, safety, or factual accuracy.
- **Common Trap:** Relying on BLEU to evaluate creative or open-ended QA systems.
</details>

<details>
<summary>109. [Advanced] How does Diffusion (DDPM / Latent Diffusion) generate images?</summary>

- **Concise Answer:** Diffusion models define a forward process that gradually adds Gaussian noise to an image over $T$ steps until it becomes pure noise, and train a neural network (U-Net or DiT) to predict and subtract the added noise step-by-step in reverse. **Latent Diffusion (Stable Diffusion)** runs this denoising in a compressed VAE latent space rather than raw pixel space, cutting compute by ~50x.
- **Go Deeper:** **Classifier-Free Guidance (CFG)** interpolates between conditional and unconditional noise predictions to trade off diversity for sharper prompt adherence.
- **Likely Follow-Up:** *Why are Flow Matching / Rectified Flow models replacing classic DDPMs?* They learn straighter ODE paths from noise to data, requiring far fewer sampling steps (e.g., 20–30 vs. 1,000).
- **Common Trap:** Thinking diffusion models generate images in a single forward pass like GANs.
</details>

<details>
<summary>110. [Advanced] Explain Word2Vec (Skip-gram vs. CBOW) and why contextual embeddings (BERT) replaced it.</summary>

- **Concise Answer:** Word2Vec learns static 300-D word vectors: **CBOW** predicts a target word from surrounding context words (faster, good for frequent words), while **Skip-gram** predicts surrounding context words from a target word (better for rare words), trained efficiently with **Negative Sampling**. Contextual embeddings (BERT/Transformers) replaced Word2Vec because static vectors assign a single vector to polysemous words like `"bank"` (river bank vs. money bank).
- **Go Deeper:** Negative sampling turns a massive $|V|$-way softmax into binary logistic regression distinguishing true context pairs from $k$ random noise words.
- **Likely Follow-Up:** *What is the difference between Word2Vec and FastText?* FastText represents words as bags of character $n$-grams, enabling embeddings for out-of-vocabulary words and typos.
- **Common Trap:** Using Word2Vec average pooling for complex semantic retrieval when modern sentence-transformers capture word order and negation.
</details>

---

### Topic 9: Reinforcement Learning

<details>
<summary>111. [Basic] Define the MDP 5-tuple and the role of the discount factor $\gamma$.</summary>

- **Concise Answer:** A Markov Decision Process is $(S, A, P, R, \gamma)$: states $S$, actions $A$, transition dynamics $P(s' \mid s, a)$, reward function $R(s, a, s')$, and discount factor $\gamma \in [0, 1)$. $\gamma$ weights immediate rewards over distant future rewards and guarantees infinite-horizon returns $G_t = \sum_{k=0}^\infty \gamma^k R_{t+k+1}$ converge to a finite value.
- **Go Deeper:** The Markov property means $S_t$ summarises all relevant history needed to predict $S_{t+1}$ and $R_{t+1}$.
- **Likely Follow-Up:** *What happens if $\gamma = 0$?* The agent becomes purely myopic, maximising only immediate reward $R_{t+1}$.
- **Common Trap:** Confusing $\gamma$ (discount factor) with $\alpha$ (learning rate).
</details>

<details>
<summary>112. [Basic] Contrast Exploration vs. Exploitation and three common strategies.</summary>

- **Concise Answer:** **Exploitation** picks the action with the highest estimated reward so far; **Exploration** tries uncertain actions to discover potentially higher rewards. Common strategies are **$\epsilon$-greedy** (random action with prob $\epsilon$), **UCB1** (adds an uncertainty bonus $c\sqrt{\frac{\ln t}{N(a)}}$), and **Thompson Sampling** (samples from each action's posterior reward distribution).
- **Go Deeper:** Thompson Sampling and UCB1 achieve logarithmic regret $O(\ln T)$ in bandits, whereas constant $\epsilon$-greedy suffers linear regret.
- **Likely Follow-Up:** *When is a Contextual Bandit preferred over full RL?* When actions do not affect future states (e.g., 1-step ad/banner selection).
- **Common Trap:** Never decaying $\epsilon$, leaving the agent taking random suboptimal actions forever.
</details>

<details>
<summary>113. [Intermediate] Compare Q-Learning (Off-Policy) vs. SARSA (On-Policy).</summary>

- **Concise Answer:** Q-Learning updates $Q(S_t, A_t)$ toward $R_{t+1} + \gamma \max_{a'} Q(S_{t+1}, a')$, learning the optimal greedy policy regardless of the exploratory behaviour policy (**off-policy**). SARSA updates toward $R_{t+1} + \gamma Q(S_{t+1}, A_{t+1})$ using the actual next action $A_{t+1}$ taken by the current policy (**on-policy**).
- **Go Deeper:** On Cliff Walking, SARSA learns a safer detour away from the cliff edge because it accounts for $\epsilon$-greedy exploration risk, while Q-Learning walks right along the cliff edge.
- **Likely Follow-Up:** *Why can't tabular Q-Learning scale to Atari or robotics?* State-action tables explode exponentially with continuous or high-dimensional states, requiring function approximation (DQN / Actor-Critic).
- **Common Trap:** Assuming off-policy means "never interacts with the environment"—Q-learning still collects transitions, it just decouples the target policy from the behaviour policy.
</details>

<details>
<summary>114. [Intermediate] What is the Deadly Triad in Deep RL, and how does DQN stabilise it?</summary>

- **Concise Answer:** Combining (1) non-linear function approximation, (2) bootstrapping (TD targets), and (3) off-policy learning can cause Q-values to diverge. **DQN** stabilises training using **Experience Replay** (breaking temporal correlation by sampling random mini-batches) and a slowly updated **Target Network** (preventing the target $R + \gamma \max Q_{\theta^-}$ from chasing itself every step).
- **Go Deeper:** **Double DQN** further fixes Q-value overestimation bias by selecting $\arg\max$ with the online network $\theta$ and evaluating it with the target network $\theta^-$.
- **Likely Follow-Up:** *Can Experience Replay be used directly with on-policy PPO?* No—stale transitions from old policies violate on-policy assumptions (unless importance-weighted).
- **Common Trap:** Omitting the target network in DQN and wondering why loss explodes.
</details>

<details>
<summary>115. [Intermediate] Why do Policy Gradient methods (REINFORCE / Actor-Critic) use an Advantage baseline?</summary>

- **Concise Answer:** Vanilla REINFORCE weights $\nabla_\theta \log \pi_\theta(a \mid s)$ by raw episode return $G_t$, causing huge gradient variance. Subtracting a state-dependent baseline $V(s_t)$ yields the **Advantage** $\hat{A}_t = Q(s_t, a_t) - V(s_t)$, centring updates around zero and slashing variance without biasing the expected gradient.
- **Go Deeper:** Policy gradients also handle **continuous action spaces** and stochastic policies naturally, unlike standard Q-learning which requires $\max_a Q(s, a)$.
- **Likely Follow-Up:** *Why does subtracting $V(s_t)$ introduce zero bias?* Because $\mathbb{E}_{a \sim \pi}[\nabla_\theta \log \pi_\theta(a \mid s) V(s)] = V(s) \nabla_\theta 1 = 0$.
- **Common Trap:** Subtracting an action-dependent baseline, which *does* bias the policy gradient.
</details>

<details>
<summary>116. [Advanced] Explain PPO's clipped objective and why Reward Hacking happens in RL / RLHF.</summary>

- **Concise Answer:** **PPO** clips the probability ratio $r_t(\theta) = \frac{\pi_\theta(a_t \mid s_t)}{\pi_{\theta_{\text{old}}}(a_t \mid s_t)}$ within $[1-\epsilon, 1+\epsilon]$ so policy updates stay within a safe trust region. **Reward Hacking** occurs when an agent exploits flaws in a proxy reward function (e.g., generating overly verbose answers to please an RLHF reward model) rather than achieving the true human intent.
- **Go Deeper:** RLHF prevents reward hacking by adding a KL-divergence penalty $\beta \, D_{\text{KL}}(\pi_\theta \parallel \pi_{\text{ref}})$ against the SFT reference model.
- **Likely Follow-Up:** *What is Goodhart's Law in RL?* "When a measure becomes a target, it ceases to be a good measure"—over-optimising a learned reward model eventually degrades true quality.
- **Common Trap:** Training RLHF for too many epochs without a KL penalty, causing model collapse into repetitive gibberish that scores high on the reward model.
</details>

---

### Topic 10: MLOps, Drift, Fairness & ML System Design Scenarios

<details>
<summary>117. [Basic] Compare Batch, Online, and Streaming inference architectures.</summary>

- **Concise Answer:** **Batch** runs scheduled offline scoring over bounded entities (cheapest, highest throughput, stale by hours/days). **Online** serves synchronous REST/gRPC requests in milliseconds using live context (needed for fraud/search, higher infra cost). **Streaming** scores continuous event streams (Kafka/Flink) in near-real-time without synchronous client blocking.
- **Go Deeper:** Hybrid two-stage architectures pre-compute heavy candidate embeddings in batch and run fast online re-ranking.
- **Likely Follow-Up:** *How do you serve batch predictions with <5 ms user latency?* Write batch outputs to an online key-value cache like Redis/DynamoDB.
- **Common Trap:** Building a 24/7 GPU online microservice for a daily marketing email job.
</details>

<details>
<summary>118. [Basic] What is Training-Serving Skew, and how do Feature Stores prevent it?</summary>

- **Concise Answer:** Training-serving skew occurs when feature logic or distributions differ between offline training and online serving (e.g., Python vs. Java transform mismatch). A **Feature Store** provides one canonical feature definition feeding both an offline warehouse (for point-in-time-correct training joins) and a low-latency online store (for serving).
- **Go Deeper:** Also bundle preprocessing (`sklearn.Pipeline` / ONNX) directly inside the model artifact and validate input schemas at the API boundary.
- **Likely Follow-Up:** *What is point-in-time correctness?* Joining historical labels with features as they existed *strictly before* the prediction timestamp, preventing future leakage.
- **Common Trap:** Confusing training-serving skew (an engineering mismatch) with external data drift.
</details>

<details>
<summary>119. [Intermediate] Contrast Shadow, Canary, and Blue-Green deployments.</summary>

- **Concise Answer:** **Shadow** mirrors live traffic to the new model asynchronously without showing predictions to users (zero risk, tests latency/stability, doubles compute, can't measure user clicks). **Canary** routes 1–5% of real users to the new model to validate live KPIs on a small blast radius. **Blue-Green** keeps two full environments and switches traffic atomically for instant rollback.
- **Go Deeper:** Standard ladder: Offline eval -> Shadow -> Canary (1% -> 5% -> 25%) -> 100% Blue-Green cutover.
- **Likely Follow-Up:** *Why aren't HTTP 200 and low latency enough for Canary gates?* ML models fail silently by returning HTTP 200 with garbage predictions—gate on score distribution bounds and business proxy KPIs.
- **Common Trap:** Treating Shadow mode as a substitute for A/B testing user engagement.
</details>

<details>
<summary>120. [Intermediate] Contrast Data Drift, Label Shift, and Concept Drift, and how PSI/KS detect them.</summary>

- **Concise Answer:** **Data Drift (Covariate Shift)** changes $P(X)$ with $P(Y \mid X)$ fixed (detectable without labels). **Label Shift** changes $P(Y)$ with $P(X \mid Y)$ fixed. **Concept Drift** changes $P(Y \mid X)$ itself (requires delayed ground-truth labels or proxies). **PSI** ($\ge 0.25$ = significant shift) and **KS** (max CDF gap) detect univariate input/prediction drift.
- **Go Deeper:** On millions of rows, KS $p$-values trigger on tiny irrelevant shifts; always prioritise **effect size** (PSI, Wasserstein) weighted by **feature importance**.
- **Likely Follow-Up:** *How do you detect multivariate drift?* Train an adversarial domain classifier to separate training vs. production rows; AUC $\gg 0.5$ indicates multivariate drift.
- **Common Trap:** Alerting equally on drift in a zero-importance feature and the top predictor.
</details>

<details>
<summary>121. [Intermediate] Why doesn't removing sensitive attributes ("fairness through unawareness") make a model fair?</summary>

- **Concise Answer:** Protected attributes (race, gender, age) are strongly encoded in **proxy variables** (ZIP code, browsing history, school, income). Dropping the column fails to prevent disparate impact while blinding you to fairness audits. Keep protected attributes strictly for auditing and bias mitigation.
- **Go Deeper:** Audit **Demographic Parity** (equal selection rate), **Equal Opportunity** (equal TPR), and **Equalized Odds** (equal TPR & FPR). By the **Fairness Impossibility Theorem**, when base rates differ across groups, no imperfect model can satisfy Calibration, Equalized Odds, and Demographic Parity simultaneously.
- **Likely Follow-Up:** *What is the four-fifths rule?* A Disparate Impact Ratio $< 0.80$ between unprivileged and privileged selection rates signals potential adverse impact.
- **Common Trap:** Assuming a model is unbiased because it has high overall accuracy—high overall accuracy can hide a 30% recall drop on a minority subgroup.
</details>

<details>
<summary>122. [Intermediate] Explain SHAP vs. LIME and when each is preferred.</summary>

- **Concise Answer:** **SHAP** computes game-theoretic Shapley values averaging each feature's marginal contribution across all coalitions, guaranteeing additive local accuracy and consistency; **TreeSHAP** runs in polynomial time for GBDTs/Random Forests. **LIME** perturbs an instance locally and fits a sparse linear surrogate—model-agnostic and fast, but unstable across random seeds.
- **Go Deeper:** Prefer TreeSHAP for tabular tree ensembles; use LIME or KernelSHAP/Integrated Gradients when explaining arbitrary black-box/deep models quickly.
- **Likely Follow-Up:** *Do SHAP values show causality?* No—they attribute the *model's* learned associations, not real-world causal effects.
- **Common Trap:** Interpreting SHAP values on highly correlated features without grouping them first.
</details>

<details>
<summary>123. [Advanced] ML System Design: Design a Real-Time Credit Card Fraud Detection System.</summary>

- **Concise Answer:** Frame as extreme-imbalance binary classification (<0.1% fraud) with strict **p99 < 50 ms** latency. Use an **online microservice** (LightGBM/XGBoost) reading real-time velocity features (10-min/1-hr/24-hr spend & merchant counts) from an online Feature Store (Redis updated via Kafka/Flink). Evaluate with **PR-AUC**, precision at target recall, and dollar-weighted expected loss; handle 30-day delayed chargeback labels via human-audit queues and exploration slices.
- **Go Deeper:** Split strictly by **time** (never random K-Fold) and group by card/merchant to prevent leakage. Monitor PSI on top velocity features and chargeback rate daily.
- **Likely Follow-Up:** *What happens if the online feature store times out during Black Friday?* Degrade gracefully to cached/default features or a lightweight rule/stateless fallback model rather than blocking legitimate checkouts.
- **Common Trap:** Optimising Accuracy or ROC-AUC without accounting for asymmetric dollar costs (a \$5,000 fraud miss vs. a \$20 false-decline annoyance).
</details>

<details>
<summary>124. [Advanced] ML System Design: Design an E-Commerce Search & Ranking System.</summary>

- **Concise Answer:** Use a **multi-stage architecture**: (1) **Query Understanding** (spellcheck, intent, category prediction), (2) **Retrieval** (hybrid BM25 + two-tower dense embeddings in FAISS returning ~1,000 candidates), (3) **Ranking** (LightGBM/Deep Cross Network scoring candidates using user, query, item, and interaction features), and (4) **Re-ranking** (diversity, stock/margin rules). Train with LambdaMART/listwise or pairwise loss, correcting **position bias** via IPS.
- **Go Deeper:** Evaluate offline with **NDCG@10** and **Recall@500** (for retrieval), and online via A/B tests on **Add-to-Cart, Purchase Conversion, and Revenue per Session**.
- **Likely Follow-Up:** *How do you handle cold-start products with zero click history?* Rely on BM25 + content embeddings (title, description, image CLIP features) and allocate a small exploration boost in re-ranking.
- **Common Trap:** Optimising click-through rate (CTR) alone, which promotes clickbait items that never convert to purchases.
</details>

<details>
<summary>125. [Advanced] ML System Design: Design a Customer Churn Prediction & Retention System.</summary>

- **Concise Answer:** Use **Batch Inference** (daily/weekly) predicting 30-day churn probability via LightGBM on RFM (Recency, Frequency, Monetary), support-ticket sentiment, and usage-decay features, using **time-based splits** with a buffer gap. Crucially, pair churn risk with **Uplift Modelling (CATE)** so retention discounts target "persuadables" rather than "sure things" or "lost causes".
- **Go Deeper:** Evaluate with **Precision@Top-K%** (matched to the retention team's outreach budget) and **Qini/AUUC curve** for uplift.
- **Likely Follow-Up:** *Why not just target the top 5% highest churn-risk users?* Many of the highest-risk users are already lost causes who will churn regardless, wasting discount budget!
- **Common Trap:** Including post-cancellation events (like `account_closed_ticket`) in training features—classic target leakage.
</details>

<details>
<summary>126. [Advanced] ML System Design: Design a News Feed / Video Recommendation System.</summary>

- **Concise Answer:** Two-stage funnel: **Candidate Generation** merges multiple fast sources (two-tower collaborative embeddings, trending, followed creators) down to ~500 items; **Multi-Task Ranking** (MMoE / DCN) predicts $P(\text{click})$, $P(\text{watch\_time})$, $P(\text{like})$, and $P(\text{not\_interested})$ combined via a weighted value formula. Re-rank for creator diversity, freshness, and echo-chamber prevention.
- **Go Deeper:** Use **negative sampling with log-Q correction** in two-tower retrieval and **bandit exploration** to surface new creators and break feedback loops.
- **Likely Follow-Up:** *How do you prevent clickbait?* Weight long-dwell watch time / completion rate and negative feedback signals (`hide`, `report`) heavily over raw clicks.
- **Common Trap:** Random train/test splitting on user interactions, leaking future watch history into past predictions.
</details>

<details>
<summary>127. [Advanced] ML System Design: Design an Enterprise Document Q&A Assistant using LLMs (RAG).</summary>

- **Concise Answer:** Ingest PDFs/docs with layout-aware parsing and **semantic/parent-child chunking**, indexing into **Hybrid Search** (BM25 + dense embeddings) with document ACL permissions enforced **at retrieval time**. Rerank top-50 to top-5 with a Cross-Encoder, prompt an LLM with strict grounding + inline citations, and guard against prompt injection and PII leakage.
- **Go Deeper:** Cache frequent queries semantically (Redis vector cache) to cut latency/cost, and monitor the **RAG Triad** (Context Relevance, Faithfulness, Answer Relevance) continuously.
- **Likely Follow-Up:** *How do you handle multi-tenant access control in RAG?* Filter vector/BM25 search by user `tenant_id` and `role_acl` metadata *before* retrieval (pre-filtering), never after LLM generation.
- **Common Trap:** Ignoring document permissions in the vector DB, allowing an intern to query executive compensation docs via RAG.
</details>

<details>
<summary>128. [Advanced] How do you debug a production model whose business KPI suddenly dropped by 15% overnight?</summary>

- **Concise Answer:** Triage systematically from fastest to slowest: (1) **Check recent deploys & config changes** (model version, threshold, feature flag, upstream API), (2) **Check data-quality & pipeline health** (null spikes, unit changes, schema mismatches, feature store timeouts), (3) **Inspect Prediction & Input Drift** (PSI on top features, score histogram shift), and (4) **Slice metrics** (is the drop isolated to one device, OS, or region—Simpson's Paradox / SRM?).
- **Go Deeper:** If a recent deploy or broken upstream pipeline is confirmed, **roll back immediately** to the last known good model/fallback rule to stop bleeding revenue before deep root-causing.
- **Likely Follow-Up:** *How do you prevent this from recurring?* Add automated schema/null/range assertions, shadow/canary KPI gates, and an instant one-click rollback runbook.
- **Common Trap:** Immediately launching a full model retraining job when the real culprit is a broken upstream ETL column or a bad threshold config.
</details>

---
**Navigation:** [Previous: Module 09 MLOps & Ethics](../09-mlops-and-ethics/README.md) | [Module Index](./README.md) | [Next: Module 11 Cheatsheets](../11-cheatsheets/README.md)
