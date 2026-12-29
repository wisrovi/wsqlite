**Title:** [P] Use your Pydantic v2 BaseModel directly as your SQLite ORM with WAL & Forensic Audit (wsqlite v1.5.1, MIT)

In FastAPI services and local Python tools, engineers often maintain a Pydantic v2 `BaseModel` for validation alongside a separate ORM model or raw `sqlite3` SQL strings—causing schema drift whenever a field changes.

I built `wsqlite` (4 core dependencies: `pydantic>=2.0.0`, `loguru>=0.7.0`, `click>=8.0.0`, `aiosqlite>=0.19.0`) so your `BaseModel` is the single schema source.

**Three architectural details:**
1. **WAL & foreign keys enabled by default:** `ConnectionPool` and `AsyncConnectionPool` configure SQLite WAL mode and `PRAGMA foreign_keys = ON`, paired with `retry_on_lock`.
2. **Enterprise auditability & topological `@view`:** `ForensicModel` logs `INSERT`/`UPDATE`/`DELETE` mutations into `_forensic_audit_log`, while `@view(name=..., depends_on=..., query=...)` orders DDL topologically and blocks writes with `OperationError`.
3. **Documented performance & examples:** `README.md` + `benchmark/run.py` document ~5,000+ inserts/sec, ~0.2 ms average latency, and <10 MB memory across 27 example suites.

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

**Honest limitations:**
- Purpose-built for single-node embedded SQLite; if you need multi-server distributed ACID clustering, use PostgreSQL.
- `PYTHONPATH=src pytest -q --tb=no` passes 325 sync tests; the 19 `@pytest.mark.asyncio` tests require `pytest-asyncio` installed.

Are you still maintaining separate Pydantic schemas and SQLite ORM models in Python?

Repo (MIT, 27 example suites): https://github.com/wisrovi/wsqlite
