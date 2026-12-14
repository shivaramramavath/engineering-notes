# Early Stopping Across GBDT and PyTorch

> Stop iterative training automatically when validation loss stops improving for `patience` rounds, preventing overfitting and saving compute without hand-tuning `n_estimators` or `epochs`.

| Metadata | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [Nested Cross-Validation](./01-nested-cross-validation.md), [Learning & Validation Curves](../14-evaluation-toolkit/03-learning-and-validation-curves.md) |
| **Time to Read** | 15 minutes |
| **Status** | Complete (scratch-verified) |
| **Version Baseline** | Python 3.14.0, scikit-learn 1.9.1, XGBoost 3.4.1, LightGBM 4.7.0, PyTorch 2.14.1 |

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
- **Definition:** Early stopping monitors a metric on a held-out validation split after every boosting iteration or training epoch and halts training when no improvement of at least `min_delta` (`tol`) occurs for `patience` (`n_iter_no_change` / `early_stopping_rounds`) consecutive steps.
- **Problem Statement:** Iterative learners (gradient-boosted trees and neural networks) continue reducing training loss long after validation loss starts rising. Guessing `n_estimators=100` underfits; guessing `n_estimators=5000` overfits and wastes compute.
- **Real-World Relevance:** Standardizes GBDT and deep-learning training loops: set a generous upper bound (`max_iter=2000`, `epochs=200`), a small learning rate, and let early stopping pick the optimal effective capacity.

---

## 2. Core Concepts
- **Key Terms & Invariants:**

| Term | Meaning | Typical Value |
| :--- | :--- | :--- |
| **Patience (`n_iter_no_change` / `early_stopping_rounds`)** | Consecutive non-improving steps allowed before halting | 10–50 for GBDT; 5–20 epochs for neural nets |
| **Tolerance (`tol` / `min_delta`)** | Minimum improvement required to reset the patience counter | `1e-7` (HGB), `1e-4` (PyTorch) |
| **Validation Split** | Internal (`validation_fraction=0.1`) or explicit `eval_set` | Must never be the final test set |
| **Checkpoint Restoration** | Rolling back weights/trees to `best_iteration` rather than keeping the last overfit step | Automatic in LightGBM/PyTorch (manual `load_state_dict`); `best_iteration` in XGBoost |

- **Mental Model:** Climbing a mountain in fog with an altimeter: keep walking up as long as you gain altitude within your last $P$ steps; once $P$ steps pass without a new peak, stop and walk back to the highest point you recorded.

---

## 3. How It Works Internally
1. Reserve a validation split (either carved internally via `validation_fraction` in `HistGradientBoosting` / `MLPClassifier`, or passed explicitly via `eval_set` / `DataLoader`).
2. After each step $t$:
   - Compute `val_metric(t)`.
   - If `val_metric(t)` improves over `best_metric` by $> \text{tol}$: update `best_metric`, set `best_step = t`, reset `wait = 0`, and snapshot model state (in PyTorch).
   - Else: increment `wait += 1`.
3. When `wait >= patience`, break the training loop and restore the model state at `best_step`.

```mermaid
flowchart LR
    T["Step t: Fit Tree / Epoch"] --> V["Evaluate on Val Split"]
    V --> C{"Improved > tol?"}
    C -->|Yes| R["best = val; wait = 0; save state"]
    C -->|No| W["wait += 1"]
    R --> T
    W --> P{"wait >= patience?"}
    P -->|No| T
    P -->|Yes| Stop["Halt & Restore Best Checkpoint"]
```

---

## 4. Interfaces & Abstractions

| Framework | Enable Flag | Patience Parameter | Validation Input | Best Step Attribute |
| :--- | :--- | :--- | :--- | :--- |
| **scikit-learn `HistGradientBoosting*`** | `early_stopping=True` (default `'auto'` enables when $N > 10{,}000$) | `n_iter_no_change=10` | Internal `validation_fraction=0.1` | `model.n_iter_` |
| **XGBoost 3.4.1 (`XGB*`)** | `early_stopping_rounds=15` (constructor) | `early_stopping_rounds` | `fit(..., eval_set=[(X_val, y_val)])` | `model.best_iteration`, `model.best_score` |
| **LightGBM 4.7.0 (`LGBM*`)** | `callbacks=[lgb.early_stopping(15)]` | `stopping_rounds` | `fit(..., eval_set=[(X_val, y_val)])` *(4.7.0 prefers `eval_X`, `eval_y`)* | `model.best_iteration_`, `model.best_score_` |
| **PyTorch 2.14.1** | Manual loop | `patience` counter | `val_loader` / `X_val` under `torch.no_grad()` | `best_state` restored via `load_state_dict` |

---

## 5. Minimal Verified Example
> **Setup:** Uses `HistGradientBoostingClassifier`, `XGBClassifier`, `LGBMClassifier`, and PyTorch `nn.Sequential` verified in `E:\Learning\ML-scratch`.

