**Title:** [P] Zero-drift SQLite schema sync from Pydantic v2 models via PRAGMA table_info (wsqlite v1.5.1, MIT)

Adding one optional field to a Pydantic v2 `BaseModel` often leaves your SQLite table on disk out of sync—throwing `sqlite3.OperationalError: table has no column named ...` on the next write.

I built `wsqlite` (`v1.5.1`, MIT, 4 core dependencies: `pydantic>=2.0.0`, `loguru>=0.7.0`, `click>=8.0.0`, `aiosqlite>=0.19.0`) to separate additive schema evolution from explicit destructive migrations.

**Three architectural details:**
1. **Additive schema sync (`TableSync` / `AsyncTableSync` in `src/wsqlite/core/sync.py#L156, L303`):** Inspects `PRAGMA table_info` on initialization and executes non-destructive `ALTER TABLE ... ADD COLUMN ...` for newly added `BaseModel` fields.
2. **Explicit migrations (`src/wsqlite/migrations.py`):** Handles versioned or destructive changes (dropping columns, renaming tables, backfills) deliberately.
3. **Sync & async parity:** Runs over SQLite WAL mode and `PRAGMA foreign_keys = ON` by default, with `~5,000+ inserts/sec` and `~0.2 ms` latency documented in `benchmark/run.py`.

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

Install with `pip install wsqlite`.

**Honest limitations:**
- Auto-sync adds new columns safely rather than dropping or renaming columns on live tables (use `wsqlite.migrations` for destructive changes).
- Built for single-node embedded SQLite; use PostgreSQL for distributed ACID clustering.
- `PYTHONPATH=src pytest -q --tb=no` passes 325 sync tests directly, while the 19 `@pytest.mark.asyncio` tests require `pytest-asyncio`.

How do you keep Pydantic validation models and SQLite tables in sync?

Repo (MIT, 27 example suites): https://github.com/wisrovi/wsqlite
