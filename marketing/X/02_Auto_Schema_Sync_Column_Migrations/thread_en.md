### Tweet 1/3
Adding one optional field to a Pydantic v2 BaseModel often leaves your SQLite table out of sync, throwing sqlite3.OperationalError: table has no column named ... on the next write.

### Tweet 2/3
wsqlite (v1.5.1, MIT, 4 core deps) separates additive sync (TableSync and AsyncTableSync via PRAGMA table_info + ALTER TABLE ADD COLUMN) from explicit wsqlite.migrations, running on WAL + FK (~5,000+ inserts/sec).

### Tweet 3/3
Additive only on single-node SQLite (325 sync tests pass; 19 async need pytest-asyncio). How do you sync Pydantic models and SQLite?

pip install wsqlite
https://github.com/wisrovi/wsqlite

#Python #SQLite #OpenSource
