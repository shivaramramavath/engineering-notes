# Contributing to `05-ai/machine-learning/` (`CONTRIBUTING.md`)

> Standards, templates, code-length limits, and scratch-verification rules for authoring or updating notes in this track.

---

## 1. Core Authoring Rules

All contributions must follow [`./ML_CONVENTIONS.md`](./ML_CONVENTIONS.md) and [`../AI_CONVENTIONS.md`](../AI_CONVENTIONS.md):

1. **Markdown-Only Inside This Repository:**
   - **Never** commit or create `.py`, `.json`, `.csv`, `.ipynb`, or any non-`.md` file inside `05-ai/machine-learning/`.
   - All code examples live inside fenced ```` ```python ```` blocks in `.md` files.
2. **Write Once, Zero Repeated Boilerplate:**
   - Shared Python utilities belong exclusively in `ml_toolkit` (`02`, `03`, `13`, `14`, `15`, `16`, `17`).
   - Do **not** repeat `import pandas`, `train_test_split`, `StandardScaler`, or metric boilerplate inside model cards or workflow notes.
3. **Zero Placeholders & Valid Links:**
   - No unfinished placeholder markers or empty template brackets (`[...]`) in completed notes.
   - Every folder must have a `README.md`, and every note must end with a `**Navigation:**` footer using valid relative `.md` links.

---

## 2. Templates & Per-Note Limits

| Note Type | Template | Code Rule |
| :--- | :--- | :--- |
| **Model Cards (`04`–`12`)** | [`../../_templates/model-card-template.md`](../../_templates/model-card-template.md) | **Max 1 code block** (optional `Quick call` of **<= 5 lines** calling `ml_toolkit`) |
| **Concept / Toolkit Notes (`00`–`03`, `13`–`17`)** | [`../_templates/concept-template.md`](../_templates/concept-template.md) | Paste verified `ml_toolkit/<file>.py` (1 fenced `python` block per file path) |
| **Workflow Notes (`18-workflows/`)** | Custom workflow structure | **<= 25 lines of Python** composed strictly of `ml_toolkit` calls |

### Model Card Checklist (`04`–`12`)
- Includes the 13-row **"Data it needs"** table (task type, feature types, min data size + reason, scaling, native NaN, native categoricals, outlier sensitivity, class imbalance sensitivity, multicollinearity sensitivity, high-dim behavior, needs labels, toolkit recipe name, common data mistakes).
- Includes numbered **"How to use it"** steps and **"What it produces"** section.
- Includes **"Key Hyperparameters"** table with defaults verified against `get_params()` or official docs, typical range, effect when increased, and tune-first priority.
- Includes a hand-worked numeric example, comparison table with nearest alternatives, and 5–8 `<details>` interview questions.

---

## 3. Verification Workflow (`E:\Learning\ML-scratch\`)

Before pasting any code, defaults, or observed outputs into a note, verify them in the external scratch workspace `E:\Learning\ML-scratch\`:

1. **Static Checks & Tests:**
   - `ruff check .` (baseline: `0.17.6`)
   - `mypy .` (baseline: `2.4.1`)
   - `pytest` (baseline: `9.1.1`)
2. **Hyperparameter & Behavior Introspection:**
   - Verify exact default parameter values from installed estimators via `.get_params()` (recorded in `ML-scratch/registry_params.json`).
   - Verify library versions against [`./ML_FACTS.md`](./ML_FACTS.md) (`Python 3.14.0`, `scikit-learn 1.9.1`, `XGBoost 3.4.1`, `LightGBM 4.7.0`, `PyTorch 2.14.1`).
3. **Uninstalled Optional Libraries:**
   - If a note covers an optional library not installed in `E:\Learning\ML-scratch\` (`CatBoost`, `statsmodels`, `imbalanced-learn`, `SHAP`, `Optuna`, `skops`, `Gymnasium`, `Stable-Baselines3`, `umap-learn`), **never** fabricate console output. Mark live execution as `"unverified (not installed in local scratch env)"` and verify defaults against the official docs listed in [`./ML_FACTS.md`](./ML_FACTS.md).

---

**Navigation:** [Track README](./README.md) | [Track Index](./INDEX.md) | [Roadmap](./ROADMAP.md) | [ML Conventions](./ML_CONVENTIONS.md)
