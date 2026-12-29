# Por qué separamos la sincronización aditiva en SQLite de las migraciones destructivas

Cuando iteras rápido con FastAPI y Pydantic v2, añadir un campo opcional a un `BaseModel` suele dejar la tabla SQLite en disco desincronizada—lanzando `sqlite3.OperationalError: table has no column named ...` en la siguiente escritura.

En **wsqlite** (`v1.5.1`, MIT, 4 dependencias core: `pydantic>=2.0.0`, `loguru>=0.7.0`, `click>=8.0.0`, `aiosqlite>=0.19.0`), separamos la evolución aditiva segura de las migraciones destructivas explícitas:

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

**Lo que funcionó en producción:**
- **Sincronización aditiva (`TableSync` / `AsyncTableSync` en `src/wsqlite/core/sync.py#L156, L303`):** Inspecciona `PRAGMA table_info` al iniciar y ejecuta `ALTER TABLE ... ADD COLUMN ...` de forma no destructiva para campos nuevos.
- **Migraciones explícitas (`src/wsqlite/migrations.py`):** Mantiene explícitos y versionados el borrado de columnas, renombrado de tablas y backfills.
- **WAL + FK por defecto:** Opera sobre modo WAL y `PRAGMA foreign_keys = ON` (`~5,000+ inserts/sec`, `~0.2 ms` de latencia documentados en `benchmark/run.py`).

**El trade-off honesto:** La autosincronización es estrictamente aditiva para SQLite embebido en un solo nodo (usa `wsqlite.migrations` para cambios destructivos o PostgreSQL para clustering ACID multinodo), y `PYTHONPATH=src pytest -q --tb=no` pasa 325 tests sync directamente mientras 19 tests `@pytest.mark.asyncio` requieren `pytest-asyncio`.

¿Cómo evitáis el drift de esquemas SQLite al evolucionar modelos Pydantic?

https://github.com/wisrovi/wsqlite
