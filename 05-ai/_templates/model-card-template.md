# [Model / Algorithm Name] (Model Card)

> [One-line summary: what family this model belongs to, its core inductive bias, and its primary use case.]

| Metadata | Value |
| :--- | :--- |
| **Category** | [Supervised (Regression/Classification) / Unsupervised / Ensemble / Time-Series / Dimensionality Reduction] |
| **Level** | [Beginner / Intermediate / Advanced] |
| **Prerequisites** | [Link to toolkit / foundations notes] |
| **Time to Read** | [15–25 minutes] |
| **Status** | [Complete / Draft (unverified: <reason>)] |
| **Library Baseline** | [e.g. scikit-learn 1.x / XGBoost 2.x / LightGBM 4.x / Python 3.12+] |

---

## Table of Contents
1. [What It Is](#1-what-it-is)
2. [When to Use (and When NOT to Use)](#2-when-to-use-and-when-not-to-use)
3. [Data It Needs (Inputs & Preprocessing)](#3-data-it-needs-inputs--preprocessing)
4. [How to Use It (Toolkit Call)](#4-how-to-use-it-toolkit-call)
5. [What It Produces (Outputs & Artifacts)](#5-what-it-produces-outputs--artifacts)
6. [Key Hyperparameters](#6-key-hyperparameters)
7. [Evaluation & Diagnostics](#7-evaluation--diagnostics)
8. [Pitfalls & Failure Modes](#8-pitfalls--failure-modes)
9. [Comparison with Nearest Alternatives](#9-comparison-with-nearest-alternatives)
10. [Interview Questions](#10-interview-questions)
11. [Further Reading](#11-further-reading)

---

## 1. What It Is
- **Core Idea:** [Plain-English intuition first, followed by mathematical objective / loss function.]
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    X[Input Features X] --> M[Model Objective / Split / Optimization]
    M --> P[Learned Parameters / Structure]
    P --> Y[Prediction / Score]
```

- **Complexity:** Training $O(\dots)$, Inference $O(\dots)$, Memory $O(\dots)$.

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - [Condition 1]
  - [Condition 2]
- **Avoid When:**
  - [Condition 1]
  - [Condition 2]

---

## 3. Data It Needs (Inputs & Preprocessing)
> Preprocessing pipelines live in the shared toolkit (`[Preprocessing Toolkit Note]`) — do not duplicate boilerplate here.

| Requirement | Detail | Toolkit Helper |
| :--- | :--- | :--- |
| **Feature Scaling** | [Required / Not required] | `[scaler_helper]` |
| **Missing Values** | [Supported natively / Must impute] | `[imputer_helper]` |
| **Categorical Encoding** | [One-hot / Ordinal / Native] | `[encoder_helper]` |
| **Outlier Sensitivity** | [High / Moderate / Low] | `[clip/robust helper]` |
| **Minimum Sample Regime** | [Small / Medium / Large] | — |

---

## 4. How to Use It (Toolkit Call)
> **Rule:** At most one 5-line call using the shared model registry / evaluation toolkit (`[Model Registry Toolkit]`).

```python
# model_call.py — uses shared toolkit from ../01-toolkit/
from ml_toolkit import run_experiment
result = run_experiment("model_key", dataset="dataset_name", params={"param": "value"})
print(result.summary())
```

**Observed Output (scratch-verified):**
```text
[Exact metric summary from scratch run]
```

---

## 5. What It Produces (Outputs & Artifacts)
- **Predictions:** [Point estimates, class labels, probabilities (`predict_proba`), or cluster assignments.]
- **Learned Artifacts:** [Coefficients `coef_`, feature importances, support vectors, tree rules.]
- **Calibration / Uncertainty:** [Whether probabilities are well-calibrated or require Platt/Isotonic calibration.]

---

## 6. Key Hyperparameters

| Parameter | Role | Default | Effect of Increasing | Tuning Guidance |
| :--- | :--- | :--- | :--- | :--- |
| `[param_1]` | ... | ... | ... | ... |
| `[param_2]` | ... | ... | ... | ... |
| `[param_3]` | ... | ... | ... | ... |

---

## 7. Evaluation & Diagnostics
- **Primary Metrics:** [Link to shared evaluation toolkit note]
- **Diagnostic Checks:** [Residual plots, learning curves, calibration curve, SHAP/permutation importance.]

---

## 8. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| [Pitfall 1] | ... | ... | ... |
| [Pitfall 2] | ... | ... | ... |
| [Pitfall 3] | ... | ... | ... |
| [Pitfall 4] | ... | ... | ... |

---

## 9. Comparison with Nearest Alternatives

| Dimension | [This Model] | [Alternative A] | [Alternative B] |
| :--- | :--- | :--- | :--- |
| **Interpretability** | ... | ... | ... |
| **Non-linear Boundaries** | ... | ... | ... |
| **Training Speed** | ... | ... | ... |
| **Missing/Categorical Handling** | ... | ... | ... |

---

## 10. Interview Questions

<details>
<summary>1. [Basic] [Question]</summary>

- **Concise Answer:** ...
- **Go Deeper:** ...
- **Common Trap:** ...
</details>

<details>
<summary>2. [Intermediate] [Question]</summary>

- **Concise Answer:** ...
- **Go Deeper:** ...
- **Common Trap:** ...
</details>

<details>
<summary>3. [Advanced] [Question]</summary>

- **Concise Answer:** ...
- **Go Deeper:** ...
- **Common Trap:** ...
</details>

---

## 11. Further Reading
- [Official Documentation](https://example.com)

---

**Navigation:** [Prev: ...](./...) | [Track Index](./README.md) | [Next: ...](./...)
