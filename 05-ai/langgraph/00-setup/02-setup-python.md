# Python Setup (Written Once)

> Reproducible Python 3.14+ workspace setup for LangGraph v1.x using `uv` (or `venv`), `langgraph`, `langgraph-checkpoint-sqlite`, `ruff`, `mypy`, and `pytest`.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangGraph (Python) |
| **Level** | Beginner |
| **Prerequisites** | [01-versions-and-migration-guide.md](./01-versions-and-migration-guide.md) |
| **Time to Read** | 10–15 minutes |
| **Status** | Complete |
| **Python Baseline** | Python `3.14.0`, `langgraph 1.3.3`, `langgraph-checkpoint-sqlite 3.2.0`, `langchain-core 1.9.4`, `pydantic 2.14.4` |

---

## Table of Contents
1. [Concept & Mental Model](#1-concept--mental-model)
2. [Environment & Package Installation](#2-environment--package-installation)
3. [`pyproject.toml` Baseline](#3-pyprojecttoml-baseline)
4. [Environment Variables (`.env`)](#4-environment-variables-env)
5. [Linting, Type Checking & Testing](#5-linting-type-checking--testing)
6. [Pitfalls & Best Practices](#6-pitfalls--best-practices)
7. [Further Reading](#7-further-reading)

---

## 1. Concept & Mental Model
- **Single Source of Setup:** Install commands, virtual environment creation, `.env` configuration, and `pyproject.toml` live **once** in this note. All subsequent Python notes in `05-ai/langgraph/` assume this baseline without repeating setup boilerplate.
- **Tooling Stack:**
  - **`uv` (or `python -m venv`):** Fast, deterministic virtual environment and lockfile management.
  - **`langgraph` + `langgraph-checkpoint-sqlite`:** Core MIT-licensed graph runtime plus local SQLite persistence (`SqliteSaver` / `AsyncSqliteSaver`).
  - **`ruff`:** Linter + formatter (`0.17.7`).
  - **`mypy`:** Strict static type checking across `TypedDict`, Pydantic v2 state schemas, and `Protocol` boundaries (`2.4.1`).
  - **`pytest`:** Offline unit/integration testing against `FakeChatProvider` (`9.2.0`).

---

## 2. Environment & Package Installation

### Option A: Using `uv` (Recommended)
```bash
uv venv --python 3.14
uv pip install langgraph langgraph-checkpoint-sqlite langchain-core pydantic python-dotenv
uv pip install --group dev pytest ruff mypy
```

### Option B: Standard `venv` + `pip`
```bash
python -m venv .venv
# Linux/macOS: source .venv/bin/activate
# Windows PowerShell: .\.venv\Scripts\Activate.ps1
python -m pip install -U pip
pip install langgraph langgraph-checkpoint-sqlite langchain-core pydantic python-dotenv
pip install pytest ruff mypy
```

> **Optional Production Checkpointers & Visualization:**
> - Postgres: `pip install langgraph-checkpoint-postgres`
> - Redis: `pip install langgraph-checkpoint-redis` (requires Redis 8.0+ or Redis Stack)
> - ASCII graph rendering: `pip install grandalf`

---

## 3. `pyproject.toml` Baseline

```toml
[project]
name = "langgraph-py-app"
version = "0.1.0"
requires-python = ">=3.14"
dependencies = [
  "langchain-core>=1.9.4",
  "langgraph>=1.3.3",
  "langgraph-checkpoint-sqlite>=3.2.0",
  "pydantic>=2.14.4",
  "python-dotenv>=1.0.0",
]

[dependency-groups]
dev = [
  "mypy>=2.4.1",
  "pytest>=9.2.0",
  "ruff>=0.17.7",
]

[tool.ruff]
target-version = "py314"
line-length = 100

[tool.ruff.lint]
select = ["E", "F", "I", "UP", "B"]

[tool.mypy]
python_version = "3.14"
strict = true
warn_unused_ignores = true

[tool.pytest.ini_options]
testpaths = ["tests"]
```

---

## 4. Environment Variables (`.env`)

Never hard-code model IDs or API keys in graph code. Load configuration from environment variables at your application entrypoint:

```dotenv
# Model selection for live provider adapter (offline tests use FakeChatProvider)
MODEL_NAME=gpt-4o-mini

# Restrict msgpack checkpoint deserialization to safe types in production
LANGGRAPH_STRICT_MSGPACK=true
```

---

## 5. Linting, Type Checking & Testing

```bash
ruff check .
ruff format --check .
mypy src tests
pytest -q
```

---

## 6. Pitfalls & Best Practices

| Pitfall / Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Repeating `load_dotenv()` inside graph nodes | Hidden side effects during imports and unit tests | Call `load_dotenv()` once at app startup; inject `ChatProvider` into graph builders |
| Leaving `LANGGRAPH_STRICT_MSGPACK` unset in prod | Permissive deserialization of arbitrary msgpack payloads | Set `LANGGRAPH_STRICT_MSGPACK=true` in production environments |
| Installing `langgraph-prebuilt` for `create_react_agent` | Deprecation warnings in v1.x | Use `langchain.agents.create_agent` or custom `StateGraph` |
| Unpinned `mypy` without `strict = true` | `TypedDict` state key typos slip through until runtime | Enable `strict = true` in `[tool.mypy]` |

---

## 7. Further Reading
- [LangGraph Python Docs](https://langchain-ai.github.io/langgraph/)
- [uv Documentation](https://docs.astral.sh/uv/)
- [Ruff Documentation](https://docs.astral.sh/ruff/)

---

**Navigation:** [Prev: 01 Versions & Migration](./01-versions-and-migration-guide.md) | [Module Index](./README.md) | [Next: 03 TypeScript Setup](./03-setup-typescript.md)
