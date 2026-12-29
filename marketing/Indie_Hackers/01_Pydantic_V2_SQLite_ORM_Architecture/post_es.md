# Por qué convertí BaseModel de Pydantic v2 en mi único esquema SQLite en Python

Los productos en fase temprana no necesitan un clúster distribuido pesado, pero aun así muchos equipos en Python terminan manteniendo dos definiciones paralelas para cada entidad: un `BaseModel` de Pydantic para validar la API y otro modelo ORM o SQL crudo para `sqlite3`.

Cada cambio de campo se traduce en fricción de migraciones y desincronización silenciosa.

Construí `wsqlite` (`v1.5.1`, licencia MIT, 4 dependencias core: `pydantic>=2.0.0`, `loguru>=0.7.0`, `click>=8.0.0`, `aiosqlite>=0.19.0`) para que tu `BaseModel` de Pydantic v2 sea la única fuente de verdad:

```bash
pip install wsqlite
```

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

**Lo que más agilizó las iteraciones:**
- **WAL y claves foráneas activadas por defecto:** `ConnectionPool` y `AsyncConnectionPool` configuran modo WAL y `PRAGMA foreign_keys = ON` con `retry_on_lock`.
- **Auditoría y vistas SQL cuando el producto crece:** `ForensicModel` registra mutaciones `INSERT`/`UPDATE`/`DELETE` en `_forensic_audit_log`, y `@view` ordena DDL dependiente topológicamente bloqueando escrituras con `OperationError`.
- **Rendimiento documentado en un solo nodo:** `README.md` y `benchmark/run.py` reportan ~5,000+ inserts/seg, ~0.2 ms de latencia media y <10 MB de memoria en 27 suites de ejemplos.

**El trade-off honesto:** `wsqlite` está diseñado para SQLite embebido en un solo nodo; si necesitas clustering ACID distribuido entre múltiples servidores, usa PostgreSQL. Además, `PYTHONPATH=src pytest -q --tb=no` pasa 325 tests síncronos, mientras los 19 tests asíncronos requieren `pytest-asyncio`.

Al lanzar un nuevo backend en Python o herramienta local, ¿en qué punto se te queda pequeño SQLite embebido?

https://github.com/wisrovi/wsqlite
