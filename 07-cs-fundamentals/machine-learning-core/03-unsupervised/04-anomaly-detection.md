# Anomaly Detection

> **Summary:** Unsupervised and semi-supervised techniques for identifying rare, unexpected observations (point, contextual, or collective anomalies) that deviate significantly from normal data patterns.

| Attribute | Details |
| :--- | :--- |
| **Subject** | ML Core |
| **Level** | Intermediate |
| **Prerequisites** | [Gaussian Mixture Models (GMM)](./03-gaussian-mixture-models.md), [DBSCAN](./02-dbscan.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 25–30 min |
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
Anomaly Detection (Outlier Detection) identifies observations that do not conform to expected normal behavior. It spans:
- **Point Anomalies:** A single abnormal data point (e.g., a $50,000 card charge when typical spend is $40).
- **Contextual Anomalies:** Normal in isolation, abnormal in context (e.g., 30°C in summer vs. 30°C in winter).
- **Collective Anomalies:** A sequence/group of individually normal points that together form an anomaly (e.g., a sudden burst of identical 1KB packets).

---

## 2. Why It Exists
In fraud detection, equipment failure, and server monitoring, anomalies are **extremely rare** ($< 0.1\%$), **unlabeled**, and **constantly evolving** (novel failure modes never seen in historical training data). Standard supervised classifiers fail to generalize to unseen anomaly types, so we model *normality* instead and flag deviations.

---

## 3. Intuition & Analogy
Imagine a security guard who has memorized what normal daily foot traffic looks like. Instead of memorizing every possible disguise an intruder might wear (impossible), the guard simply notices anyone who stands out from the crowd—either because they are far from everyone else (Isolation Forest / One-Class SVM), in a much sparser spot than their immediate neighbors (LOF), or cannot be reconstructed from normal patterns (Autoencoder).

---

## 4. How It Works

```mermaid
flowchart LR
    A["Input Data X"] --> B{"Method Family?"}
    B -- "Statistical (1D / Low-d)" --> C["Z-Score / IQR / Mahalanobis Distance"]
    B -- "Tree-Based (Tabular)" --> D["Isolation Forest: Shorter Path Length = Anomaly"]
    B -- "Density-Based (Local)" --> E["LOF: Compare Local Density to k Neighbors"]
    B -- "Reconstruction (High-d)" --> F["Autoencoder / PCA: High Reconstruction Error = Anomaly"]
    C --> G["Compare Anomaly Score vs Threshold"]
    D --> G
    E --> G
    F --> G
```

### Key Algorithms
1. **Statistical (Z-Score & IQR):**
   - **Z-Score:** $z = \frac{x - \mu}{\sigma}$; flag $|z| > 3$ (assumes roughly Gaussian).
   - **IQR (Tukey Fences, robust):** Flag $x < Q_1 - 1.5 \cdot \text{IQR}$ or $x > Q_3 + 1.5 \cdot \text{IQR}$.
2. **Isolation Forest (iForest):**
   - Builds random binary trees by picking a random feature and a random split value between min and max.
   - **Core insight:** Anomalies are *few and different*, so they are isolated near the root in **very few splits** (short average path length $h(\mathbf{x})$), whereas normal points require many splits.
   - Score: $s(\mathbf{x}, n) = 2^{-\frac{E[h(\mathbf{x})]}{c(n)}}$ ($s \to 1$ = anomaly; $s \approx 0.5$ = normal).
3. **Local Outlier Factor (LOF):**
   - Compares a point's local $k$-NN density to the local densities of its $k$ neighbors. Handles **varying-density** clusters where global distance thresholds fail.
4. **One-Class SVM & Autoencoders:**
   - **One-Class SVM:** Learns a tight boundary (hyperplane/hypersphere) around normal training data (needs clean normal-only training data = *novelty detection*).
   - **Autoencoder / PCA:** Trained on normal data to compress and reconstruct; anomalies suffer high reconstruction error $\|\mathbf{x} - \hat{\mathbf{x}}\|_2^2$.

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Outlier vs. Novelty Detection** | Outlier detection fits on *contaminated* training data; novelty detection fits on *clean normal* data to score future unseen points. |
| **Contamination** | Estimated proportion of anomalies in the dataset (sets the score threshold). |
| **Isolation Forest** | Ensemble of random trees scoring anomalies by shorter average root-to-leaf path length. |
| **Local Outlier Factor (LOF)** | Ratio of average neighbor density to point's own density ($\text{LOF} \gg 1$ = local outlier). |
| **Reconstruction Error** | $\|\mathbf{x} - \hat{\mathbf{x}}\|_2^2$ from PCA or an Autoencoder; high error signals an out-of-distribution anomaly. |

---

## 6. Worked Example / Numerical
Given server response times (ms): $[12, 14, 15, 16, 18, 20, 22, 95]$. Detect outliers using **IQR** vs. **Z-Score** (and see why IQR is more robust).

1. **IQR Method (Robust to the 95ms outlier):**
   - Sorted data ($n = 8$): $[12, 14, 15, 16, 18, 20, 22, 95]$
   - Lower half $[12, 14, 15, 16]$ $\rightarrow Q_1 = \frac{14 + 15}{2} = 14.5$
   - Upper half $[18, 20, 22, 95]$ $\rightarrow Q_3 = \frac{20 + 22}{2} = 21.0$
   - $\text{IQR} = Q_3 - Q_1 = 21.0 - 14.5 = 6.5$
   - Upper fence $= Q_3 + 1.5 \times \text{IQR} = 21.0 + 9.75 = \mathbf{30.75}$
   - Since $95 > 30.75$, **$95$ is cleanly flagged as an outlier**.

2. **Z-Score Method (Masking Effect!):**
   - Sample mean $\mu = \frac{212}{8} = 26.5$, sample std $s \approx 27.86$ (inflated by $95$!).
   - $z(95) = \frac{95 - 26.5}{27.86} = \mathbf{2.46} < 3.0$!
   *(Because the single extreme outlier $95$ inflated both $\mu$ and $s$, the standard $|z| > 3$ rule **missed** it—demonstrating why **Median + MAD** or **IQR** is far safer than mean/std!)*

---

## 7. Advantages, Disadvantages & Trade-Offs
- **Isolation Forest:** Fast $O(n \log n)$ (with subsampling $\psi = 256$), scales to large tabular data, no feature scaling needed; struggles with local density differences and high-dimensional irrelevant features.
- **LOF:** Detects local anomalies in varying-density clusters; $O(n^2)$ or $O(n \log n)$ with KD-tree, struggles in high dimensions and needs scaling.
- **One-Class SVM:** Captures complex boundaries; scales $O(n^2)$–$O(n^3)$, sensitive to contamination and $C/\nu, \gamma$.
- **Autoencoder:** Scales to high-dimensional images/logs/time-series; requires neural net training and clean normal data.

---

## 8. Comparison Table
| Method | Scaling Needed? | Handles Varying Density? | High-Dim Scaling | Training Speed | Best For |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **IQR / MAD** | No | No | Univariate only | **Instant $O(n)$** | 1D metrics, quick rules |
| **Isolation Forest** | No | Poor (global) | Good (tabular) | **Fast** | Large tabular datasets |
| **LOF** | **Yes** | **Yes** | Poor (Curse of Dim.) | Moderate | Low-$d$ varying-density |
| **GMM** | **Yes** | Moderate | Poor ($O(Kd^2)$) | Moderate | Low-$d$ multimodal Gaussians |
| **One-Class SVM** | **Yes** | Poor | Moderate | Slow $O(n^2)$ | Clean novelty detection |
| **Autoencoder** | **Yes** | Moderate | **Excellent** | Slower (GPU) | Images, logs, sequences |

---

## 9. Real-World Usage
- **AIOps & Infrastructure Monitoring:** Detecting CPU/latency spikes or anomalous microservice log patterns.
- **Fraud & Financial Compliance:** Unsupervised screening for novel transaction anomalies alongside supervised fraud models.
- **Predictive Maintenance:** Vibration/temperature sensor anomalies signaling imminent turbine or bearing failure.

---

## 10. Common Misconceptions
- **"Evaluation is easy—just check accuracy."** False! With $0.1\%$ anomalies, predicting "normal" 100% of the time gives $99.9\%$ accuracy. Evaluate on a small labeled validation set using **PR-AUC (Precision-Recall AUC)**, **Precision@K**, or **Recall at fixed False Positive Rate**.
- **"Z-score $|z| > 3$ is always reliable."** False. Extreme outliers inflate $\mu$ and $\sigma$ (**masking effect**), and skewed data violates normality. Use **Modified Z-score (Median + MAD)** or **IQR** instead.

---

## 11. Quick Revision
- Anomalies can be **point**, **contextual**, or **collective**.
- **IQR** and **Modified Z-score (MAD)** resist the **masking effect** that breaks mean/std Z-scores.
- **Isolation Forest** isolates anomalies in fewer random splits (shorter path length); fast and scale-invariant.
- **LOF** compares local density to $k$-neighbors—great for varying-density clusters.
- **Autoencoders / PCA** flag high reconstruction error in high-dimensional data.
- Never evaluate with Accuracy; use **PR-AUC**, **F1**, or **Precision@K** on a labeled holdout set.
- **1-Minute Spoken Interview Answer:** "Anomaly detection identifies rare, unexpected observations—point, contextual, or collective—when labeled anomaly examples are scarce or evolving. For 1D metrics, robust statistics like IQR or Median/MAD avoid the masking effect of standard Z-scores. For multidimensional tabular data, Isolation Forest is a strong default because random partitioning isolates rare anomalies near the root in fewer splits without needing feature scaling, while Local Outlier Factor (LOF) excels when clusters have varying densities. For high-dimensional data like images or sequences, Autoencoders flag high reconstruction error. Because anomalies are rare, we evaluate using PR-AUC or Precision@K rather than accuracy."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] How does Isolation Forest detect anomalies without computing distances?</summary>

