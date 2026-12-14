# Machine Learning Track Conventions (`ML_CONVENTIONS.md`)

> Authoring standards for `05-ai/machine-learning/`, extending [`../AI_CONVENTIONS.md`](../AI_CONVENTIONS.md).

---

## 1. Core Architectural Rule: Write Once, Zero Repeated Code

1. **Toolkit Modules (`02`, `03`, `13`, `14`, `15`, `16`, `17`):**
   - All reusable Python code lives in `ml_toolkit` (`config.py`, `data_io.py`, `splits.py`, `preprocess.py`, `model_zoo.py`, `pipeline.py`, `evaluate.py`, `postprocess.py`, `tune.py`, `explain.py`, `persist.py`, `monitor.py`).
   - Toolkit code is verified in `E:\Learning\ML-scratch\` (`ruff`, `mypy`, `pytest`) and pasted into the toolkit notes (one fenced `python` block per file path).
2. **Model Cards (`04`–`12`):**
   - Must follow [`../_templates/model-card-template.md`](../_templates/model-card-template.md).
   - **Maximum 1 code block** per model card: an optional **Quick call** snippet of **at most 5 lines** calling `ml_toolkit` (`get_model`, `build_preprocessor`, `evaluate`, `run_experiment`).
   - Zero repeated imports, data-loading, `train_test_split`, plotting, or evaluation boilerplate.
   - `"Data it needs"` uses the 13-row standard table (task type, feature types, min data size + reason, scaling, native NaN, native categoricals, outlier sensitivity, class imbalance sensitivity, multicollinearity sensitivity, high-dim behavior, needs labels, toolkit recipe name, common data mistakes).
   - `"How to use it"` is a numbered beginner-readable step list.
   - `"What it produces"` explains output type/shape, labels vs probabilities vs scores, fitted attributes, and links to `13-postprocessing-toolkit/`.
   - `"Key Hyperparameters"` table includes: name, meaning, default (verified from installed library `get_params()` or official docs), typical range, effect when increased, tune-first priority.
3. **Workflows (`18-workflows/`):**
   - At most **25 lines of Python** per workflow note, composed strictly of `ml_toolkit` calls.
4. **Markdown-Only Inside Repo:** Zero `.py`, `.json`, `.csv`, or `.ipynb` files inside `05-ai/machine-learning/`.
