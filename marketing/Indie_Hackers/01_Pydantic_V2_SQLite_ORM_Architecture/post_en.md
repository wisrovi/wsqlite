# Why I made Pydantic v2 BaseModel my only SQLite schema in Python

Early-stage products do not need a heavyweight distributed database cluster, yet Python developers still end up maintaining two parallel definitions for every entity: a Pydantic `BaseModel` for API validation and a separate ORM model or raw `sqlite3` SQL string.

Every schema tweak turns into manual migration friction and silent drift.

I built `wsqlite` (`v1.5.1`, MIT, 4 core dependencies: `pydantic>=2.0.0`, `loguru>=0.7.0`, `click>=8.0.0`, `aiosqlite>=0.19.0`) so your Pydantic v2 `BaseModel` is the single schema source:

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
```

**What shipped well for fast iteration:**
- **WAL & foreign keys enabled out of the box:** `ConnectionPool` and `AsyncConnectionPool` configure SQLite WAL mode and `PRAGMA foreign_keys = ON` with `retry_on_lock`.
- **Auditability & SQL views when the product grows:** `ForensicModel` logs `INSERT`/`UPDATE`/`DELETE` mutations into `_forensic_audit_log`, and `@view` orders dependent DDL topologically while blocking writes with `OperationError`.
- **Documented single-node throughput:** `README.md` + `benchmark/run.py` report ~5,000+ inserts/sec, ~0.2 ms average latency, and <10 MB memory across 27 example suites.

**The honest trade-off:** `wsqlite` is built for single-node embedded SQLite—if you need multi-server distributed ACID clustering, reach for PostgreSQL. Also, `PYTHONPATH=src pytest -q --tb=no` passes 325 sync tests, while the 19 async tests require `pytest-asyncio`.

When shipping a new Python backend or local tool, at what point do you outgrow embedded SQLite?

https://github.com/wisrovi/wsqlite
