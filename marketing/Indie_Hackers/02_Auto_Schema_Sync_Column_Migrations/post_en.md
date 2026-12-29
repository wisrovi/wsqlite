# Why we separated additive SQLite schema sync from destructive migrations

When iterating fast with FastAPI and Pydantic v2, adding one optional field to a `BaseModel` often leaves your SQLite table on disk out of sync—throwing `sqlite3.OperationalError: table has no column named ...` on the next write.

In **wsqlite** (`v1.5.1`, MIT, 4 core dependencies: `pydantic>=2.0.0`, `loguru>=0.7.0`, `click>=8.0.0`, `aiosqlite>=0.19.0`), we split safe additive evolution from explicit destructive migrations:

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

**What worked in practice:**
- **Additive schema sync (`TableSync` / `AsyncTableSync` in `src/wsqlite/core/sync.py#L156, L303`):** Inspects `PRAGMA table_info` at startup and executes non-destructive `ALTER TABLE ... ADD COLUMN ...` for newly added fields.
- **Explicit migrations (`src/wsqlite/migrations.py`):** Keeps column drops, renames, and backfills explicit and versioned.
- **WAL + FK defaults:** Runs over SQLite WAL mode and `PRAGMA foreign_keys = ON` (`~5,000+ inserts/sec`, `~0.2 ms` latency documented in `benchmark/run.py`).

**The honest trade-off:** Auto-sync is strictly additive for single-node embedded SQLite (use `wsqlite.migrations` for destructive changes, or PostgreSQL for multi-node ACID clustering), and `PYTHONPATH=src pytest -q --tb=no` passes 325 sync tests directly while 19 `@pytest.mark.asyncio` tests require `pytest-asyncio`.

How do you prevent SQLite schema drift when shipping Pydantic model changes?

https://github.com/wisrovi/wsqlite