- **Concise Answer (2–5 sentences):** Isolation Forest builds an ensemble of random trees (`iTrees`) by repeatedly picking a random feature and a random split value between its min and max. Because anomalies are rare and far from dense normal clusters, they are isolated in very few splits (short path length from root to leaf), whereas normal points require many splits to separate.
- **Go Deeper:** Using small subsamples (default $\psi = 256$ points per tree) actually *improves* Isolation Forest by reducing **swamping** (normal points near anomalies) and **masking** (dense clusters of anomalies hiding each other), while keeping training $O(t \psi \log \psi)$.
- **Likely Follow-Up:** Does Isolation Forest require feature scaling? *Answer:* No, random threshold splits are scale-invariant.
- **Common Trap:** Thinking Isolation Forest uses class labels like Random Forest.
</details>

<details>
<summary>2. [Basic] Why is Z-score ($|z| > 3$) dangerous for outlier detection, and what is the alternative?</summary>

- **Concise Answer (2–5 sentences):** Both the sample mean $\mu$ and standard deviation $\sigma$ are non-robust: a single extreme outlier inflates $\sigma$ and pulls $\mu$ toward itself, causing the outlier's own Z-score to drop below $3$ (**masking effect**). Use **IQR fences** ($Q_3 + 1.5\cdot\text{IQR}$) or the **Modified Z-score** using Median and Median Absolute Deviation ($\text{MAD} = \text{median}(|x_i - \tilde{x}|)$).
- **Go Deeper:** The Modified Z-score is $M_i = \frac{0.6745(x_i - \tilde{x})}{\text{MAD}}$, typically thresholded at $|M_i| > 3.5$.
- **Likely Follow-Up:** What if the data is strongly right-skewed (e.g., latency or income)? *Answer:* Apply a $\log$ transform first, or use asymmetric quantiles/IQR.
- **Common Trap:** Assuming $|z| > 3$ always catches the largest outliers.
</details>