```python
# scratch_early_stopping_demo.py
from sklearn.datasets import make_classification
from sklearn.model_selection import train_test_split
from sklearn.ensemble import HistGradientBoostingClassifier
import xgboost as xgb
import lightgbm as lgb
import torch
import torch.nn as nn

X, y = make_classification(n_samples=300, n_features=10, n_informative=6, random_state=42)
X_tr, X_val, y_tr, y_val = train_test_split(X, y, test_size=0.2, stratify=y, random_state=42)

# 1. scikit-learn HistGradientBoosting
hgb = HistGradientBoostingClassifier(
    max_iter=500, early_stopping=True, n_iter_no_change=10, validation_fraction=0.15, random_state=42
).fit(X_tr, y_tr)
print("HGB n_iter_:", hgb.n_iter_, "val_acc:", round(float(hgb.score(X_val, y_val)), 4))

# 2. XGBoost 3.4.1
xm = xgb.XGBClassifier(
    n_estimators=500, learning_rate=0.05, early_stopping_rounds=15, eval_metric="logloss", random_state=42
)
xm.fit(X_tr, y_tr, eval_set=[(X_val, y_val)], verbose=False)
print("XGB best_iteration:", xm.best_iteration, "best_score:", round(float(xm.best_score), 4))

# 3. LightGBM 4.7.0
lm = lgb.LGBMClassifier(n_estimators=500, learning_rate=0.05, random_state=42, verbosity=-1)
lm.fit(X_tr, y_tr, eval_set=[(X_val, y_val)], callbacks=[lgb.early_stopping(stopping_rounds=15, verbose=False)])
print("LGBM best_iteration_:", lm.best_iteration_, "best_score_:", round(float(lm.best_score_["valid_0"]["binary_logloss"]), 4))

# 4. PyTorch 2.14.1
torch.manual_seed(42)
Xt = torch.randn(160, 4)
yt = (Xt[:, 0] + 0.5 * Xt[:, 1] > 0).float().unsqueeze(1)
Xv = torch.randn(40, 4)
yv = (Xv[:, 0] + 0.5 * Xv[:, 1] > 0).float().unsqueeze(1)
net = nn.Sequential(nn.Linear(4, 16), nn.ReLU(), nn.Linear(16, 1))
opt = torch.optim.Adam(net.parameters(), lr=0.05)
loss_fn = nn.BCEWithLogitsLoss()

best_loss, wait, patience, best_epoch, best_state = float("inf"), 0, 5, 0, None
for epoch in range(1, 101):
    net.train()
    opt.zero_grad()
    loss_fn(net(Xt), yt).backward()
    opt.step()
    net.eval()
    with torch.no_grad():
        val_loss = float(loss_fn(net(Xv), yv))
    if val_loss < best_loss - 1e-4:
        best_loss, wait, best_epoch = val_loss, 0, epoch
        best_state = {k: v.clone() for k, v in net.state_dict().items()}
    else:
        wait += 1
        if wait >= patience:
            print(f"Stopped at epoch {epoch}, best_epoch={best_epoch}, best_val_loss={best_loss:.4f}")
            break
if best_state is not None:
    net.load_state_dict(best_state)
```

**Observed Output (scratch-verified):**
```text
HGB n_iter_: 81 val_acc: 0.9333
XGB best_iteration: 222 best_score: 0.2776
LGBM best_iteration_: 122 best_score_: 0.2372
Stopped at epoch 46, best_epoch=41, best_val_loss=0.0433
```
*(Note: LightGBM 4.7.0 emits a deprecation warning for `eval_set`, recommending `eval_X` and `eval_y` instead.)*

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| **Passing the test set as `eval_set`** | Convenience during prototyping | Test-set leakage; reported test score is optimistically biased | Carve a separate `X_val, y_val` from `X_train` (or use `validation_fraction`) |
| **Forgetting `best_state` restore in PyTorch** | Breaking the loop leaves weights at `best_epoch + patience` | Deployed model has worse val loss than `best_val_loss` | Clone `state_dict()` on improvement and call `load_state_dict(best_state)` after stopping |
| **Patience too small on noisy SGD** | Mini-batch val/LR schedules fluctuate | Stops prematurely during a temporary plateau | Use `patience >= 10` or pair with `ReduceLROnPlateau` |
| **Refitting on full data with `early_stopping_rounds` set** | XGBoost/LightGBM raise an error if `eval_set` is omitted when early stopping is active | `ValueError` at final refit | Set `n_estimators=best_iteration + 1` and disable early stopping for the full-data refit |

---

## 7. Best Practices
- **Pair small `learning_rate` with large `n_estimators`:** Set `learning_rate=0.03..0.05` and `n_estimators=2000`, letting early stopping find the exact iteration count.
- **Monitor the business/calibration metric:** Set `eval_metric="logloss"` or `"aucpr"` rather than default error rate when classes are imbalanced.
- **Keep `net.eval()` + `torch.no_grad()`:** Always disable Dropout and BatchNorm updates during PyTorch validation checks.
- **Pipeline compatibility:** `HistGradientBoosting` handles `validation_fraction` internally, making it seamless inside `GridSearchCV` / `Pipeline` without passing custom `eval_set` fit params.

---

## 8. When to Use & Comparison

