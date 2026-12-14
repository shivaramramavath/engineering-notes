# Module 11: Neural Network Models

> PyTorch (`2.14.1`) deep learning model cards and shared CPU training loop for tabular, vision, sequence, text, and transfer-learning workflows.

---

## Module Map

| # | Note | Architecture / Topic | Primary Domain |
| :--- | :--- | :--- | :--- |
| 00 | [Training Loop Toolkit](./00-training-loop-toolkit.md) | `seed_everything`, `EarlyStopping`, `train_epoch`, `eval_epoch` | Shared PyTorch CPU Loop |
| 01 | [MLP for Tabular Data](./01-mlp-for-tabular-data.md) | Feedforward MLP + Entity Embeddings / LayerNorm / Dropout | Tabular Regression & Classification |
| 02 | [CNN for Images](./02-cnn-for-images.md) | 2D Convolutions, Pooling, BatchNorm, Residual Blocks | Computer Vision |
| 03 | [RNN, LSTM, and GRU for Sequences](./03-rnn-lstm-gru-for-sequences.md) | Recurrent Cells, Gating, Packed Sequences | Time Series & Sequences |
| 04 | [Transformer Text Classifier Overview](./04-transformer-text-classifier-overview.md) | Tokenization, Self-Attention, `[CLS]` / Mean Pooling | NLP Text Classification |
| 05 | [Transfer Learning Instructions](./05-transfer-learning-instructions.md) | Backbone Freezing, Linear Probing, Differential LRs | Vision & NLP Fine-Tuning |

---

## How to Read This Module

- **Shared Training Loop:** All neural network cards (`01`–`05`) reuse the verified CPU training loop in [`00-training-loop-toolkit.md`](./00-training-loop-toolkit.md) (`E:\Learning\ML-scratch\nn_loop.py`). Never copy-paste epoch loops across notes.
- **When to Use Neural Nets vs. Trees:** For standard heterogeneous tabular data under ~100k rows, benchmark [`../05-classification-models/06-gradient-boosting-classifiers.md`](../05-classification-models/06-gradient-boosting-classifiers.md) or [`../04-regression-models/06-gradient-boosting-regressors.md`](../04-regression-models/06-gradient-boosting-regressors.md) first; reach for PyTorch when you need unstructured modalities (images, sequences, text), custom losses, or transfer learning.
- **Preprocessing & Evaluation:** Tabular scaling/encoding still follows [`../02-preprocessing-toolkit/`](../02-preprocessing-toolkit/README.md) before wrapping tensors in `TensorDataset`/`DataLoader`.

---

**Navigation:** [Prev: Module 08 — Anomaly Detection](../08-anomaly-detection-models/README.md) | [Track Index](../README.md) | [Next: 00 — Training Loop Toolkit](./00-training-loop-toolkit.md)