<details>
<summary>3. [Basic] Why can't you evaluate an Anomaly Detection model with Accuracy?</summary>

- **Concise Answer (2–5 sentences):** Anomalies typically make up $0.01\%$ to $1\%$ of data, so a trivial model that never raises an alert achieves $99.9\%$ accuracy while catching zero anomalies. Instead, evaluate on a small labeled test set using **Precision-Recall AUC (PR-AUC)**, **Recall at a fixed False Positive Rate** (alert budget), or **Precision@K**.
- **Go Deeper:** Even ROC-AUC can look misleadingly optimistic on extreme imbalance compared to PR-AUC.
- **Likely Follow-Up:** How do you tune the anomaly threshold without labels? *Answer:* Use domain alert-budget constraints (e.g., "ops team can investigate top 0.5% of events per day").
- **Common Trap:** Reporting $99.5\%$ accuracy on a fraud or anomaly detector.
</details>

<details>
<summary>4. [Intermediate] When does Local Outlier Factor (LOF) beat Isolation Forest?</summary>

- **Concise Answer (2–5 sentences):** LOF beats Isolation Forest when the dataset contains **clusters of widely varying densities**. A global method like Isolation Forest or global $k$-NN distance will flag points in a sparse normal cluster as anomalies, whereas LOF compares each point's local density to its immediate $k$ neighbors' density—so a sparse-cluster member looks normal relative to its sparse neighbors.
- **Go Deeper:** Conversely, LOF struggles in high dimensions due to the curse of dimensionality and scales worse ($O(n^2)$ brute-force) than Isolation Forest.
- **Likely Follow-Up:** What LOF score indicates an outlier? *Answer:* $\text{LOF} \approx 1$ means similar density to neighbors (inlier); $\text{LOF} \gg 1$ means much sparser than neighbors (outlier).
- **Common Trap:** Forgetting to scale features before running LOF.
</details>

