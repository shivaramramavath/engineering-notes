# Machine Learning Study Roadmaps (`ROADMAP.md`)

> Three structured paths through `05-ai/machine-learning/` depending on your starting point and goal. All paths follow the core rule: **read the shared toolkit once, then use the model instruction cards**.

```mermaid
flowchart LR
    P0["00 Setup & 01 Foundations"] --> P1["02 Preprocessing & 03 Registry"]
    P1 --> P2["04-05 Core Supervised Cards"]
    P2 --> P3["14 Evaluation & 15 Tuning"]
    P3 --> P4["16 Explainability & 17 MLOps"]
    P4 --> P5["18 Workflows & 20 Cheatsheets"]
```

---

## Path 1: Beginner (Foundations → Core Tabular → Evaluation)

- **Target Audience:** Engineers new to ML with basic Python (`01-languages/python/`) and SQL (`01-languages/sql/`).
- **Estimated Time:** **25–35 hours** (4–6 weeks at ~6 hrs/week).
- **Goal:** Frame ML problems cleanly, prevent data leakage, train core supervised models, and evaluate them honestly.

| Stage | Modules | Est. Time | Outcome |
| :-: | :--- | :---: | :--- |
| 1 | [`00-setup/`](./00-setup/README.md) & [`01-foundations/`](./01-foundations/README.md) | 5–7 hrs | Understand bias-variance, loss functions, regularization, and problem framing |
| 2 | [`02-preprocessing-toolkit/`](./02-preprocessing-toolkit/README.md) (notes `00`–`06`, `13`–`15`) | 6–8 hrs | Build leak-free `ColumnTransformer` pipelines and proper train/val/test splits |
| 3 | [`03-model-registry/`](./03-model-registry/README.md) | 2 hrs | Learn `get_model()` and the algorithm chooser |
| 4 | [`04-regression-models/`](./04-regression-models/README.md) (Linear, Ridge, Lasso, Decision Tree, Random Forest) | 4–5 hrs | Master linear baselines and tree-based regression |
| 5 | [`05-classification-models/`](./05-classification-models/README.md) (Dummy, Logistic, KNN, Decision Tree, Random Forest) | 4–5 hrs | Master probabilistic vs margin/tree classification |
| 6 | [`14-evaluation-toolkit/`](./14-evaluation-toolkit/README.md) & [`13-postprocessing-toolkit/`](./13-postprocessing-toolkit/README.md) (calibration, thresholds) | 4–6 hrs | Pick task-appropriate metrics, baselines, and decision thresholds |
| 7 | [`18-workflows/`](./18-workflows/README.md) (Tabular classification & regression workflows) | 2 hrs | Run complete end-to-end experiments in <= 25 lines |

---

## Path 2: Tabular Practitioner (Production Toolkit → Ensembles → Tuning, Explainability & MLOps)

- **Target Audience:** Practitioners who know ML basics and want production-grade tabular modeling, GBDTs, calibration, and serving.
- **Estimated Time:** **30–40 hours** (4–6 weeks at ~7 hrs/week).
- **Goal:** Ship calibrated, explainable, drift-monitored gradient-boosted and specialized models.

