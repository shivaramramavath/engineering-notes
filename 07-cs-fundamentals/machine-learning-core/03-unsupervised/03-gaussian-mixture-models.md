# Gaussian Mixture Models (GMM)

> **Summary:** A probabilistic soft-clustering model that represents data as a weighted sum of $K$ multivariate Gaussian distributions, trained via the Expectation-Maximization (EM) algorithm.

| Attribute | Details |
| :--- | :--- |
| **Subject** | ML Core |
| **Level** | Intermediate |
| **Prerequisites** | [DBSCAN](./02-dbscan.md), [k-Means Clustering](./00-k-means.md) |
| **Interview Importance** | Editorial judgement: Common |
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
A Gaussian Mixture Model (GMM) assumes that every data point $\mathbf{x}_i \in \mathbb{R}^d$ is generated from one of $K$ latent Gaussian components with mixing weights $\pi_k$ ($\sum_{k=1}^K \pi_k = 1$), mean $\boldsymbol{\mu}_k$, and covariance matrix $\boldsymbol{\Sigma}_k$:

$$p(\mathbf{x}) = \sum_{k=1}^K \pi_k \, \mathcal{N}(\mathbf{x} \mid \boldsymbol{\mu}_k, \boldsymbol{\Sigma}_k)$$

Instead of hard cluster labels, GMM outputs **posterior probabilities (responsibilities)** $P(z_i = k \mid \mathbf{x}_i)$.

---

## 2. Why It Exists
k-Means only produces **hard** assignments and assumes **spherical, equal-variance** clusters. Real-world clusters often overlap, have elongated **elliptical** shapes, and have different sizes/spreads. GMM models full covariance structure and provides calibrated **soft cluster probabilities** and a valid **density estimator** $p(\mathbf{x})$.

---

## 3. Intuition & Analogy
Imagine a histogram of adult heights that has two overlapping bell curves (one for women, one for men). If someone is $170\text{ cm}$ tall, you shouldn't say with 100% certainty which group they belong to—instead, you say "there's a 65% probability they come from distribution B and 35% from distribution A." EM alternates between guessing those probabilities for every point (E-step) and refitting each bell curve's center and width using those weighted points (M-step).

---

## 4. How It Works

```mermaid
flowchart LR
    A["Initialize K Gaussians (pi_k, mu_k, Sigma_k) via k-Means"] --> B["E-Step: Compute Soft Responsibilities r_ik = P(z_i=k | x_i)"]
    B --> C["M-Step: Update pi_k, mu_k, Sigma_k Weighted by r_ik"]
    C --> D["Compute Log-Likelihood sum log p(x_i)"]
    D --> E{"Log-Likelihood Converged?"}
    E -- "No" --> B
    E -- "Yes" --> F["Final Soft Clusters & Density Model"]
```

### Step-by-Step Mechanics (EM Algorithm)
1. **Initialization:** Initialize $(\pi_k, \boldsymbol{\mu}_k, \boldsymbol{\Sigma}_k)$ (commonly from k-Means).
2. **E-Step (Expectation):** Compute the responsibility of component $k$ for point $\mathbf{x}_i$:
   $$r_{ik} = \frac{\pi_k \, \mathcal{N}(\mathbf{x}_i \mid \boldsymbol{\mu}_k, \boldsymbol{\Sigma}_k)}{\sum_{j=1}^K \pi_j \, \mathcal{N}(\mathbf{x}_i \mid \boldsymbol{\mu}_j, \boldsymbol{\Sigma}_j)}$$
3. **M-Step (Maximization):** Let $N_k = \sum_{i=1}^n r_{ik}$ be the effective number of points in component $k$:
   - $\pi_k^{\text{new}} = \frac{N_k}{n}$
   - $\boldsymbol{\mu}_k^{\text{new}} = \frac{1}{N_k} \sum_{i=1}^n r_{ik} \mathbf{x}_i$
   - $\boldsymbol{\Sigma}_k^{\text{new}} = \frac{1}{N_k} \sum_{i=1}^n r_{ik} (\mathbf{x}_i - \boldsymbol{\mu}_k^{\text{new}})(\mathbf{x}_i - \boldsymbol{\mu}_k^{\text{new}})^\top$
