# Python Setup (Written Once)

> Reproducible Python 3.14+ workspace setup for LangChain v1.x using `uv` (or `venv`), `pyproject.toml`, `ruff`, `mypy`, and `pytest`.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain (Python) |
| **Level** | Beginner |
| **Prerequisites** | [01-versions-and-migration-guide.md](./01-versions-and-migration-guide.md) |
| **Time to Read** | 10–15 minutes |
| **Status** | Complete |
| **Python Baseline** | Python `3.14.0`, `langchain 1.6.0`, `langchain-core 1.9.4`, `langgraph 1.3.3`, `pydantic 2.14.4` |

---

## Table of Contents
1. [Concept & Mental Model](#1-concept--mental-model)
2. [Environment & Package Installation](#2-environment--package-installation)
3. [`pyproject.toml` Baseline](#3-pyprojecttoml-baseline)
4. [Linting, Type Checking & Testing](#4-linting-type-checking--testing)
5. [Pitfalls & Best Practices](#5-pitfalls--best-practices)
6. [Further Reading](#6-further-reading)

---

## 1. Concept & Mental Model
- **Single Source of Setup:** Install commands, virtual environment creation, and `pyproject.toml` live **once** in this note. All subsequent Python notes in `05-ai/langchain/` assume this baseline without repeating setup boilerplate.
- **Tooling Stack:**
  - **`uv` (or `python -m venv`):** Fast, deterministic virtual environment and lockfile management.
  - **`ruff`:** Linter + formatter (replaces `flake8`, `isort`, `black`).
  - **`mypy`:** Strict static type checking across `Protocol` boundaries and Pydantic v2 models.
  - **`pytest`:** Offline unit/integration testing against fake models (`04-provider-interface-and-fake-model.md`).

---

## 2. Environment & Package Installation

### Option A: Using `uv` (Recommended)
```bash
uv venv --python 3.14
uv pip install langchain langchain-core langgraph langsmith pydantic python-dotenv
uv pip install --group dev pytest ruff mypy
```

### Option B: Standard `venv` + `pip`
```bash
python -m venv .venv
# Linux/macOS: source .venv/bin/activate
# Windows PowerShell: .\.venv\Scripts\Activate.ps1
python -m pip install -U pip
pip install langchain langchain-core langgraph langsmith pydantic python-dotenv
pip install pytest ruff mypy
```

> **Optional Provider & Cache Packages:** Install only the partner adapters you actually use (e.g., `langchain-openai`, `langchain-anthropic`, `langchain-mcp-adapters`, `redis`, `numpy` if using `DeterministicFakeEmbedding`).

---

## 3. `pyproject.toml` Baseline

```toml
[project]
name = "langchain-app"
version = "0.1.0"
requires-python = ">=3.12"
dependencies = [
  "langchain>=1.6.0",
  "langchain-core>=1.9.0",
  "langgraph>=1.3.0",
  "langsmith>=0.16.0",
  "pydantic>=2.14.0",
  "python-dotenv>=1.0.0",
]

[dependency-groups]
dev = [
  "mypy>=2.0.0",
  "pytest>=9.0.0",
  "ruff>=0.15.0",
]

[tool.ruff]
target-version = "py312"
line-length = 100

[tool.ruff.lint]
select = ["E", "F", "I", "UP", "B"]

[tool.mypy]
python_version = "3.14"
strict = true
warn_unused_ignores = true
disallow_untyped_defs = true

[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = "-q"
```

---

## 4. Linting, Type Checking & Testing

Run these checks locally and in CI before committing:

```bash
ruff check .
ruff format --check .
mypy src tests
pytest
```

**Verified Local Scratch Versions (`E:\Learning\LC-scratch\py\`):**
```text
Python 3.14.0
langchain 1.6.0
langchain-core 1.9.4
langgraph 1.3.3
langsmith 0.16.12
pydantic 2.14.4
mypy 2.4.1
ruff 0.17.7
pytest 9.2.0
```

---

## 5. Pitfalls & Best Practices

| Pitfall / Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Installing `langchain-community` or `langchain-classic` by default | Bloated transitive deps and legacy imports | Keep `pyproject.toml` minimal (`langchain`, `langchain-core`, `langgraph`, plus your chosen partner package) |
| Skipping `mypy` on `Protocol` interfaces | Runtime `AttributeError` when swapping providers | Enable `strict = true` in `[tool.mypy]` |
| Using `from typing import Sequence` in Python 3.12+ | `ruff` rule `UP035` warning | Import `Sequence`, `Callable`, `AsyncIterator` from `collections.abc` |
| Running tests against live LLM APIs in CI | Flaky builds and unexpected API spend | Default tests to fake providers in [04-provider-interface-and-fake-model.md](./04-provider-interface-and-fake-model.md) |

---

## 6. Further Reading
- [Python LangChain Docs](https://python.langchain.com/docs/introduction/)
- [uv Documentation](https://docs.astral.sh/uv/)

---

**Navigation:** [Prev: Versions & Migration Guide](./01-versions-and-migration-guide.md) | [Module Index](./README.md) | [Next: TypeScript Setup](./03-setup-typescript.md)