| Stage | Modules | Est. Time | Outcome |
| :-: | :--- | :---: | :--- |
| 1 | [`02-preprocessing-toolkit/`](./02-preprocessing-toolkit/README.md) (`07`–`15`) & [`03-model-registry/`](./03-model-registry/README.md) | 5–6 hrs | Feature engineering, imbalance handling, and custom registry extensions |
| 2 | [`04-regression-models/`](./04-regression-models/README.md) & [`05-classification-models/`](./05-classification-models/README.md) (XGBoost, LightGBM, CatBoost, ElasticNet, SVM) | 6–8 hrs | Deep fluency in GBDT hyperparameters, native NaN/categoricals, and regularization |
| 3 | [`06-clustering-models/`](./06-clustering-models/README.md), [`07-dimensionality-reduction-models/`](./07-dimensionality-reduction-models/README.md), [`08-anomaly-detection-models/`](./08-anomaly-detection-models/README.md) | 5–7 hrs | Segmentation, embeddings/PCA/UMAP, and unsupervised anomaly detection |
| 4 | [`10-time-series-models/`](./10-time-series-models/README.md) & [`09-recommenders-and-association/`](./09-recommenders-and-association/README.md) | 4–5 hrs | Leakage-free time-series lag features, ETS/ARIMA, and collaborative filtering |
| 5 | [`15-tuning-and-selection/`](./15-tuning-and-selection/README.md) & [`14-evaluation-toolkit/`](./14-evaluation-toolkit/README.md) | 4–5 hrs | Optuna search, nested CV, early stopping, and statistical model comparison |
| 6 | [`13-postprocessing-toolkit/`](./13-postprocessing-toolkit/README.md) & [`16-explainability-and-fairness/`](./16-explainability-and-fairness/README.md) | 4–5 hrs | Platt/isotonic calibration, prediction intervals, SHAP, PDP/ICE, and fairness checks |
| 7 | [`17-saving-serving-and-monitoring/`](./17-saving-serving-and-monitoring/README.md) & [`18-workflows/`](./18-workflows/README.md) | 3–4 hrs | `skops`/ONNX export, FastAPI serving pointer, PSI/KS drift, and retraining triggers |

---

## Path 3: Interview-Focused (Theory, Pitfalls, Comparisons & Rapid Recall)

- **Target Audience:** Candidates preparing for ML Engineer or Applied Data Scientist interviews.
- **Estimated Time:** **15–20 hours** (2–3 weeks intensive).
- **Goal:** Internalize trade-offs, mathematical objectives, failure modes, and system-design patterns.

| Stage | Modules | Est. Time | Outcome |
| :-: | :--- | :---: | :--- |
| 1 | [`01-foundations/`](./01-foundations/README.md) | 3–4 hrs | Bias-variance decomposition, L1 vs L2 geometry, MLE/MAP, gradient descent variants |
| 2 | [`20-cheatsheets/`](./20-cheatsheets/README.md) | 2–3 hrs | Algorithm chooser, data-requirements matrix, formulas, and hyperparameter priorities |
| 3 | Model Cards (`04`–`08`, `10`–`11`) — focus on **Sections 1, 8, 9, 10** (Objective, Pitfalls, Comparisons, Interview Q&A) | 5–6 hrs | Rapidly compare Logistic vs SVM vs RF vs GBDT, k-Means vs DBSCAN vs GMM, PCA vs t-SNE/UMAP |
| 4 | [`02-preprocessing-toolkit/15-common-preprocessing-mistakes.md`](./02-preprocessing-toolkit/15-common-preprocessing-mistakes.md) & [`14-evaluation-toolkit/05-evaluation-pitfalls.md`](./14-evaluation-toolkit/05-evaluation-pitfalls.md) | 2 hrs | Spot leakage, target encoding traps, and metric mismatches under pressure |
| 5 | [`16-explainability-and-fairness/`](./16-explainability-and-fairness/README.md) & [`17-saving-serving-and-monitoring/`](./17-saving-serving-and-monitoring/README.md) | 2 hrs | SHAP vs permutation importance, calibration, data/concept drift, and serving trade-offs |
| 6 | [`19-interview/`](./19-interview/README.md) | 2–3 hrs | Drill structured Q&A across theory, coding, and ML system design |

---

## Optional Deep-Dive Modules
- **Neural Networks:** [`11-neural-network-models/`](./11-neural-network-models/README.md) (PyTorch training loop, MLP, CNN, RNN/LSTM, Tabular DL, Autoencoder)
- **Reinforcement Learning:** [`12-reinforcement-learning-models/`](./12-reinforcement-learning-models/README.md) (Bandits, Q-Learning, DQN, REINFORCE, PPO)

---

**Navigation:** [Track README](./README.md) | [Track Index](./INDEX.md) | [Glossary](./GLOSSARY.md) | [Contributing](./CONTRIBUTING.md)