<details>
<summary>5. [Intermediate] Distinguish between Outlier Detection and Novelty Detection.</summary>

- **Concise Answer (2–5 sentences):** **Outlier Detection** (unsupervised) assumes the training set itself contains both normal points and some anomalies, and tries to isolate the anomalous ones inside that batch. **Novelty Detection** (semi-supervised) trains strictly on **clean, normal-only** data to learn a normality boundary, then scores future unseen points to detect if they deviate from the training distribution.
- **Go Deeper:** `OneClassSVM` is classic novelty detection; `IsolationForest` and `LOF(novelty=False)` are commonly used for outlier detection (and `LOF(novelty=True)` supports novelty detection on new points).
- **Likely Follow-Up:** What happens if you train One-Class SVM on data contaminated with 10% anomalies? *Answer:* It wraps the boundary around those anomalies too, missing them at test time unless $\nu$ is tuned carefully.
- **Common Trap:** Using `fit_predict` on contaminated data with a model assuming clean normal data.
</details>

<details>
<summary>6. [Intermediate] How do Autoencoders (or PCA) detect anomalies, and when do they fail?</summary>

- **Concise Answer (2–5 sentences):** Trained only on normal data, an Autoencoder (or PCA) learns a low-dimensional bottleneck capturing normal correlations. At inference, normal points reconstruct accurately, while anomalies—which lack those correlations—yield high **reconstruction error** $\|\mathbf{x} - \hat{\mathbf{x}}\|_2^2$. They fail if the bottleneck is too wide (overfits and reconstructs anomalies too!) or if training data was contaminated with anomalies.
- **Go Deeper:** PCA catches linear correlation violations (Mahalanobis-like along low-variance principal components); Autoencoders capture non-linear manifolds.
- **Likely Follow-Up:** Why must you standardize features before computing reconstruction error? *Answer:* Otherwise high-variance features dominate the MSE reconstruction loss.
- **Common Trap:** Giving an Autoencoder a bottleneck nearly as large as the input dimension, letting it learn the identity function.
</details>