4. **Model Selection ($K$):** Because log-likelihood always increases with $K$, use **BIC** ($\text{BIC} = -2\ln L + p\ln n$) or **AIC** to penalize extra parameters.

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Soft Clustering** | Assigning each point a probability vector $(r_{i1}, \dots, r_{iK})$ summing to 1 across clusters. |
| **Responsibility ($r_{ik}$)** | Posterior probability $P(z_i = k \mid \mathbf{x}_i)$ that component $k$ generated point $\mathbf{x}_i$. |
| **Expectation-Maximization (EM)** | Iterative algorithm maximizing log-likelihood in models with latent variables. |
| **Covariance Types** | `full` (arbitrary ellipses), `tied` (shared ellipse), `diag` (axis-aligned ellipses), `spherical` (circles). |
| **BIC / AIC** | Information criteria balancing log-likelihood against parameter count to choose $K$. |

---

## 6. Worked Example / Numerical
Consider a 1D GMM with $K=2$ components:
- Component 1: $\pi_1 = 0.5$, $\mu_1 = 2.0$, $\sigma_1^2 = 1.0$
- Component 2: $\pi_2 = 0.5$, $\mu_2 = 6.0$, $\sigma_2^2 = 2.0$

Compute the **E-step responsibilities** for a single point **$x = 4.0$**.

1. **Evaluate Gaussian Densities $\mathcal{N}(x \mid \mu, \sigma^2) = \frac{1}{\sqrt{2\pi\sigma^2}}\exp\left(-\frac{(x-\mu)^2}{2\sigma^2}\right)$:**
   - For Component 1:
     $$\mathcal{N}(4 \mid 2, 1) = \frac{1}{\sqrt{2\pi}} e^{-(4-2)^2 / 2} = 0.3989 \times e^{-2} = 0.3989 \times 0.1353 \approx 0.0540$$
     Weighted: $\pi_1 \mathcal{N}_1 = 0.5 \times 0.0540 = \mathbf{0.02700}$
   - For Component 2:
     $$\mathcal{N}(4 \mid 6, 2) = \frac{1}{\sqrt{4\pi}} e^{-(4-6)^2 / 4} = 0.2821 \times e^{-1} = 0.2821 \times 0.3679 \approx 0.1038$$
     Weighted: $\pi_2 \mathcal{N}_2 = 0.5 \times 0.1038 = \mathbf{0.05189}$

2. **Normalize to Get Responsibilities:**
   - Total $= 0.02700 + 0.05189 = 0.07889$
   - $r_1 = \frac{0.02700}{0.07889} \approx \mathbf{0.3422}$ (34.2% Component 1)
   - $r_2 = \frac{0.05189}{0.07889} \approx \mathbf{0.6578}$ (65.8% Component 2)
   *(Even though $x=4.0$ is equidistant from $\mu_1=2$ and $\mu_2=6$, Component 2 gets higher responsibility because its variance $\sigma_2^2 = 2.0$ is wider!)*

---

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:**
  - **Soft assignments** quantify uncertainty on overlapping boundaries.
  - Captures **elliptical** clusters with arbitrary orientations and varying sizes (`full` covariance).
  - Generative density model: can **sample** synthetic points and compute log-density $p(\mathbf{x})$ for **anomaly detection**.
- **Disadvantages:**
  - **Singularity / Covariance collapse:** If a component collapses onto a single point, $\sigma^2 \to 0$ and likelihood $\to \infty$ (prevented via `reg_covar` regularization).
  - High parameter count in high dimensions: `full` covariance needs $K \cdot \frac{d(d+1)}{2}$ parameters (use `diag` or PCA when $d$ is large).
  - EM converges only to a **local** maximum of log-likelihood.

---

## 8. Comparison Table
| Aspect | k-Means | GMM (Full Covariance) | DBSCAN |
| :--- | :--- | :--- | :--- |
| **Assignments** | Hard ($0/1$) | **Soft (probabilities)** | Hard + Noise (`-1`) |
| **Cluster Geometry** | Spherical, equal size | **Elliptical, varying size** | Arbitrary non-convex |
| **Generative Density $p(\mathbf{x})$?** | No | **Yes** | No |
| **Parameters per Cluster** | $O(d)$ | $O(d^2)$ | None (non-parametric) |
| **Choosing $K$** | Elbow / Silhouette | **BIC / AIC** | Automatic |

