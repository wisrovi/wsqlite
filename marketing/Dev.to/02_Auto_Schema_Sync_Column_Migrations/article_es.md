---
title: "Deja de escribir ALTER TABLE a mano en SQLite: sincronización sin drift desde Pydantic v2 con wsqlite"
published: false
tags:
  - python
  - sqlite
  - spanish
  - opensource
---

Añadir un campo opcional a un `BaseModel` de Pydantic v2 suele dejar desactualizada la tabla SQLite en disco—lanzando `sqlite3.OperationalError: table has no column named ...` en la siguiente inserción.

## La solución (`wsqlite` v1.5.1, MIT)

Con 4 dependencias core (`pydantic>=2.0.0`, `loguru>=0.7.0`, `click>=8.0.0`, `aiosqlite>=0.19.0`), `wsqlite` separa la sincronización aditiva diaria de las migraciones destructivas explícitas:

1. **Auto-sync aditivo (`TableSync` / `AsyncTableSync` en `src/wsqlite/core/sync.py`):** Inspecciona `PRAGMA table_info` al inicializar y ejecuta sentencias no destructivas `ALTER TABLE ... ADD COLUMN ...` para nuevos campos del `BaseModel` (`sync.py#L156, L303`).
2. **Migraciones explícitas (`src/wsqlite/migrations.py`):** Cubre cambios versionados o destructivos (eliminar columnas, renombrar tablas, backfills).
3. **Paridad sync y async:** Opera sobre modo WAL de SQLite y `PRAGMA foreign_keys = ON` por defecto, con `~5,000+ inserts/seg` y `~0.2 ms` de latencia documentados (`benchmark/run.py`).

### Instalación

```bash
pip install wsqlite
```

### Ejemplo ejecutable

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

### Límites honestos

- Auto-sync añade columnas nuevas de forma segura en lugar de borrar o renombrar columnas en vivo (usa `wsqlite.migrations` para cambios destructivos).
- Pensado para SQLite embebido en un solo nodo (usa PostgreSQL para clústeres ACID distribuidos).
- `PYTHONPATH=src pytest -q --tb=no` pasa 325 tests síncronos directo; los 19 tests `@pytest.mark.asyncio` requieren `pytest-asyncio`.

¿Cómo mantienes sincronizados tus modelos Pydantic y tus tablas SQLite?

**Repositorio (MIT, 27 suites de ejemplos):** https://github.com/wisrovi/wsqlite