<details>
<summary>7. [Intermediate] How do you handle *contextual* or *time-series* anomalies?</summary>

- **Concise Answer (2–5 sentences):** A static point threshold misses contextual anomalies (like normal daytime traffic happening at 3 AM). You must either include **contextual features** (hour-of-day, day-of-week, seasonality) in the model, or fit a **forecasting model** (Prophet, ARIMA, EWMA, LSTM) and run anomaly detection on the **prediction residuals** ($y_t - \hat{y}_t$).
- **Go Deeper:** For collective anomalies in logs or metrics, aggregate over sliding time windows (rolling mean, variance, spike counts) before scoring.
- **Likely Follow-Up:** What is a quick lightweight method for streaming metric anomalies? *Answer:* Exponentially Weighted Moving Average (EWMA) + rolling MAD bands.
- **Common Trap:** Feeding raw timestamps to Isolation Forest instead of cyclical/contextual features or forecasting residuals.
</details>

<details>
<summary>8. [Advanced] What are "swamping" and "masking" in anomaly detection, and how does Isolation Forest mitigate them?</summary>

- **Concise Answer (2–5 sentences):** **Masking** occurs when a dense cluster of anomalies hides them from detection (e.g., inflating $\sigma$ in Z-score or forming a dense local neighborhood in LOF). **Swamping** occurs when normal points close to anomalies get mistakenly flagged. Isolation Forest mitigates both by **subsampling** a small fixed batch ($\psi = 256$) for each tree: in a small subsample, anomaly clusters shrink to only a few points (eliminating masking) and normal points are sparser near them (reducing swamping).
- **Go Deeper:** This counterintuitive result—that *less* data per tree ($\psi = 256$) improves accuracy over using all $n$ points—is a key theoretical contribution of Liu et al. (2008).
- **Likely Follow-Up:** Does subsampling hurt Isolation Forest's ability to model complex normal regions? *Answer:* Averaging across $t = 100$ trees recovers the global normal structure while keeping each tree crisp.
- **Common Trap:** Setting `max_samples=1.0` in `IsolationForest` thinking more samples per tree is always better.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** Given data $[10, 12, 12, 13, 14, 15, 50]$, compute the Median and MAD (without 1.4826 scaling), and check if $50$ is an IQR outlier.
- **Solution:** Sorted ($n=7$): Median $= 13$. Deviations from 13: $[3, 1, 1, 0, 1, 2, 37] \rightarrow$ sorted $[0, 1, 1, 1, 2, 3, 37] \rightarrow \text{MAD} = 1$. For IQR: $Q_1 = 12, Q_3 = 15, \text{IQR} = 3$. Upper fence $= 15 + 1.5(3) = 19.5$. Since $50 > 19.5$, it is an outlier.

**Problem 2:** Why is `contamination='auto'` in `IsolationForest` set to threshold at score $0.5$?
- **Solution:** By definition $s(\mathbf{x}, n) = 2^{-E[h(\mathbf{x})]/c(n)}$: when $E[h(\mathbf{x})] = c(n)$ (average random tree path length), $s = 2^{-1} = 0.5$, separating shorter-than-average paths ($s > 0.5$) from normal/deep paths.

---

## 14. Further Reading
- [Scikit-Learn Novelty and Outlier Detection Guide](https://scikit-learn.org/stable/modules/outlier_detection.html)
- [Liu, Ting, Zhou (2008) — Isolation Forest](https://cs.nju.edu.cn/zhouzh/zhouzh.files/publication/icdm08b.pdf)

---
**Navigation:** [Previous: Gaussian Mixture Models (GMM)](./03-gaussian-mixture-models.md) | [Module Index](./README.md) | [Next: Association Rules](./05-association-rules.md)