---

## 9. Real-World Usage
- **Density Estimation & Anomaly Detection:** Flagging low-density points where $\ln p(\mathbf{x}) < \tau$.
- **Audio & Speaker Modeling:** Classical speaker recognition and speech acoustic modeling (GMM-UBM).
- **Image Segmentation / Background Subtraction:** Modeling pixel color distributions across frames.

---

## 10. Common Misconceptions
- **"GMMs can model any non-convex shape like spirals with $K=2$."** False. Each component is a Gaussian (elliptical), so a 2-component GMM cannot fit two interlocking moons without splitting them into many small Gaussians.
- **"Higher log-likelihood on training data means a better $K$."** False. Log-likelihood increases monotonically with $K$; you must penalize complexity using **BIC** or **AIC**, or evaluate held-out log-likelihood.

---

## 11. Quick Revision
- Models data as a weighted mixture of $K$ Gaussians: $p(\mathbf{x}) = \sum_k \pi_k \mathcal{N}(\mathbf{x} \mid \boldsymbol{\mu}_k, \boldsymbol{\Sigma}_k)$.
- Trained via **EM**: **E-step** computes soft responsibilities $r_{ik}$; **M-step** updates $\pi_k, \boldsymbol{\mu}_k, \boldsymbol{\Sigma}_k$.
- Generalizes k-Means to **soft clustering** and **elliptical** clusters.
- Choose $K$ using **BIC** or **AIC** (minimizing BIC/AIC).
- Watch out for covariance collapse (`reg_covar`) and $O(Kd^2)$ parameter explosion in high dimensions (use `diag` or PCA).
- **1-Minute Spoken Interview Answer:** "A Gaussian Mixture Model is a soft, probabilistic clustering algorithm that models data as a weighted sum of $K$ Gaussian distributions, each with its own mean and covariance matrix. It is trained via Expectation-Maximization: the E-step computes each component's posterior probability—or responsibility—for every point, and the M-step updates the mixing weights, means, and covariances using those weighted points until log-likelihood converges. Unlike k-Means, GMMs handle overlapping, elliptical clusters of different sizes and give a true density model $p(\mathbf{x})$, which is also useful for anomaly detection. We select $K$ using BIC or AIC and regularize covariances to prevent singular collapse."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] How does GMM differ from k-Means?</summary>

- **Concise Answer (2–5 sentences):** k-Means performs **hard** clustering assuming spherical, equal-variance clusters, updating centroids with unweighted means. GMM performs **soft** probabilistic clustering where each cluster has its own covariance matrix (allowing elliptical shapes and different spreads) and outputs posterior probabilities $r_{ik}$.
- **Go Deeper:** In fact, k-Means is the zero-variance isotropic limit of GMM.
- **Likely Follow-Up:** When would you still choose k-Means over GMM? *Answer:* Very large $n$ or high $d$, where fitting $K$ full $d \times d$ covariance matrices is too slow or overfits.
- **Common Trap:** Saying GMM works on arbitrary non-convex shapes like DBSCAN.
</details>

<details>
<summary>2. [Basic] Explain the E-step and M-step in the EM algorithm for GMM.</summary>

- **Concise Answer (2–5 sentences):** In the **E-step (Expectation)**, holding parameters $(\pi_k, \boldsymbol{\mu}_k, \boldsymbol{\Sigma}_k)$ fixed, we compute the posterior responsibility $r_{ik} = P(z_i = k \mid \mathbf{x}_i)$ for each point and component. In the **M-step (Maximization)**, holding responsibilities fixed, we update $\pi_k, \boldsymbol{\mu}_k, \boldsymbol{\Sigma}_k$ using responsibility-weighted sample averages. Each iteration is guaranteed not to decrease the data log-likelihood.
- **Go Deeper:** EM is needed because the latent cluster assignments $z_i$ are unobserved, making direct closed-form MLE of $\ln \sum_k \pi_k \mathcal{N}_k$ intractable.
- **Likely Follow-Up:** Does EM guarantee finding the global maximum likelihood? *Answer:* No, it converges to a local optimum, so we initialize with k-Means and use multiple restarts (`n_init`).
- **Common Trap:** Confusing which step updates the parameters (M-step) vs. which computes latent responsibilities (E-step).
</details>

