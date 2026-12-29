### Tweet 1/3
Maintaining a Pydantic v2 BaseModel for validation alongside separate SQLite ORM models or raw SQL strings causes silent schema drift on every field change.

wsqlite (v1.5.1, MIT) turns your BaseModel into the single source of truth. 🧵

### Tweet 2/3
from pydantic import BaseModel
from wsqlite import WSQLite

class User(BaseModel):
    name: str

db = WSQLite(User, "app.db")
db.insert(User(name="Ada"))

WAL + FK ON, ForensicModel, @view, ~5k+ inserts/s (benchmark/run.py).

### Tweet 3/3
Built for single-node SQLite (use PostgreSQL for multi-node ACID clusters); async tests need pytest-asyncio.

pip install wsqlite

Still duplicating Pydantic & ORM schemas?
https://github.com/wisrovi/wsqlite

#Python #Pydantic #WisroviSuite
