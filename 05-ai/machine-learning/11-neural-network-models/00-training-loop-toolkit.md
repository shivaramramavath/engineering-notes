# Shared PyTorch Training Loop Toolkit (`nn_loop.py`)

> One minimal, verified PyTorch `2.14.1` CPU training loop (`seed_everything`, `EarlyStopping`, `train_epoch`, `eval_epoch`) reused across all neural network model cards in Module 11.

| Metadata | Value |
| :--- | :--- |
| **Level** | Beginner / Intermediate |
| **Prerequisites** | [`../00-setup/README.md`](../00-setup/README.md), [`../01-foundations/README.md`](../01-foundations/README.md) |
| **Time to Read** | 15 minutes |
| **Status** | Complete (verified against `PyTorch 2.14.1+cpu`, `ruff 0.17.6`, `mypy 2.4.1`, `pytest 9.1.1`) |
| **Version Baseline** | `Python 3.14.0`, `PyTorch 2.14.1+cpu`, `NumPy 2.4.6` |

---

## Table of Contents
1. [What & Why](#1-what--why)
2. [Core Invariants](#2-core-invariants)
3. [Verified Implementation (`nn_loop.py`)](#3-verified-implementation-nn_looppy)
4. [Verification Summary](#4-verification-summary)
5. [Common Pitfalls](#5-common-pitfalls)
6. [Interview Questions](#6-interview-questions)
7. [Further Reading](#7-further-reading)

---

## 1. What & Why
- **Problem Statement:** Writing `model.train()`, `optimizer.zero_grad()`, `loss.backward()`, gradient clipping, `torch.no_grad()`, and early stopping from scratch in every model card duplicates boilerplate and invites subtle bugs (forgetting `model.eval()` or `zero_grad()`, leaking validation batches, or computing unweighted batch-mean losses when the last batch is smaller).
- **Solution:** Centralize four small, composable primitives in `E:\Learning\ML-scratch\nn_loop.py`:
  1. `seed_everything(seed=42)` — seeds Python `random`, `numpy`, and `torch` CPU RNGs.
  2. `EarlyStopping(patience=5, min_delta=0.0)` — tracks `best_loss`, deep-copies `state_dict()` on CPU, and restores best weights via `restore_best(model)`.
  3. `train_epoch(...)` — runs one training epoch with `set_to_none=True`, optional `clip_grad_norm_`, and sample-weighted average loss.
  4. `eval_epoch(...)` — runs under `@torch.no_grad()` and `model.eval()`, returning `(avg_loss, accuracy)` for multiclass/binary logits or `(avg_loss, nan)` for regression.

```mermaid
flowchart LR
    S["seed_everything(42)"] --> T["train_epoch(model, train_loader, ...)"]
    T --> E["eval_epoch(model, val_loader, ...)"]
    E --> ES{"EarlyStopping.step(val_loss, model)"}
    ES -- "False (continue)" --> T
    ES -- "True (stop)" --> R["EarlyStopping.restore_best(model)"]
```

---

## 2. Core Invariants
1. **Sample-Weighted Loss:** Multiplying `loss.item()` by `y_batch.shape[0]` and dividing by `total_samples` ensures the final partial batch does not skew the epoch average.
2. **Mode Switching:** `train_epoch` always calls `model.train()` (enabling `Dropout` and updating `BatchNorm` running stats); `eval_epoch` always calls `model.eval()` inside `@torch.no_grad()`.
3. **Gradient Clipping:** `max_grad_norm=1.0` protects against exploding gradients in RNNs, Transformers, and deep MLPs; pass `max_grad_norm=None` to disable.
4. **CPU-Safe Weight Snapshots:** `EarlyStopping.step` clones tensors onto CPU (`v.detach().cpu().clone()`) so `state_dict` references are never mutated by subsequent optimizer steps.

---

## 3. Verified Implementation (`nn_loop.py`)

```python
# nn_loop.py
"""Shared minimal PyTorch CPU training loop utilities."""

from __future__ import annotations

import random

import numpy as np
import torch
from torch import nn
from torch.utils.data import DataLoader


def seed_everything(seed: int = 42) -> None:
    """Set random seeds for Python, NumPy, and PyTorch CPU."""
    random.seed(seed)
    np.random.seed(seed)
    torch.manual_seed(seed)


class EarlyStopping:
    """Stop training when validation loss stops improving and restore best weights."""

    def __init__(self, patience: int = 5, min_delta: float = 0.0) -> None:
        self.patience = patience
        self.min_delta = min_delta
        self.best_loss: float = float("inf")
        self.counter: int = 0
        self.best_state: dict[str, torch.Tensor] | None = None

    def step(self, val_loss: float, model: nn.Module) -> bool:
        """Update state with latest validation loss; return True if training should stop."""
        if val_loss < self.best_loss - self.min_delta:
            self.best_loss = val_loss
            self.counter = 0
            self.best_state = {
                k: v.detach().cpu().clone() for k, v in model.state_dict().items()
            }
            return False
        self.counter += 1
        return self.counter >= self.patience

    def restore_best(self, model: nn.Module) -> None:
        """Load the best recorded state_dict back into model."""
        if self.best_state is not None:
            model.load_state_dict(self.best_state)


def train_epoch(
    model: nn.Module,
    loader: DataLoader[tuple[torch.Tensor, ...]],
    criterion: nn.Module,
    optimizer: torch.optim.Optimizer,
    device: torch.device | str = "cpu",
    max_grad_norm: float | None = 1.0,
) -> float:
    """Run one training epoch and return sample-weighted average loss."""
    model.to(device)
    model.train()
    total_loss = 0.0
    total_samples = 0
    for x_batch, y_batch in loader:
        x_batch = x_batch.to(device)
        y_batch = y_batch.to(device)
        optimizer.zero_grad(set_to_none=True)
        preds = model(x_batch)
        loss = criterion(preds, y_batch)
        loss.backward()
        if max_grad_norm is not None:
            nn.utils.clip_grad_norm_(model.parameters(), max_grad_norm)
        optimizer.step()
        batch_size = int(y_batch.shape[0])
        total_loss += float(loss.item()) * batch_size
        total_samples += batch_size
    return total_loss / max(total_samples, 1)


@torch.no_grad()
def eval_epoch(
    model: nn.Module,
    loader: DataLoader[tuple[torch.Tensor, ...]],
    criterion: nn.Module,
    device: torch.device | str = "cpu",
) -> tuple[float, float]:
    """Evaluate model for one epoch; return (avg_loss, accuracy_or_nan)."""
    model.to(device)
    model.eval()
    total_loss = 0.0
    total_correct = 0
    total_samples = 0
    is_classification = False
    for x_batch, y_batch in loader:
        x_batch = x_batch.to(device)
        y_batch = y_batch.to(device)
        preds = model(x_batch)
        loss = criterion(preds, y_batch)
        batch_size = int(y_batch.shape[0])
        total_loss += float(loss.item()) * batch_size
        total_samples += batch_size
        if preds.ndim == 2 and preds.shape[1] > 1 and y_batch.dtype in (
            torch.long,
            torch.int64,
            torch.int32,
        ):
            is_classification = True
            total_correct += int((preds.argmax(dim=1) == y_batch).sum().item())
    avg_loss = total_loss / max(total_samples, 1)
    metric = (total_correct / max(total_samples, 1)) if is_classification else float("nan")
    return avg_loss, metric
```

---

## 4. Verification Summary
- **Lint (`ruff 0.17.6`):** `python -m ruff check nn_loop.py tests/test_nn_loop.py` — `All checks passed!`
- **Type Check (`mypy 2.4.1`):** `python -m mypy nn_loop.py tests/test_nn_loop.py` — `Success: no issues found in 2 source files`
- **Unit Test (`pytest 9.1.1`):** `python -m pytest tests/test_nn_loop.py -v` — `1 passed` (verifies loss decrease, accuracy bounds, and `EarlyStopping.restore_best`).

---

## 5. Common Pitfalls

| Pitfall | Symptom | Fix |
| :--- | :--- | :--- |
| Forgetting `model.eval()` | Validation accuracy drops due to active `Dropout` and noisy `BatchNorm` | Always evaluate through `eval_epoch` |
| Missing `optimizer.zero_grad()` | Gradients accumulate across batches and diverge | `train_epoch` resets with `set_to_none=True` every step |
| Saving `model.state_dict()` without `.clone()` | `best_state` silently mutates in place during later steps | `EarlyStopping.step` uses `v.detach().cpu().clone()` |
| Applying `softmax` before `CrossEntropyLoss` | Double-softmax crushes gradients | Pass raw logits `(B, C)` to `nn.CrossEntropyLoss()` |

---

## 6. Interview Questions

<details>
<summary>1. [Basic] Why does PyTorch require both <code>model.eval()</code> and <code>torch.no_grad()</code> during validation?</summary>

- **Concise Answer:** `model.eval()` changes layer behavior (`Dropout` becomes identity, `BatchNorm` uses running statistics instead of batch statistics), whereas `torch.no_grad()` disables autograd graph construction to save memory and compute. Neither implies the other.
- **Common Trap:** Using only `torch.no_grad()` and wondering why validation metrics fluctuate because `Dropout` is still active.
</details>

<details>
<summary>2. [Intermediate] Why use <code>optimizer.zero_grad(set_to_none=True)</code> instead of <code>zero_grad()</code>?</summary>

- **Concise Answer:** `set_to_none=True` sets parameter `.grad` fields to `None` rather than filling existing gradient tensors with zeros, avoiding a memory write per parameter and slightly reducing peak memory bandwidth.
- **Common Trap:** Assuming `zero_grad()` resets optimizer momentum buffers (`exp_avg`, `exp_avg_sq` in AdamW)—it only clears `.grad`.
</details>

<details>
<summary>3. [Intermediate] Why does <code>EarlyStopping</code> call <code>.detach().cpu().clone()</code> on <code>state_dict()</code>?</summary>

- **Concise Answer:** `model.state_dict()` returns views/references to live parameter tensors; without `.clone()`, subsequent `optimizer.step()` updates overwrite the saved dictionary in place.
- **Common Trap:** Storing `self.best_state = model.state_dict()` directly and restoring the final overfitted weights instead of the best checkpoint.
</details>

---

## 7. Further Reading
- [PyTorch 2.14 Training Tutorial](https://pytorch.org/tutorials/beginner/basics/optimization_tutorial.html)

---

**Navigation:** [Prev: Module 11 Index](./README.md) | [Module Index](./README.md) | [Next: 01 — MLP for Tabular Data](./01-mlp-for-tabular-data.md)
