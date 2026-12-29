Zero-Drift SQLite Schema Sync from Pydantic v2 Models in Python

Adding one optional field to a Pydantic v2 model should not force you to hand-write ALTER TABLE SQL across local tools and FastAPI services.

In wsqlite (v1.5.1, MIT, 4 core dependencies), TableSync and AsyncTableSync inspect your existing SQLite table schema against your Pydantic BaseModel and automatically apply non-destructive ALTER TABLE ADD COLUMN updates on initialization.

Key verified capabilities:
- Single schema source: Add a new field to your BaseModel and WSQLite / TableSync reconciles missing columns automatically via PRAGMA table_info.
- Sync & async parity: TableSync and AsyncTableSync share the same schema reconciliation flow over SQLite WAL mode and PRAGMA foreign_keys = ON.
- Safe migration boundary: Automatic sync handles additive columns cleanly, while explicit versioned migrations in wsqlite.migrations cover destructive schema changes.

Install & run:
pip install wsqlite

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

Honest boundaries: Auto-sync adds new columns safely rather than dropping or renaming live columns, wsqlite targets single-node embedded SQLite (use PostgreSQL for distributed ACID clusters), and running all tests requires pytest-asyncio for the 19 async cases alongside the 325 sync tests.

How do you keep Pydantic validation models and SQLite tables in sync when schemas evolve?

https://github.com/wisrovi/wsqlite

#Python #SQLite #Pydantic #FastAPI #WisroviSuite
