### Tweet 1/3
Añadir un campo opcional a un BaseModel de Pydantic v2 suele dejar tu tabla SQLite desincronizada, lanzando sqlite3.OperationalError: table has no column named ... en la siguiente escritura.

### Tweet 2/3
wsqlite (v1.5.1, MIT, 4 deps core) separa la sincronización aditiva (TableSync y AsyncTableSync vía PRAGMA table_info + ALTER TABLE ADD COLUMN) de wsqlite.migrations, sobre WAL + FK (~5,000+ inserts/s).

### Tweet 3/3
Solo aditivo en SQLite de un nodo (325 tests sync pasan; 19 async requieren pytest-asyncio). ¿Cómo sincronizáis Pydantic y SQLite?

pip install wsqlite
https://github.com/wisrovi/wsqlite

#Python #SQLite #OpenSource
