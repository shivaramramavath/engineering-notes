# Machine Learning Track Index (`INDEX.md`)

> Complete navigation index for `05-ai/machine-learning/` (`00`–`20`), key `ml_toolkit` notes, workflows, and root documentation.

---

## Root Documentation

- [Track Overview (`README.md`)](./README.md) — How to use the track, verified baseline, cross-links
- [Learning Roadmaps (`ROADMAP.md`)](./ROADMAP.md) — Beginner, Tabular Practitioner, and Interview-Focused paths
- [ML Glossary (`GLOSSARY.md`)](./GLOSSARY.md) — A–Z definitions of 60+ core ML concepts
- [Contributing Guide (`CONTRIBUTING.md`)](./CONTRIBUTING.md) — Authoring rules, templates, and scratch verification
- [Track Conventions (`ML_CONVENTIONS.md`)](./ML_CONVENTIONS.md) — Write-once toolkit & <= 5-line card standards
- [Verified Facts (`ML_FACTS.md`)](./ML_FACTS.md) — Pinned library versions and official documentation URLs

---

## All Modules (`00`–`20`)

### Foundations & Toolkit Core (`00`–`03`)
- **00 — Setup:** [`00-setup/README.md`](./00-setup/README.md)
  - [What Is ML & the Landscape](./00-setup/00-what-is-ml-and-the-landscape.md)
  - [Workflow & Problem Framing](./00-setup/01-workflow-and-problem-framing.md)
  - [Environment & Project Layout](./00-setup/02-environment-and-project-layout.md)
  - [How to Read a Model Card](./00-setup/03-how-to-read-a-model-card.md)
  - [Toolkit Installation & Overview](./00-setup/04-toolkit-installation-and-overview.md)
- **01 — Foundations:** [`01-foundations/README.md`](./01-foundations/README.md) (Theory: bias-variance, loss functions, regularization, optimization, generalization)
- **02 — Preprocessing Toolkit (`ml_toolkit`):** [`02-preprocessing-toolkit/README.md`](./02-preprocessing-toolkit/README.md)
  - [Config & Project Conventions (`config.py`)](./02-preprocessing-toolkit/00-config-and-project-conventions.md)
  - [Loading & Validating Data (`data_io.py`)](./02-preprocessing-toolkit/01-loading-and-validating-data.md)
  - [Splitting Strategies (`splits.py`)](./02-preprocessing-toolkit/02-splitting-strategies.md)
  - [Missing Values](./02-preprocessing-toolkit/03-missing-values.md) · [Outliers](./02-preprocessing-toolkit/04-outliers.md) · [Scaling & Transforms](./02-preprocessing-toolkit/05-scaling-and-transforms.md) · [Encoding Categoricals](./02-preprocessing-toolkit/06-encoding-categoricals.md)
  - [Feature Engineering](./02-preprocessing-toolkit/07-feature-engineering.md) · [Feature Selection](./02-preprocessing-toolkit/08-feature-selection.md) · [Imbalanced Data](./02-preprocessing-toolkit/09-imbalanced-data.md)
  - [Building Pipelines with `ColumnTransformer` (`preprocess.py`)](./02-preprocessing-toolkit/13-building-pipelines-with-columntransformer.md)
  - [Which Model Needs Which Preprocessing](./02-preprocessing-toolkit/14-which-model-needs-which-preprocessing.md) · [Common Preprocessing Mistakes](./02-preprocessing-toolkit/15-common-preprocessing-mistakes.md)
- **03 — Model Registry (`ml_toolkit`):** [`03-model-registry/README.md`](./03-model-registry/README.md)
  - [The Model Zoo Registry & Defaults (`model_zoo.py`)](./03-model-registry/00-the-model-zoo-registry-and-defaults.md)
  - [Adding a Model to the Registry (`pipeline.py`)](./03-model-registry/01-adding-a-model-to-the-registry.md)
  - [Model Selection Guide & Algorithm Chooser](./03-model-registry/02-model-selection-guide-and-algorithm-chooser.md)

### Model Instruction Cards (`04`–`12`)
- **04 — Regression Models:** [`04-regression-models/README.md`](./04-regression-models/README.md) (Linear, Ridge, Lasso, ElasticNet, SVR, Decision Tree, Random Forest, Extra Trees, Gradient Boosting, XGBoost, LightGBM)
- **05 — Classification Models:** [`05-classification-models/README.md`](./05-classification-models/README.md) (Logistic Regression, Naive Bayes, KNN, SVC, Decision Tree, Random Forest, Extra Trees, Gradient Boosting, XGBoost, LightGBM, CatBoost, Dummy/Baseline)
- **06 — Clustering Models:** [`06-clustering-models/README.md`](./06-clustering-models/README.md) (k-Means, MiniBatch k-Means, DBSCAN, HDBSCAN, Agglomerative, Gaussian Mixture Models)
- **07 — Dimensionality Reduction:** [`07-dimensionality-reduction-models/README.md`](./07-dimensionality-reduction-models/README.md) (PCA, TruncatedSVD, t-SNE, UMAP, LDA, Kernel PCA)
- **08 — Anomaly Detection:** [`08-anomaly-detection-models/README.md`](./08-anomaly-detection-models/README.md) (Isolation Forest, Local Outlier Factor, One-Class SVM, Elliptic Envelope, Reconstruction Autoencoder)
- **09 — Recommenders & Association:** [`09-recommenders-and-association/README.md`](./09-recommenders-and-association/README.md) (User/Item Collaborative Filtering, Matrix Factorization, Content-Based, Association Rules)
- **10 — Time-Series Models:** [`10-time-series-models/README.md`](./10-time-series-models/README.md) (Seasonal Naive, Exponential Smoothing/ETS, ARIMA/SARIMA, Prophet, Tabular Lagged GBDT)
- **11 — Neural Network Models:** [`11-neural-network-models/README.md`](./11-neural-network-models/README.md) (Shared PyTorch Training Loop + MLP, CNN, RNN/LSTM, Tabular Deep Learning, Autoencoder)
- **12 — Reinforcement Learning:** [`12-reinforcement-learning-models/README.md`](./12-reinforcement-learning-models/README.md) (Multi-Armed Bandits, Tabular Q-Learning, DQN, Policy Gradient/REINFORCE, PPO)

