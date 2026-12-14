# Machine Learning Track Plan (`ML_PLAN.md`)

> Full module tree (`00`–`20`), batch schedule by priority, and cross-link map.

## 1. Target Modules (`00`–`20`)
- `00-setup/` (5 notes)
- `01-foundations/` (9 theory-only notes)
- `02-preprocessing-toolkit/` (16 notes — `ml_toolkit` `config.py`, `data_io.py`, `splits.py`, `preprocess.py`)
- `03-model-registry/` (3 notes — `ml_toolkit` `model_zoo.py`, `pipeline.py`)
- `04-regression-models/` (11 model cards)
- `05-classification-models/` (12 model cards)
- `06-clustering-models/` (6 model cards)
- `07-dimensionality-reduction-models/` (6 model cards)
- `08-anomaly-detection-models/` (5 model cards)
- `09-recommenders-and-association/` (4 model cards)
- `10-time-series-models/` (5 model cards)
- `11-neural-network-models/` (6 notes: 1 shared PyTorch training-loop toolkit + 5 cards)
- `12-reinforcement-learning-models/` (5 cards)
- `13-postprocessing-toolkit/` (11 notes — `ml_toolkit` `postprocess.py`)
- `14-evaluation-toolkit/` (6 notes — `ml_toolkit` `evaluate.py`)
- `15-tuning-and-selection/` (5 notes — `ml_toolkit` `tune.py`)
- `16-explainability-and-fairness/` (5 notes — `ml_toolkit` `explain.py`)
- `17-saving-serving-and-monitoring/` (6 notes — `ml_toolkit` `persist.py`, `monitor.py`)
- `18-workflows/` (6 workflow notes, <= 25 lines each)
- `19-interview/` (interview Q&A bank)
- `20-cheatsheets/` (algorithm chooser, data-requirements matrix, formulas, hyperparameters, errors)
- Root docs: `README.md`, `INDEX.md`, `ROADMAP.md`, `GLOSSARY.md`, `CONTRIBUTING.md`, `ML_FINAL_REPORT.md`

## 2. Batch Execution Order (By Priority)
1. **Batch 1 — Verify `ml_toolkit` in `E:\Learning\ML-scratch\`** (`ruff`, `mypy`, `pytest`, 100% registry `fit()`, `get_params()` introspection).
2. **Batch 2 — Toolkit Notes (`02`, `03`, `13`, `14`):** Preprocessing, Model Registry, Postprocessing, Evaluation.
3. **Batch 3 — Setup & Foundations (`00`, `01`):** Setup notes + 9 theory-only foundations notes.
4. **Batch 4 — Regression & Classification Cards (`04`, `05`):** 23 model cards verified against `get_params()` + NaN/scaling experiments.
5. **Batch 5 — Clustering, Dim Reduction & Anomaly Detection (`06`, `07`, `08`):** 17 model cards.
6. **Batch 6 — Tuning, Explainability, Persistence & Monitoring (`15`, `16`, `17`):** Toolkit notes.
7. **Batch 7 — Recommenders, Time Series, Neural Networks & RL (`09`, `10`, `11`, `12`):** 20 cards/notes.
8. **Batch 8 — Workflows, Interview, Cheatsheets, Root Docs & Final Verify (`18`, `19`, `20`, root docs, lint, `tree.txt`).**
