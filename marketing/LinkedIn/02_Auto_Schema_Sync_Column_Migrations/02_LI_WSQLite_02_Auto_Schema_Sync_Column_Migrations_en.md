# Migrations without Alembic: Automatic column additions with TableSync.

Why should adding an optional field to a Pydantic model require generating and running an Alembic migration file? wsqlite's TableSync inspects the schema and adds missing columns automatically.

Most Python developers using SQLite either settle for raw SQL strings prone to injection or drag in heavy enterprise ORMs that complicate microservice architectures. When schema changes happen, applications crash silently due to missing columns or unhandled locks.

In Day 02 of the wsqlite series, we explore **TableSync & Zero-Downtime Column Addition**:
- Pydantic v2 native integration for strict runtime type validation.
- TableSync automatic schema migrations with zero manual migration files.
- Thread-safe connection pooling with WAL mode enabled by default (5,000+ inserts/sec).

```python
from typing import Optional
from pydantic import BaseModel
from wsqlite import WSQLite

# Initial Model
class UserV1(BaseModel):
    id: int
    name: str

db = WSQLite(UserV1, "app.db")
db.insert(UserV1(id=1, name="Alice"))

# Later: Add a new column to the model
class UserV2(BaseModel):
    id: int
    name: str
    email: Optional[str] = None  # New column!

# Re-initializing instantly executes ALTER TABLE ADD COLUMN
db2 = WSQLite(UserV2, "app.db")
db2.insert(UserV2(id=2, name="Bob", email="bob@example.com"))
print(db2.get_all())
```

Check the attached 7-slide guide for architectural flowcharts, error analysis, and benchmark comparisons.

Repository: https://github.com/wisrovi/wsqlite
PyPI: https://pypi.org/project/wsqlite/

#Python #SQLite #Pydantic #FastAPI #SoftwareArchitecture #DevOps #WisroviSuite