| Option | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Internal Validation (`HistGradientBoosting`)** | Drop-in `Pipeline` / `GridSearchCV` workflows | Tiny datasets ($N < 200$) where losing 10% hurts fit | Zero boilerplate; sacrifices `validation_fraction` of training rows |
| **Explicit `eval_set` (XGBoost / LightGBM)** | Large tabular datasets with a fixed time/group validation split | Unwrapped `GridSearchCV` without routing `fit_params` | Full control over temporal/group validation split |
| **PyTorch Patience + Checkpoint** | Neural networks, custom losses, LR schedulers | Simple tabular problems where GBDT is faster | Requires explicit `state_dict` cloning and `net.eval()` discipline |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Caching:** Persist only the best checkpoint (`best_state` / `best_iteration`), not every intermediate epoch, to keep artifact storage lean.
- **Background Work:** Stream per-epoch / per-iteration validation metrics asynchronously to Redis or your experiment tracker so training loops never block on network I/O.
- **Telemetry:** Log `stopped_epoch`, `best_iteration`, and `best_val_score`—if `best_iteration == max_iter`, alert that the model hit the ceiling and needs more iterations or a higher learning rate.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why does `HistGradientBoostingClassifier` default to `early_stopping='auto'` instead of `False`?</summary>

- **Concise Answer:** In scikit-learn, `'auto'` enables early stopping automatically when the training set has more than 10,000 samples, saving compute and preventing overfitting on large data while preserving all training rows on small datasets.
- **Go Deeper:** On small datasets ($N < 1{,}000$), holding out `validation_fraction=0.1` can starve tree splits of signal, so fixed `max_iter` with CV is often preferred.
- **Common Trap:** Assuming `early_stopping='auto'` is active on a 500-row dataset—it is off until $N > 10{,}000$ unless you explicitly pass `early_stopping=True`.
</details>

<details>
<summary>2. [Intermediate] After finding `best_iteration` via early stopping on a train/val split, how do you train on 100% of `X_train + X_val` without losing early stopping's benefit?</summary>

- **Concise Answer:** Record `best_iteration` (or average `best_iteration` across CV folds), then instantiate a fresh model with `n_estimators = best_iteration + 1` and `early_stopping_rounds=None`, and fit on the combined `X_train + X_val`.
- **Go Deeper:** When scaling from 80% to 100% of data, some practitioners scale `n_estimators` slightly (e.g., $\times 1.1$) because more data slightly reduces variance, though keeping `best_iteration + 1` is a safe default.
- **Common Trap:** Trying to refit with `early_stopping_rounds=15` without an `eval_set`, which throws an error in XGBoost/LightGBM.
</details>

<details>
<summary>3. [Advanced] Why must you restore `best_state` in PyTorch when early stopping triggers?</summary>

- **Concise Answer:** When patience expires, the model has just completed `patience` additional gradient steps *after* its best validation score, meaning the current weights are already drifting into overfitting. Restoring the saved `state_dict` recovers the exact weights from `best_epoch`.
- **Go Deeper:** Remember to `.clone()` tensors when saving `state_dict()` in memory—otherwise Python references the live parameter tensors that continue mutating on subsequent optimizer steps.
- **Common Trap:** Saving `best_state = model.state_dict()` without cloning the tensor values, which silently overwrites the "best" checkpoint with the final epoch's weights.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Diagnose Ceiling Hit in XGBoost</summary>

- **Task:** Train `XGBClassifier(n_estimators=50, learning_rate=0.01, early_stopping_rounds=10)` on a 300-row dataset and check whether `best_iteration` hit the ceiling (`49`).
- **Solution:**
```python
xm = xgb.XGBClassifier(n_estimators=50, learning_rate=0.01, early_stopping_rounds=10, eval_metric="logloss", random_state=42)
xm.fit(X_tr, y_tr, eval_set=[(X_val, y_val)], verbose=False)
hit_ceiling = xm.best_iteration == xm.n_estimators - 1
print("best_iteration:", xm.best_iteration, "hit_ceiling:", hit_ceiling)
```
</details>

---

## 12. Summary & Cheat Sheet
- Never pass the final test set as `eval_set` for early stopping.
- Pair low `learning_rate` (`0.03`–`0.05`) with high `n_estimators` (`1000`–`3000`) and `patience` (`10`–`50`).
- In PyTorch, always `clone()` `state_dict()` on improvement and call `load_state_dict(best_state)` after stopping.
- If `best_iteration` hits `n_estimators - 1`, increase `n_estimators` or `learning_rate`.

---

## 13. Further Reading
- [scikit-learn HistGradientBoostingClassifier](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.HistGradientBoostingClassifier.html)
- [XGBoost Early Stopping](https://xgboost.readthedocs.io/en/stable/python/python_intro.html#early-stopping)
- [LightGBM `early_stopping` Callback](https://lightgbm.readthedocs.io/en/stable/pythonapi/lightgbm.early_stopping.html)

---

**Navigation:** [Prev: Nested Cross-Validation](./01-nested-cross-validation.md) | [Module Index](./README.md) | [Next: Tuning Priorities per Model Family](./03-tuning-priorities-per-model-family.md)
