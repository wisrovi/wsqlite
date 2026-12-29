# Stop Duplicating FastAPI Schemas and ORM Models: Pydantic v2 as Your Native SQLite Engine

## How `wsqlite` v1.5.1 turns a single `BaseModel` into a type-safe, WAL-enabled SQLite table with automatic schema sync, forensic audit logs, and declarative `@view` support

In modern Python backends—especially FastAPI services, local AI agents, and CLI tools—engineers routinely maintain two parallel definitions of every entity: a Pydantic v2 `BaseModel` for validation and serialization, and a separate ORM model (or raw `sqlite3` SQL strings) for persistence.

Whenever a column changes, both layers drift unless you wire up heavy migration tooling.

---

## 1. The Technical Problem

Teams choosing embedded SQLite in Python usually hit a forced trade-off:

1. **Heavyweight ORMs:** Pulling in full multi-dialect frameworks and migration scripts for a single-node SQLite database adds unnecessary complexity and dependency bloat.
2. **Raw `sqlite3` boilerplate:** Hand-writing `CREATE TABLE` strings, parameter tuples, and row-to-dict mappers loses runtime type validation and often forgets `PRAGMA foreign_keys = ON` or WAL mode.
3. **Concurrency & audit gaps:** Without thread-safe/async pooling, `retry_on_lock`, and mutation tracking, concurrent reads/writes stall or lose auditability.

---

## 2. Architectural Decisions

`wsqlite` (`v1.5.1`, MIT, Python `>=3.9`, built with `hatchling`) keeps the dependency footprint minimal—just 4 core dependencies (`pydantic>=2.0.0`, `loguru>=0.7.0`, `click>=8.0.0`, `aiosqlite>=0.19.0`)—while organizing persistence around five decisions:

- **Single source of truth:** Your Pydantic v2 `BaseModel` defines the table columns, primary key, and `unique` constraints.
- **WAL & foreign keys by default:** `ConnectionPool` and `AsyncConnectionPool` enable SQLite WAL mode and `PRAGMA foreign_keys = ON` out of the box.
- **Enterprise auditability:** `ForensicModel` automatically records `INSERT`, `UPDATE`, and `DELETE` mutations into `_forensic_audit_log`, complemented by `AuditMixin`, `SoftDeleteMixin`, and `TimestampMixin`.
- **Declarative `@view` & `QueryBuilder`:** `@view(name=..., depends_on=..., query=...)` orders DDL topologically and enforces read-only safety via `OperationError`, while `QueryBuilder` covers `JOIN`, `GROUP BY`, `HAVING`, and `UNION`.
- **12 custom exceptions & CLI:** Explicit error types plus an official `wsqlite` CLI (`wsqlite.cli:main`).

---

## 3. Implementation & Real Code

Install the package:

```bash
pip install wsqlite
```

Here is a complete, runnable example verified against `src/wsqlite`:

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

For async FastAPI endpoints, `AsyncConnectionPool`, `AsyncTransaction`, and `AsyncTableSync` provide non-blocking `aiosqlite` access without blocking the event loop.

---

## 4. Trade-offs & Honest Scope Boundaries

- **Single-node embedded focus:** `wsqlite` is purpose-built for embedded SQLite on a single node; if your architecture requires multi-server distributed ACID clustering or horizontal write sharding, use PostgreSQL.
- **Test environment transparency:** Running `PYTHONPATH=src pytest -q --tb=no` passes **325** synchronous tests out of the box; the **19** `@pytest.mark.asyncio` tests require `pytest-asyncio` to be installed in the test environment.

---

## 5. Verification & Observed Results

- **Documented benchmark (`README.md` & `benchmark/run.py`):** **~5,000+ inserts/sec**, **~0.2 ms average latency**, and **<10 MB memory footprint** with a reproducible benchmark suite in the repository.
- **27 executable example suites:** From `examples/01_crud` through `examples/26_complex_types` plus `examples/wsqlite`, covering transactions, pagination, raw SQL escape hatches, `18_ghost_table_audit`, `23_wpipe`, and `24_wauth`.

---

## 6. Conclusions

If your Python service already validates data with Pydantic v2 and stores state in SQLite, eliminating the second ORM schema layer removes boilerplate while gaining WAL concurrency, forensic auditing, and topological views.

Are you still maintaining separate Pydantic DTOs and SQLite ORM models in your Python services?

---

## Resources

- **GitHub Repository (MIT, 27 example suites):** https://github.com/wisrovi/wsqlite