<details>
<summary>3. [Basic] How do you choose the number of components $K$ in a GMM?</summary>

- **Concise Answer (2–5 sentences):** Since training log-likelihood always increases as you add more Gaussians, use **BIC (Bayesian Information Criterion)** or **AIC (Akaike Information Criterion)**, which add a penalty for the number of free parameters $p$: $\text{BIC} = -2\ln L + p\ln n$. Pick the $K$ that minimizes BIC or AIC (or maximizes held-out validation log-likelihood).
- **Go Deeper:** BIC penalizes complexity more strongly than AIC ($\ln n$ vs. $2$) and tends to select simpler, less-overfit $K$.
- **Likely Follow-Up:** Why can't we use Silhouette Score alone? *Answer:* You can, but BIC/AIC directly leverages GMM's probabilistic likelihood and parameter count.
- **Common Trap:** Picking $K$ that maximizes training log-likelihood.
</details>

<details>
<summary>4. [Intermediate] What is covariance collapse (singularity) in GMM, and how is it prevented?</summary>

- **Concise Answer (2–5 sentences):** If a Gaussian component ends up covering only a single data point (or collinear points), its variance $\sigma_k^2 \to 0$, causing the Gaussian density $\frac{1}{\sqrt{2\pi\sigma^2}}$ at that point to shoot to $\infty$ and the log-likelihood to diverge. It is prevented by adding a small positive constant to the covariance diagonal (`reg_covar`, e.g., $10^{-6}$), using `tied`/`spherical` covariances, or placing a conjugate prior (MAP / Bayesian GMM).
- **Go Deeper:** This is why pure MLE for GMMs is technically ill-posed without variance regularization.
- **Likely Follow-Up:** When is covariance collapse most likely to happen? *Answer:* When $K$ is too large or $d$ is large relative to $n$.
- **Common Trap:** Ignoring `reg_covar` and blaming numerical precision when EM throws a singular matrix error.
</details>

<details>
<summary>5. [Intermediate] Compare the four GMM covariance types: `full`, `tied`, `diag`, and `spherical`.</summary>

- **Concise Answer (2–5 sentences):** `full` gives each component its own unconstrained $d \times d$ covariance matrix (arbitrary ellipses, $O(Kd^2)$ params). `tied` forces all components to share one $d \times d$ covariance matrix (parallel ellipses). `diag` restricts covariances to diagonal matrices (axis-aligned ellipses, $O(Kd)$ params). `spherical` uses a single scalar variance per component (circles, $O(K)$ params).
- **Go Deeper:** When $d$ is high or $n$ is small, `diag` or `tied` prevents overfitting while remaining much more flexible than k-Means.
- **Likely Follow-Up:** Which covariance type has the highest risk of overfitting? *Answer:* `full`.
- **Common Trap:** Always leaving `covariance_type='full'` on high-dimensional small datasets.
</details>

<details>
<summary>6. [Intermediate] How can GMM be used for Anomaly Detection?</summary>

- **Concise Answer (2–5 sentences):** Because a GMM learns a proper probability density $p(\mathbf{x}) = \sum_k \pi_k \mathcal{N}(\mathbf{x} \mid \boldsymbol{\mu}_k, \boldsymbol{\Sigma}_k)$, you can evaluate `score_samples(x)` ($\ln p(\mathbf{x})$) on new points. Points whose log-density falls below a chosen percentile threshold (e.g., bottom 1%) lie in low-probability regions and are flagged as anomalies.
- **Go Deeper:** Unlike distance-to-centroid in k-Means, GMM accounts for cluster covariance (Mahalanobis distance), so points far along a wide axis are penalized less than points off a tight axis.
- **Likely Follow-Up:** What if anomalies are in the training set? *Answer:* Fit on mostly clean data, or set the contamination threshold carefully so isolated anomalies don't pull components.
- **Common Trap:** Using hard cluster assignment `predict()` instead of `score_samples()` for anomaly detection.
</details>

