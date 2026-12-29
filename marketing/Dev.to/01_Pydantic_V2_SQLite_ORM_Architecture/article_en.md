---
title: "Define your FastAPI model once and get a type-safe SQLite ORM with wsqlite"
published: false
tags:
  - python
  - sqlite
  - pydantic
  - opensource
---

Maintaining a Pydantic v2 `BaseModel` for your API and a separate ORM model (or raw `sqlite3` SQL strings) for persistence creates schema drift every time a column changes.

## The Solution (`wsqlite` v1.5.1, MIT)

`wsqlite` turns your Pydantic v2 `BaseModel` directly into a WAL-enabled SQLite table with automatic schema sync, `ForensicModel` audit logging (`_forensic_audit_log`), declarative `@view` support, and only 4 core dependencies (`pydantic>=2.0.0`, `loguru>=0.7.0`, `click>=8.0.0`, `aiosqlite>=0.19.0`).

### Install

```bash
pip install wsqlite
```

### Runnable Example

```python
from typing import Optional
from pydantic import BaseModel, Field
from wsqlite import WSQLite

class User(BaseModel):
    id: Optional[int] = Field(None, description="primary autoincrement")
    name: str
    email: str = Field(..., description="unique")

db = WSQLite(User, "app.db")
db.insert(User(name="Ada", email="ada@example.com"))
users = db.get_all()
print(f"Loaded {len(users)} user(s): {users[0].name} <{users[0].email}>")
```

## 4 Architectural Differentiators

1. **Documented benchmark (`README.md` & `benchmark/run.py`):** **~5,000+ inserts/sec**, **~0.2 ms average latency**, and **<10 MB memory footprint** with a reproducible benchmark suite.
2. **Thread-safe & async pools with WAL:** `ConnectionPool` and `AsyncConnectionPool` enable WAL mode and `PRAGMA foreign_keys = ON` out of the box, paired with `retry_on_lock`.
3. **Enterprise auditability & topological `@view`:** `ForensicModel` records `INSERT`/`UPDATE`/`DELETE` to `_forensic_audit_log`, while `@view(name=..., depends_on=..., query=...)` enforces read-only safety via `OperationError`.
4. **Honest scope & test transparency:** Built for single-node embedded SQLite (use PostgreSQL for distributed multi-server ACID clustering); running `PYTHONPATH=src pytest -q --tb=no` passes **325** sync tests while the **19** `@pytest.mark.asyncio` tests require `pytest-asyncio`.

Are you still maintaining separate Pydantic schemas and SQLite ORM models in Python?

**Repository (MIT, 27 example suites):** https://github.com/wisrovi/wsqlite
