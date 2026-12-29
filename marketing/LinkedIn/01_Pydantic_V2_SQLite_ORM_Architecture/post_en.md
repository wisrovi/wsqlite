Define your FastAPI model once and get a type-safe SQLite ORM with zero CREATE TABLE boilerplate

Most Python ORMs are either too heavy (SQLAlchemy + Alembic migrations for every new column) or too bare-bones (raw sqlite3 without type safety or connection pooling).

In wsqlite (v1.5.1, MIT), your Pydantic v2 BaseModel is your database schema—with automatic table creation, column sync, and WAL connection pooling:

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

Three verified capabilities in v1.5.1:
1. Documented benchmark of ~5,000+ inserts/sec, ~0.2ms average latency, and <10MB memory footprint.
2. Enterprise ForensicModel (_forensic_audit_log) plus declarative @view decorators with topological DDL ordering.
3. Thread-safe sync and async (aiosqlite) connection pools with WAL mode, PRAGMA foreign_keys = ON, and 27 example suites.

Honest engineering scope: wsqlite is purpose-built for single-node embedded SQLite; if you need multi-server distributed ACID clustering, use PostgreSQL. (Note: running the 19 async unit tests requires pytest-asyncio; 325 sync tests pass out of the box.)

Swipe through the 7-slide technical guide below for the Pydantic-to-SQLite architecture.

Are you still maintaining separate Pydantic schemas and ORM models in Python?

Try it in 10s: pip install wsqlite
GitHub (MIT): https://github.com/wisrovi/wsqlite

#Python #SQLite #Pydantic #OpenSource #WisroviSuite