<details>
<summary>7. [Advanced] Why does EM monotonically increase the log-likelihood, and what is the ELBO?</summary>

- **Concise Answer (2–5 sentences):** Direct optimization of $\ln p(\mathbf{X} \mid \theta) = \sum_i \ln \sum_k p(\mathbf{x}_i, z_i=k \mid \theta)$ is hard because the sum is inside the log. By Jensen's inequality, for any distribution $q(z_i)$, $\ln p(\mathbf{X} \mid \theta) \ge \text{ELBO}(q, \theta) = \mathbb{E}_q[\ln p(\mathbf{X}, \mathbf{Z} \mid \theta)] - \mathbb{E}_q[\ln q(\mathbf{Z})]$, with equality when $q(z_i) = p(z_i \mid \mathbf{x}_i, \theta)$. The **E-step** sets $q$ to the exact posterior (making the bound tight), and the **M-step** maximizes the ELBO over $\theta$, guaranteeing $\ln p(\mathbf{X} \mid \theta^{(t+1)}) \ge \ln p(\mathbf{X} \mid \theta^{(t)})$.
- **Go Deeper:** This Evidence Lower Bound (ELBO) perspective also unifies EM with Variational Inference (where $q$ is restricted to a tractable family).
- **Likely Follow-Up:** What is the gap between $\ln p(\mathbf{X} \mid \theta)$ and the ELBO? *Answer:* The KL divergence $\text{KL}(q(\mathbf{Z}) \,\|\, p(\mathbf{Z} \mid \mathbf{X}, \theta)) \ge 0$.
- **Common Trap:** Thinking EM optimizes a convex function (log-likelihood of a mixture is non-convex).
</details>

<details>
<summary>8. [Advanced] Compare GMM vs. Bayesian Gaussian Mixture (`BayesianGaussianMixture` / Dirichlet Process GMM).</summary>

- **Concise Answer (2–5 sentences):** Standard GMM uses MLE/EM and requires choosing $K$ via BIC/AIC, risking overfitting or covariance collapse. Bayesian GMM places priors on weights (Dirichlet), means, and covariances (Wishart) and uses Variational Inference to learn posterior distributions—automatically shrinking unnecessary components' weights $\pi_k \to 0$ so you only need to set an upper bound on $K$.
- **Go Deeper:** Bayesian GMM also naturally avoids covariance collapse because the Wishart prior keeps covariances positive-definite.
- **Likely Follow-Up:** Does Variational Inference scale similarly to EM? *Answer:* Yes, roughly the same per-iteration cost, with slightly more hyperparameters (prior concentration).
- **Common Trap:** Thinking `BayesianGaussianMixture` literally searches over $K=1 \dots \infty$ without needing `n_components` as an upper bound.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** A 1D dataset has $d = 10$ features and $K = 5$ components. How many parameters are in the covariance matrices alone for `full` vs. `diag` covariance?
- **Solution:**
  - `full`: $K \times \frac{d(d+1)}{2} = 5 \times \frac{10 \times 11}{2} = 5 \times 55 = \mathbf{275}$ parameters.
  - `diag`: $K \times d = 5 \times 10 = \mathbf{50}$ parameters.

**Problem 2:** In a 1D GMM with $K=2$, suppose at the end of an E-step on 3 points, component 1's responsibilities are $[0.9, 0.5, 0.1]$. What is $\pi_1^{\text{new}}$?
- **Solution:** $N_1 = 0.9 + 0.5 + 0.1 = 1.5$. $\pi_1^{\text{new}} = \frac{1.5}{3} = \mathbf{0.5}$.

---

## 14. Further Reading
- [Scikit-Learn Gaussian Mixture Models Documentation](https://scikit-learn.org/stable/modules/mixture.html)
- [Bishop — Pattern Recognition and Machine Learning, Chapter 9 (Mixture Models and EM)](https://www.microsoft.com/en-us/research/publication/pattern-recognition-machine-learning/)

---
**Navigation:** [Previous: DBSCAN](./02-dbscan.md) | [Module Index](./README.md) | [Next: Anomaly Detection](./04-anomaly-detection.md)
