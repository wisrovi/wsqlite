# Zero-Drift SQLite Schema Synchronization from Pydantic v2 Models in Python

## How inspecting PRAGMA table_info at startup keeps local SQLite tables aligned with evolving BaseModel schemas without manual ALTER TABLE boilerplate

In FastAPI services, CLI tools, and local Python pipelines, schemas evolve constantly. Adding a single optional field to a Pydantic v2 `BaseModel` often triggers a familiar headache: your validation layer knows about the new field, but your existing SQLite table on disk does not—causing `sqlite3.OperationalError: table has no column named ...` on the next write.

This article explains how **wsqlite** (`v1.5.1`, MIT, 4 core dependencies: `pydantic>=2.0.0`, `loguru>=0.7.0`, `click>=8.0.0`, `aiosqlite>=0.19.0`) solves additive schema drift automatically and where explicit migrations should take over.

---

## 1. Architectural Decisions: Additive Auto-Sync vs. Versioned Migrations

`wsqlite` separates everyday additive schema evolution from destructive database refactoring:

1. **Additive reconciliation (`TableSync` / `AsyncTableSync` in `src/wsqlite/core/sync.py`):** On initialization, `wsqlite` inspects the existing table columns with `PRAGMA table_info`, compares them against the Pydantic `BaseModel` fields, and executes non-destructive `ALTER TABLE ... ADD COLUMN ...` statements for newly added fields (`sync.py#L156, L303`).
2. **Explicit migrations (`src/wsqlite/migrations.py`):** For destructive or multi-step schema changes—such as dropping columns, renaming tables, or backfilling data—`wsqlite.migrations` provides explicit versioned migration control.
3. **Sync & async parity:** Both `TableSync` and `AsyncTableSync` run over SQLite WAL mode and `PRAGMA foreign_keys = ON` by default.

---

## 2. Implementation & Runnable Example

```bash
pip install wsqlite
```

```python
from typing import Optional
from pydantic import BaseModel
from wsqlite import WSQLite


class User(BaseModel):
    id: int
    name: str
    role: Optional[str] = "member"


db = WSQLite(User, "app.db")
db.insert(User(id=1, name="Ada", role="admin"))
print(db.get_all())
```

If `app.db` already existed from an earlier version of `User` without `role`, `WSQLite(User, "app.db")` reconciles the missing column automatically on startup before executing `insert()`.

---

## 3. Verified Performance & Trade-offs

Across 27 runnable example suites, `README.md` and `benchmark/run.py` document **~5,000+ inserts/sec**, **~0.2 ms average latency**, and **<10 MB memory** on single-node SQLite.

**Honest engineering limits:**
- **Additive-only auto-sync:** `TableSync` safely adds new columns (`ADD COLUMN`) rather than dropping or renaming columns on live tables; use `wsqlite.migrations` for destructive changes.
- **Single-node scope:** `wsqlite` targets embedded single-node SQLite—if you need multi-server distributed ACID clustering, use PostgreSQL.
- **Test dependencies:** `PYTHONPATH=src pytest -q --tb=no` passes 325 sync tests directly, while the 19 `@pytest.mark.asyncio` tests require `pytest-asyncio` installed.

---

## 4. Conclusions

Pairing automatic `PRAGMA table_info` additive column sync with explicit versioned migrations eliminates the most common source of SQLite schema drift in Python while keeping destructive changes deliberate.

How do you keep Pydantic models and SQLite tables in sync when your schemas evolve?

**Resources:**
- Source code and 27 runnable example suites (MIT): https://github.com/wisrovi/wsqlite
