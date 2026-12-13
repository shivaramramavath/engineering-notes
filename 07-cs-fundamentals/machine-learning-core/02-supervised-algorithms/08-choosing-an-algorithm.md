# Choosing a Supervised Algorithm

> **Summary:** A practical decision framework for selecting the right supervised learning algorithm based on dataset size ($n$), dimensionality ($d$), feature types, latency constraints, and interpretability requirements.

| Attribute | Details |
| :--- | :--- |
| **Subject** | ML Core |
| **Level** | Intermediate |
| **Prerequisites** | [Boosting, Gradient Boosting & XGBoost](./07-boosting-gradient-boosting-xgboost.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 20–25 min |
| **Status** | Complete |

---

## Table of Contents
- [1. What It Is](#1-what-it-is)
- [2. Why It Exists](#2-why-it-exists)
- [3. Intuition & Analogy](#3-intuition--analogy)
- [4. How It Works](#4-how-it-works)
- [5. Key Terms](#5-key-terms)
- [6. Worked Example / Numerical](#6-worked-example--numerical)
- [7. Advantages, Disadvantages & Trade-Offs](#7-advantages-disadvantages--trade-offs)
- [8. Comparison Table](#8-comparison-table)
- [9. Real-World Usage](#9-real-world-usage)
- [10. Common Misconceptions](#10-common-misconceptions)
- [11. Quick Revision](#11-quick-revision)
- [12. Interview Questions with Answers](#12-interview-questions-with-answers)
- [13. Practice Problems with Solutions](#13-practice-problems-with-solutions)
- [14. Further Reading](#14-further-reading)

---

## 1. What It Is
Algorithm selection is the structured process of matching a problem's **data characteristics** (tabular vs. unstructured, $n$ vs. $d$, sparsity, noise, missingness) and **system constraints** (training budget, inference latency, explainability, probability calibration) to the appropriate model family—starting from a simple baseline and escalating only when justified.

---

## 2. Why It Exists
There is **No Free Lunch**: no single algorithm dominates every problem. Jumping straight to deep neural networks on a 5,000-row tabular dataset wastes compute and overfits, while deploying a kernel SVM on 10 million rows crashes memory. A disciplined selection workflow saves engineering time and maximizes production reliability.

---

## 3. Intuition & Analogy
Choosing an ML algorithm is like choosing a vehicle for a trip: you don't take a Formula 1 car (deep neural net) on a muddy farm trail (small noisy tabular data), nor do you ride a bicycle (kNN) across a continent (10M-row real-time scoring). You match the terrain, distance, and cargo constraints first—and always test-drive a reliable sedan (Linear/Logistic Regression) before upgrading.

---

## 4. How It Works

```mermaid
flowchart TD
    A["Supervised Problem"] --> B{"Unstructured Data? (Images / Audio / Text)"}
    B -- "Yes" --> C["Deep Learning / Pretrained Transformers / CNNs (or TF-IDF + Linear/NB baseline)"]
    B -- "No (Tabular)" --> D["Start with Linear / Logistic Regression Baseline"]
    D --> E{"Need Strict Interpretability or Calibrated Linear Risk?"}
    E -- "Yes" --> F["Regularized Linear / Logistic / GAM / Shallow Tree"]
    E -- "No" --> G{"Dataset Size n?"}
    G -- "Small (n < 10k) & High-Dim (d >> n)" --> H["Regularized Linear/Logistic or Kernel SVM"]
    G -- "Medium to Large (10k - 10M+)" --> I["GBDT (XGBoost / LightGBM / CatBoost) or Random Forest"]
```

### Step-by-Step Selection Checklist
1. **Define the Baseline First:** Always build a fast baseline (`LinearRegression` / `LogisticRegression` / `DummyClassifier`) to verify pipeline sanity and set a performance floor.
2. **Check Data Modality:**
   - **Tabular:** Tree ensembles (LightGBM, XGBoost, CatBoost, Random Forest) dominate.
   - **Sparse high-dimensional text (TF-IDF):** Linear SVM, Logistic Regression (with $L_2$/$L_1$), or Naive Bayes.
   - **Images, audio, raw sequences:** Deep Learning (CNNs, Transformers).
3. **Check Constraints:**
   - **Sub-millisecond inference / low RAM:** Linear/Logistic Regression or small shallow trees.
   - **Regulatory explainability:** Logistic Regression, shallow Decision Tree, or GBDT + SHAP.
   - **Extrapolation needed in regression:** Linear/Ridge/Lasso or spline/GAM models (not trees!).

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **No Free Lunch Theorem** | No single algorithm is universally better than all others across all possible data distributions. |
| **Inductive Bias** | The set of assumptions an algorithm makes to generalize beyond training data (e.g., linearity, smoothness, axis-aligned splits). |
| **Baseline Model** | Simple, fast initial model used to validate data pipelines and benchmark complex models. |
| **Tabular Data** | Structured rows-and-columns data with heterogeneous numeric and categorical features. |
| **Extrapolation** | Predicting outside the range of observed training targets or feature domains. |

---

## 6. Worked Example / Numerical
Evaluate **3 production scenarios** by comparing expected compute, memory, and inductive bias:

1. **Scenario A: Real-time fraud detection ($n = 5{,}000{,}000$ transactions, $d = 120$ tabular features with `NaN`s, SLA $< 10\text{ ms}$).**
   - *Eliminate:* Kernel SVM ($O(n^2)$ memory $\approx 200$ TB!), kNN ($O(nd)$ scan too slow).
   - *Best Choice:* **LightGBM / XGBoost** (histogram mode handles $5\text{M}$ rows fast, native `NaN` handling, sub-10ms single-row inference) benchmarked against **Logistic Regression**.

2. **Scenario B: Cancer subtype classification from gene expression ($n = 250$ patients, $d = 20{,}000$ genes).**
   - *Eliminate:* Unregularized OLS/Logistic ($d \gg n$ overfits), Deep Neural Net (far too few samples).
   - *Best Choice:* **$L_2$/$L_1$ Logistic Regression** or **Linear SVM** (margin maximization + regularization handles $d \gg n$ cleanly).

3. **Scenario C: Predicting next-year SaaS revenue with a strong upward linear growth trend.**
   - *Eliminate:* Random Forest / XGBoost alone (tree leaves **cannot extrapolate** above historical max revenue).
   - *Best Choice:* **Ridge / Linear Regression** (or Time-Series model / Linear trend + GBDT on residuals).

---

## 7. Advantages, Disadvantages & Trade-Offs
- **Accuracy vs. Interpretability:** GBDTs/Neural Nets maximize accuracy; Linear/Logistic Regression and shallow trees maximize direct auditability.
- **Training Speed vs. Inference Speed:** kNN trains in $O(1)$ but predicts in $O(nd)$; Linear models and GBDTs take longer to train but predict in microseconds/milliseconds.
- **Sample Efficiency vs. Capacity:** Naive Bayes and regularized linear models shine when $n$ is tiny; GBDTs and Deep Learning shine when $n$ is large.

---

## 8. Comparison Table
| Algorithm | Scaling Needed? | Handles `NaN` Natively? | Extrapolates? | Training Speed | Inference Speed | Best Tabular Regime |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Linear / Logistic** | For GD/Reg | No | **Yes** | Very fast | **Ultra-fast $O(d)$** | Linear signals, $d \gg n$, baseline |
| **kNN** | **Yes** | No | No | $O(1)$ | Slow $O(nd)$ | Small low-$d$ local patterns |
| **Naive Bayes** | No | Partially | N/A | **Ultra-fast $O(nd)$** | **Ultra-fast** | Small $n$, sparse text |
| **Kernel SVM (RBF)** | **Yes** | No | No | Slow $O(n^2\text{–}n^3)$ | Moderate | Small/medium $n < 50\text{k}$, clean margin |
| **Decision Tree** | No | No (CART) | No | Fast | **Ultra-fast** | White-box rules |
| **Random Forest** | No | No (sklearn) | No | Parallel, fast | Moderate | Robust noisy tabular baseline |
| **XGBoost / LightGBM** | No | **Yes** | No | Fast (hist) | Fast | **State-of-the-art tabular** |

---

## 9. Real-World Usage
- **Two-Stage ML Engineering:** Ship a simple **Logistic Regression** or **LightGBM** baseline to production first, verify end-to-end monitoring and business impact, then iterate on features before trying heavier ensembles or deep models.

---

## 10. Common Misconceptions
- **"Always use Deep Learning because it's the most advanced."** False. On medium/small tabular datasets, GBDTs (XGBoost/LightGBM/CatBoost) consistently match or beat deep neural networks with far less tuning and compute.
- **"Algorithm choice matters more than data quality and features."** False. Clean labels, leakage-free splits, and domain-specific feature engineering usually yield larger gains than switching between top classifiers.

---

## 11. Quick Revision
- **Always start with a simple baseline** (Linear/Logistic Regression) before complex models.
- **Tabular data:** GBDTs (XGBoost/LightGBM/CatBoost) are top performers; Random Forest is a low-tuning alternative.
- **High-dimensional sparse text or $d \gg n$:** Regularized Linear/Logistic Regression, Linear SVM, or Naive Bayes.
- **Unstructured data (images/audio/raw text):** Deep Learning (CNNs/Transformers).
- **Extrapolation required:** Use linear/parametric trend models, not tree ensembles.
- **1-Minute Spoken Interview Answer:** "When choosing a supervised algorithm, I start by checking the data modality, sample-to-feature ratio, and production constraints like latency and interpretability, and I always build a fast linear or logistic baseline first. For structured tabular data at medium-to-large scale, gradient boosted trees like LightGBM or XGBoost are usually the strongest choice because they handle non-linear interactions and missing values without feature scaling. When $d \gg n$ or features are sparse like TF-IDF text, regularized linear models or Linear SVMs generalize best, while images and raw text call for deep learning. Finally, if we need strict probability calibration, extrapolation, or sub-millisecond edge inference, regularized linear models often win."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why should you always build a simple baseline (e.g., Logistic Regression) before trying XGBoost or Deep Learning?</summary>

- **Concise Answer (2–5 sentences):** A simple baseline trains in seconds, verifies that your data pipeline, labels, and evaluation metric are bug-free and leakage-free, and establishes a quantitative floor. If XGBoost only beats Logistic Regression by 0.2%, the extra complexity may not be worth the maintenance cost.
- **Go Deeper:** Baselines also expose data leakage immediately—if Logistic Regression gets 99.9% AUC on a hard problem, you likely have a leaky feature.
- **Likely Follow-Up:** What is an even simpler baseline than Logistic Regression? *Answer:* A `DummyClassifier` (predicting majority class) or simple heuristic rule.
- **Common Trap:** Jumping straight to hyperparameter tuning a 10-layer neural net on day one.
</details>

<details>
<summary>2. [Basic] You have 500 rows and 10,000 features. Which algorithms should you try and which should you avoid?</summary>

- **Concise Answer (2–5 sentences):** Because $d \gg n$, use **$L_2$- or $L_1$-regularized Logistic/Linear Regression** or a **Linear SVM**—they control capacity via margin/weight penalties. Avoid unregularized OLS, kNN (curse of dimensionality), and deep neural networks (severe overfitting).
- **Go Deeper:** $L_1$ (Lasso) or ElasticNet is especially useful if you expect only a small subset of the 10,000 features to be truly informative.
- **Likely Follow-Up:** Why not RBF SVM here? *Answer:* With $d \gg n$, data is already likely linearly separable; an RBF kernel adds unnecessary flexibility and tuning risk.
- **Common Trap:** Recommending kNN or unpruned Decision Trees when $d \gg n$.
</details>

<details>
<summary>3. [Basic] Why do Tree Ensembles (XGBoost/LightGBM) usually beat Deep Neural Networks on tabular data?</summary>

- **Concise Answer (2–5 sentences):** Tabular data has heterogeneous features (mixed scales, categoricals, missing values) and uninformative features where axis-aligned splits excel. Trees are naturally invariant to monotonic feature scaling, ignore irrelevant features, and capture sharp threshold interactions efficiently—whereas MLPs struggle with irregular axis-aligned boundaries and require heavy preprocessing and regularization.
- **Go Deeper:** Deep learning dominates when there is spatial, temporal, or sequential structure (images, audio, text) where convolutions or attention exploit locality.
- **Likely Follow-Up:** When *might* a neural network beat XGBoost on tabular data? *Answer:* Very large datasets ($n > 10\text{M}$) combined with multimodal inputs (e.g., tabular + text + image embeddings).
- **Common Trap:** Claiming neural networks are universally superior to tree ensembles.
</details>

<details>
<summary>4. [Intermediate] Your regression problem has a strong upward time trend, and test data lies above training target values. Which models fail and why?</summary>

- **Concise Answer (2–5 sentences):** All tree-based models (Decision Trees, Random Forests, XGBoost, LightGBM) will fail to extrapolate because leaf predictions are weighted averages of *training* targets, capping predictions at the training maximum. Use **Linear/Ridge Regression**, GAMs, or detrend the target with a linear model first and use GBDT on the stationary residuals.
- **Go Deeper:** This is a classic real-world failure mode in demand forecasting and pricing.
- **Likely Follow-Up:** Can an RBF SVM extrapolate? *Answer:* No—RBF kernels decay to zero far from training support vectors, reverting to the bias $b$.
- **Common Trap:** Assuming XGBoost can extrapolate because it sums many trees.
</details>

<details>
<summary>5. [Intermediate] You need calibrated probabilities in a regulated domain (e.g., credit default). How does that influence algorithm choice?</summary>

- **Concise Answer (2–5 sentences):** **Logistic Regression** outputs naturally well-calibrated probabilities under Log Loss and provides clear log-odds coefficients for regulatory audits. If you use GBDT or Random Forest for higher accuracy, you should verify calibration with a reliability diagram and apply **Platt Scaling** or **Isotonic Regression**, paired with **SHAP** for local explanations. Avoid Naive Bayes raw probabilities due to overconfidence.
- **Go Deeper:** Even XGBoost with `binary:logistic` is reasonably calibrated, though class-weighting or resampling breaks calibration and requires post-hoc recalibration.
- **Likely Follow-Up:** How do you measure probability calibration? *Answer:* Brier Score and Reliability (Calibration) Curves.
- **Common Trap:** Using `SVC` or `NaiveBayes` probabilities directly for expected-value financial decisions without calibration.
</details>

<details>
<summary>6. [Intermediate] You have 2 million rows and strict 5ms inference latency on a single CPU core. What do you choose?</summary>

- **Concise Answer (2–5 sentences):** **Logistic/Linear Regression** gives $O(d)$ inference in microseconds. If non-linear accuracy is needed, a **lightweight LightGBM/XGBoost** model with capped tree count/depth (e.g., 100 trees of depth 4) compiled via ONNX or Treelite also easily meets $< 5\text{ ms}$ single-row latency. Avoid kNN and Kernel SVM.
- **Go Deeper:** Watch out for feature-engineering latency (e.g., complex joins or embeddings), which often dominates model inference time in production.
- **Likely Follow-Up:** Why is Random Forest often slower at inference than XGBoost? *Answer:* Random Forests use much deeper trees (`max_depth=None`), whereas GBDTs use shallow trees.
- **Common Trap:** Ignoring inference memory/latency constraints during model selection.
</details>

<details>
<summary>7. [Intermediate] Your dataset has 15% noisy/mislabeled training targets. Compare Random Forest vs. AdaBoost/GBDT.</summary>

- **Concise Answer (2–5 sentences):** **Random Forest** is significantly more robust to label noise because each tree is trained independently on a bootstrap sample and votes equally. **AdaBoost** exponentially upweights misclassified points, causing it to obsess over noisy outliers; standard GBDT with MSE loss also chases large outlier residuals unless you switch to a robust loss like **Huber** or **MAE**.
- **Go Deeper:** Using `subsample < 1.0` and stronger regularization also helps GBDT resist label noise.
- **Likely Follow-Up:** What about Logistic Regression with noisy labels? *Answer:* Fairly robust because its gradient $\hat{p} - y$ is bounded in $[-1, 1]$.
- **Common Trap:** Picking AdaBoost on a noisy dataset.
</details>

<details>
<summary>8. [Advanced] Explain the "No Free Lunch" theorem and its practical implication for ML engineering.</summary>

- **Concise Answer (2–5 sentences):** Wolpert's No Free Lunch theorem proves that averaged uniformly over *all mathematically possible* data-generating distributions, every classification algorithm has the exact same expected error—no algorithm is universally optimal. Practically, this means an algorithm only succeeds when its **inductive bias** matches the structure of the real-world problem (e.g., smoothness, sparsity, or axis-aligned hierarchy), which is why cross-validation across diverse model families is essential.
- **Go Deeper:** Real-world distributions are not uniform random noise; they have low-dimensional structure, smoothness, and causality that specific inductive biases exploit.
- **Likely Follow-Up:** Why do we still see XGBoost win most tabular benchmarks if NFL holds? *Answer:* Because real-world tabular datasets share common structural properties (sparse interactions, axis-aligned thresholds) that match GBDT's inductive bias.
- **Common Trap:** Interpreting No Free Lunch as "all algorithms perform equally on real-world data."
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** Match each dataset to the best starting algorithm:
1. 100,000 customer support emails (TF-IDF, 50,000 sparse features) $\rightarrow$ **Linear SVM / Logistic Regression** (or Multinomial NB baseline).
2. 500,000 loan applications (35 mixed numeric/categorical columns with missing values) $\rightarrow$ **LightGBM / XGBoost / CatBoost**.
3. 500×500 medical X-ray images $\rightarrow$ **CNN / Vision Transformer (Deep Learning)**.

---

## 14. Further Reading
- [Scikit-Learn Choosing the Right Estimator Flowchart](https://scikit-learn.org/stable/machine_learning_map.html)
- [Grinsztajn et al. (2022) — Why do tree-based models still outperform deep learning on tabular data?](https://arxiv.org/abs/2207.08815)

---
**Navigation:** [Previous: Boosting, Gradient Boosting & XGBoost](./07-boosting-gradient-boosting-xgboost.md) | [Module Index](./README.md) | Next: —
