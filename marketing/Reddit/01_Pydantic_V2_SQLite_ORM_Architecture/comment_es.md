**[ES — Comentario oficial del autor (`u/wisrovirodriguez`)]**

Versión en español para la comunidad hispanohablante:

En servicios FastAPI y herramientas Python locales, los equipos suelen mantener un `BaseModel` de Pydantic v2 para validación junto a otro modelo ORM o strings SQL crudos en `sqlite3`, generando desincronización cada vez que cambia un campo. Construí `wsqlite` (`v1.5.1`, MIT, 4 dependencias core: `pydantic>=2.0.0`, `loguru>=0.7.0`, `click>=8.0.0`, `aiosqlite>=0.19.0`) para que tu `BaseModel` sea la única fuente de esquema.

**Tres detalles arquitectónicos:**
1. **WAL y claves foráneas activados por defecto:** `ConnectionPool` y `AsyncConnectionPool` configuran modo WAL y `PRAGMA foreign_keys = ON`, junto a `retry_on_lock`.
2. **Auditoría empresarial y `@view` topológico:** `ForensicModel` registra mutaciones `INSERT`/`UPDATE`/`DELETE` en `_forensic_audit_log`, mientras `@view(name=..., depends_on=..., query=...)` ordena DDL topológicamente y bloquea escrituras con `OperationError`.
3. **Rendimiento y ejemplos documentados:** `README.md` y `benchmark/run.py` documentan ~5,000+ inserts/seg, ~0.2 ms de latencia media y <10 MB de memoria en 27 suites de ejemplos.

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

**Limitaciones honestas:**
- Diseñado para SQLite embebido en nodo único; si necesitas clustering ACID distribuido multi-servidor, usa PostgreSQL.
- `PYTHONPATH=src pytest -q --tb=no` pasa 325 tests síncronos; los 19 tests `@pytest.mark.asyncio` requieren instalar `pytest-asyncio`.

¿Seguís manteniendo esquemas Pydantic y modelos ORM SQLite por separado en Python?

Repositorio (MIT, 27 suites de ejemplos): https://github.com/wisrovi/wsqlite