### Postprocessing, Evaluation, Tuning, Explainability & MLOps (`13`–`17`)
- **13 — Postprocessing Toolkit (`ml_toolkit`):** [`13-postprocessing-toolkit/README.md`](./13-postprocessing-toolkit/README.md)
  - [Predictions to Outputs (`postprocess.py`)](./13-postprocessing-toolkit/00-predictions-to-outputs.md) · [Probability Calibration](./13-postprocessing-toolkit/02-probability-calibration.md) · [Threshold Selection](./13-postprocessing-toolkit/03-threshold-selection.md) · [Confidence & Prediction Intervals](./13-postprocessing-toolkit/05-confidence-and-prediction-intervals.md) · [Output Schemas for APIs](./13-postprocessing-toolkit/09-output-schemas-for-apis.md) · [Error Analysis](./13-postprocessing-toolkit/10-error-analysis.md)
- **14 — Evaluation Toolkit (`ml_toolkit`):** [`14-evaluation-toolkit/README.md`](./14-evaluation-toolkit/README.md)
  - [Metrics by Task (`evaluate.py`)](./14-evaluation-toolkit/00-metrics-by-task.md) · [Baselines & Sanity Checks](./14-evaluation-toolkit/01-baselines-and-sanity-checks.md) · [Cross-Validation Recipes](./14-evaluation-toolkit/02-cross-validation-recipes.md) · [Learning & Validation Curves](./14-evaluation-toolkit/03-learning-and-validation-curves.md) · [Statistical Comparison](./14-evaluation-toolkit/04-statistical-comparison-of-models.md) · [Evaluation Pitfalls](./14-evaluation-toolkit/05-evaluation-pitfalls.md)
- **15 — Tuning & Selection (`ml_toolkit`):** [`15-tuning-and-selection/README.md`](./15-tuning-and-selection/README.md)
  - [Grid, Random & Optuna Search (`tune.py`)](./15-tuning-and-selection/00-grid-random-and-optuna-search.md) · [Nested Cross-Validation](./15-tuning-and-selection/01-nested-cross-validation.md) · [Early Stopping](./15-tuning-and-selection/02-early-stopping.md) · [Tuning Priorities per Model Family](./15-tuning-and-selection/03-tuning-priorities-per-model-family.md) · [Experiment Tracking](./15-tuning-and-selection/04-experiment-tracking.md)
- **16 — Explainability & Fairness (`ml_toolkit`):** [`16-explainability-and-fairness/README.md`](./16-explainability-and-fairness/README.md)
  - [Permutation Importance (`explain.py`)](./16-explainability-and-fairness/00-permutation-importance.md) · [SHAP](./16-explainability-and-fairness/01-shap.md) · [PDP & ICE](./16-explainability-and-fairness/02-pdp-and-ice.md) · [Fairness Metrics & Checks](./16-explainability-and-fairness/03-fairness-metrics-and-checks.md) · [Model Cards & Documentation](./16-explainability-and-fairness/04-model-cards-and-documentation.md)
- **17 — Saving, Serving & Monitoring (`ml_toolkit`):** [`17-saving-serving-and-monitoring/README.md`](./17-saving-serving-and-monitoring/README.md)
  - [Saving & Loading Safely (`persist.py`)](./17-saving-serving-and-monitoring/00-saving-and-loading-safely.md) · [ONNX Export](./17-saving-serving-and-monitoring/01-onnx-export.md) · [Serving with FastAPI Pointer](./17-saving-serving-and-monitoring/02-serving-with-fastapi-pointer.md) · [Batch Scoring](./17-saving-serving-and-monitoring/03-batch-scoring.md) · [Drift Monitoring (`monitor.py`)](./17-saving-serving-and-monitoring/04-drift-monitoring.md) · [Retraining Triggers](./17-saving-serving-and-monitoring/05-retraining-triggers.md)

### Synthesis, Interviews & Quick Reference (`18`–`20`)
- **18 — Workflows:** [`18-workflows/README.md`](./18-workflows/README.md) (End-to-end <= 25-line `ml_toolkit` workflows for classification, regression, clustering, anomaly detection, and time series)
- **19 — Interview:** [`19-interview/README.md`](./19-interview/README.md) (Curated ML interview Q&A bank across theory, modeling, and system design)
- **20 — Cheatsheets:** [`20-cheatsheets/README.md`](./20-cheatsheets/README.md) (Algorithm chooser, data-requirements matrix, formulas, hyperparameters, and common errors)

---

**Navigation:** [Track README](./README.md) | [Roadmap](./ROADMAP.md) | [Glossary](./GLOSSARY.md) | [Contributing](./CONTRIBUTING.md)
