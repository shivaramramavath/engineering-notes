# Model Cards & Production Documentation

> Standardized model transparency following Mitchell et al. (2019): intended use, out-of-scope warnings, disaggregated subgroup evaluation, ethical considerations, and known limitations.

| Metadata | Value |
| :--- | :--- |
| **Level** | Beginner–Intermediate |
| **Prerequisites** | [03 Fairness Metrics and Checks](./03-fairness-metrics-and-checks.md), [Module 14: Evaluation Toolkit](../14-evaluation-toolkit/README.md) |
| **Time to Read** | 12 minutes |
| **Status** | Complete |
| **Version Baseline** | Mitchell et al. (2019) Model Cards specification |

---

## Table of Contents
1. [What & Why](#1-what--why)
2. [Core Concepts](#2-core-concepts)
3. [How It Works Internally](#3-how-it-works-internally)
4. [Interfaces & Abstractions](#4-interfaces--abstractions)
5. [Minimal Verified Example](#5-minimal-verified-example)
6. [Edge Cases & Pitfalls](#6-edge-cases--pitfalls)
7. [Best Practices](#7-best-practices)
8. [When to Use & Comparison](#8-when-to-use--comparison)
9. [Production Notes (Caching, Queues & Observability)](#9-production-notes-caching-queues--observability)
10. [Interview Questions](#10-interview-questions)
11. [Practice Exercises](#11-practice-exercises)
12. [Summary & Cheat Sheet](#12-summary--cheat-sheet)
13. [Further Reading](#13-further-reading)

---

## 1. What & Why
- **Definition:** A **Model Card** (Mitchell et al., 2019) is a short, structured documentation artifact accompanying a trained ML model that discloses its intended use cases, evaluation metrics across disaggregated demographic/environmental subgroups, training data provenance, ethical considerations, and failure modes.
- **Problem Statement:** Models deployed with only a single headline metric (e.g., `ROC-AUC = 0.91`) are routinely misused outside their training domain or deployed with invisible subgroup failures.
- **Real-World Relevance:** Enterprise model governance, EU AI Act / financial model-risk management (SR 11-7), and open-source model hubs (Hugging Face, Kaggle) rely on Model Cards as the primary contract between model builders and downstream consumers.

---

## 2. Core Concepts
- **The 9 Standard Sections of a Mitchell et al. Model Card:**

| Section | What It Documents | Key Question Answered |
| :--- | :--- | :--- |
| **1. Model Details** | Owner, version, date, architecture, license, citation | *What exact artifact is this?* |
| **2. Intended Use** | Primary use cases, primary users, **out-of-scope uses** | *Where is it safe—and unsafe—to use?* |
| **3. Factors** | Demographic groups, environmental conditions, instrumentation | *Which slices could behave differently?* |
| **4. Metrics** | Performance measures, decision thresholds, variation approaches | *How is success/harm measured?* |
| **5. Evaluation Data** | Datasets, motivation, preprocessing of test splits | *What data backs the claims?* |
| **6. Training Data** | Data sources, sampling, known biases/gaps | *What did the model learn from?* |
| **7. Quantitative Analyses** | Unitary + **intersectional** disaggregated metrics | *How does it perform on each subgroup?* |
| **8. Ethical Considerations** | Sensitive data, human-in-the-loop, risk mitigation | *What harms could arise and how are they mitigated?* |
| **9. Caveats & Recommendations** | Known limitations, untested regimes, monitoring needs | *What should operators watch out for?* |

- **Mental Model:** A Model Card is the **nutrition label and safety datasheet** for a trained model—it does not replace code tests, it documents *fitness for purpose* and *known failure boundaries*.

---

## 3. How It Works Internally
In a mature ML platform, Model Cards are **semi-automated**: static sections (intended use, ethical risks, out-of-scope warnings) are authored by the ML engineer and domain stakeholder, while quantitative sections (overall metrics, calibration error, subgroup TPR/FPR tables, top permutation/SHAP features) are populated automatically from the CI evaluation pipeline at model registration time.

```mermaid
flowchart LR
    A[Trained Model Artifact] --> B[CI Evaluation Pipeline]
    B --> C["Overall Metrics + Subgroup Table (03)"]
    B --> D["Top Features / Calibration (00, 13)"]
    E[Human-Authored Context: Intended Use, Limitations] --> F[Versioned Model Card .md / .json]
    C --> F
    D --> F
```

---

## 4. Interfaces & Abstractions
- **Toolkit Integration:**
  - Overall metrics come from [`ml_toolkit/evaluate.py`](../14-evaluation-toolkit/00-metrics-by-task.md).
  - Global feature importances come from [`ml_toolkit/explain.py`](./00-permutation-importance.md).
  - Subgroup fairness slices follow [03 Fairness Metrics and Checks](./03-fairness-metrics-and-checks.md).
  - The Model Card file is stored and versioned alongside the serialized model bundle (covered in Module 17: Persistence & Monitoring).

---

## 5. Minimal Verified Example
> **Setup:** Structural template of a production Model Card (Markdown artifact; no Python execution required).

```markdown
# Model Card: Credit Default Risk Classifier (v2.3.0)

## 1. Model Details
- **Owner:** Credit Risk ML Team | **Date:** 2026-12-14 | **Type:** Calibrated HistGradientBoostingClassifier
- **Version:** `2.3.0` (git sha `a1b2c3d`, trained on `credit_train_2026q3`)

## 2. Intended Use
- **Primary Use:** Assist underwriters by ranking consumer loan applications (12-month default probability).
- **Out-of-Scope:** Fully automated rejections without human review; commercial/corporate loans; applicants outside US jurisdictions.

## 3. Factors & Metrics
- **Factors Audited:** Age bracket (`<25`, `25–54`, `55+`), region (`urban`, `rural`).
- **Metrics:** PR-AUC, Brier Score (calibration), TPR (Equal Opportunity), FPR at threshold `0.35`.

## 4. Quantitative Analyses (Disaggregated Held-Out Test, n=12,400)
| Subgroup | n | PR-AUC | Brier | TPR @ 0.35 | FPR @ 0.35 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Overall | 12,400 | 0.642 | 0.081 | 0.78 | 0.09 |
| Age `<25` | 1,120 | 0.598 | 0.094 | 0.72 | 0.13 |
| Age `25–54` | 8,450 | 0.651 | 0.078 | 0.79 | 0.08 |
| Age `55+` | 2,830 | 0.635 | 0.082 | 0.77 | 0.09 |

## 5. Caveats & Limitations
- Lower recall and higher FPR on `Age <25` due to thinner credit history; applications in this slice route to manual underwriting review.
- Performance degrades if macroeconomic unemployment shifts >2% from training window; retrain quarterly.
```

**Observed Output:**
```text
N/A (documentation artifact template; quantitative fields populated from CI evaluation outputs)
```

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| **Writing a Model Card once and never updating it** | Treated as a one-off compliance checkbox | Card describes v1.0 while v2.4 is in production | Auto-generate quantitative tables in CI and gate promotion on matching `model_version` |
| **Reporting only aggregate metrics** | Hides subgroup regressions | High overall AUC masks poor minority recall | Mandate disaggregated subgroup table in Section 7 |
| **Omitting "Out-of-Scope Uses"** | Teams assume consumers know model boundaries | Downstream team repurposes churn model for credit pricing | Explicitly list forbidden/untested domains in Intended Use |
| **Missing dataset provenance** | Training data snapshot ID not recorded | Cannot reproduce or audit biased predictions months later | Record dataset hash, date range, and known sampling gaps |

---

## 7. Best Practices
- Keep Model Cards **short (1–2 pages)**, scannable, and co-located with the model artifact in version control or the model registry.
- Always include **at least one explicit out-of-scope use** and **at least one known limitation**.
- Auto-populate **Quantitative Analyses** directly from your evaluation pipeline so numbers cannot drift from actual test results.
- Include **intersectional slices** (e.g., `Age <25` × `Rural`) whenever sample size permits ($n \ge 100$).

---

## 8. When to Use & Comparison

| Artifact | Primary Focus | Audience | Scope |
| :--- | :--- | :--- | :--- |
| **Model Card (Mitchell et al.)** | Model behavior, intended use, subgroup performance, limitations | Product, compliance, downstream engineers, auditors | Single trained model version |
| **Datasheet for Datasets (Gebru et al.)** | Data collection, consent, labeling, composition, biases | ML engineers, data governance, legal | Training/evaluation dataset |
| **Algorithm Instruction Card** (e.g., Modules 04–12) | How an algorithm family works, hyperparameters, data requirements | ML practitioners learning/selecting models | General algorithm class |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Caching:** Serve rendered Model Card metadata from the model registry UI/API with immutable `model_version` cache keys.
- **Background Work:** Generate updated Model Card quantitative tables automatically in post-training CI/CD pipelines before human sign-off.
- **Telemetry:** Link live production drift dashboards (accuracy, calibration, subgroup TPR/FPR) back to the Model Card's baseline table so operators can spot divergence at a glance.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] What is a Model Card (Mitchell et al., 2019), and why are aggregate metrics insufficient?</summary>

- **Concise Answer:** A Model Card is a structured transparency document describing a model's intended uses, out-of-scope warnings, training/evaluation data, subgroup performance, and limitations. Aggregate metrics hide disparities across demographic or operational slices where a model may fail silently.
- **Go Deeper:** Disaggregated evaluation (unitary and intersectional) is the core quantitative requirement of Mitchell et al.'s specification.
- **Common Trap:** Treating a Model Card as marketing copy that only highlights strengths instead of documenting limitations and out-of-scope risks.
</details>

<details>
<summary>2. [Intermediate] How do Model Cards complement Datasheets for Datasets?</summary>

- **Concise Answer:** Datasheets (Gebru et al.) document the *data*—how it was collected, labeled, consented, and where gaps exist. Model Cards document the *trained model*—its objective, threshold, subgroup error rates, and safe deployment boundaries. Together they provide end-to-end lineage.
- **Go Deeper:** In Section 6 of a Model Card ("Training Data"), you typically link directly to the dataset's Datasheet.
- **Common Trap:** Duplicating full dataset collection histories inside every Model Card instead of linking to a versioned Datasheet.
</details>

<details>
<summary>3. [Intermediate] How do you prevent Model Cards from going stale in production?</summary>

- **Concise Answer:** Automate the quantitative sections (overall metrics, calibration, subgroup tables, feature importances) inside the CI/CD training pipeline, tie the card to the immutable `model_version` / git SHA, and block model-registry promotion if the card is missing or stale.
- **Go Deeper:** Only the qualitative sections (intended use, ethical considerations) require human review when the product scope changes.
- **Common Trap:** Keeping Model Cards in an unversioned wiki page disconnected from the model registry.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Identify Missing Governance Information</summary>

- **Task:** A teammate hands you a model summary that says: *"XGBoost fraud detector, 99.1% accuracy on 2025 transactions, ready for global rollout."* List 4 critical Model Card items missing from this summary.
- **Solution:**
```text
1. Intended Use & Out-of-Scope: Global rollout includes regions/currencies potentially absent from 2025 training data.
2. Metrics & Threshold: Accuracy is misleading on imbalanced fraud data; need PR-AUC, calibration, and FPR/TPR at the chosen threshold.
3. Disaggregated Subgroup Analyses: Performance across regions, card tiers, or transaction sizes is unknown.
4. Caveats & Monitoring: Concept drift expectations (fraud tactics evolve) and human-review fallback procedures are missing.
```
</details>

---

## 12. Summary & Cheat Sheet
- **Core Purpose:** Document *where* a model works, *where* it fails, and *how* it performs across subgroups.
- **Must-Have Sections:** Model Details, Intended Use (+ Out-of-Scope), Factors & Metrics, Disaggregated Quantitative Analyses, Ethical Considerations, Caveats & Limitations.
- **Automation:** Populate metrics and subgroup tables from CI; version alongside the model artifact.

---

## 13. Further Reading
- [Mitchell et al. (2019): Model Cards for Model Reporting](https://arxiv.org/abs/1810.03993)
- [Gebru et al. (2018): Datasheets for Datasets](https://arxiv.org/abs/1803.09010)
- [Hugging Face Model Card Guide](https://huggingface.co/docs/hub/model-cards)

---

**Navigation:** [Prev: 03 Fairness Metrics and Checks](./03-fairness-metrics-and-checks.md) | [Module Index](./README.md) | [Next: Module 17 Persistence & Monitoring](../17-saving-serving-and-monitoring/README.md)
