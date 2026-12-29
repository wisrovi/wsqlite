---
title: "Define tu modelo FastAPI una sola vez y obtén un ORM SQLite tipado con wsqlite"
published: false
tags:
  - python
  - sqlite
  - opensource
  - spanish
---

Mantener un `BaseModel` de Pydantic v2 para tu API y un modelo ORM separado (o strings SQL crudos en `sqlite3`) para persistencia genera desincronización de esquemas cada vez que cambia una columna.

## La Solución (`wsqlite` v1.5.1, MIT)

`wsqlite` convierte tu `BaseModel` de Pydantic v2 directamente en una tabla SQLite con modo WAL, sincronización automática de columnas, auditoría `ForensicModel` (`_forensic_audit_log`), vistas declarativas `@view` y solo 4 dependencias core (`pydantic>=2.0.0`, `loguru>=0.7.0`, `click>=8.0.0`, `aiosqlite>=0.19.0`).

### Instalación

```bash
pip install wsqlite
```

### Ejemplo Ejecutable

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
print(f"Loaded {len(users)} user(s): {users[0].name} <{users[0].email}>")
```

## 4 Diferenciadores Arquitectónicos

1. **Benchmark documentado (`README.md` y `benchmark/run.py`):** **~5,000+ inserts/seg**, **~0.2 ms de latencia media** y **<10 MB de memoria**, con suite reproducible en el repositorio.
2. **Pools thread-safe y async con WAL:** `ConnectionPool` y `AsyncConnectionPool` activan el modo WAL y `PRAGMA foreign_keys = ON` por defecto junto a `retry_on_lock`.
3. **Auditoría empresarial y `@view` topológico:** `ForensicModel` registra `INSERT`/`UPDATE`/`DELETE` en `_forensic_audit_log`, mientras `@view(name=..., depends_on=..., query=...)` protege contra escritura con `OperationError`.
4. **Alcance y transparencia en tests:** Diseñado para SQLite embebido en nodo único (usa PostgreSQL para clustering ACID distribuido multi-servidor); `PYTHONPATH=src pytest -q --tb=no` pasa **325** tests síncronos y los **19** tests `@pytest.mark.asyncio` requieren `pytest-asyncio`.

¿Sigues manteniendo esquemas Pydantic y modelos ORM SQLite por separado en Python?

**Repositorio (MIT, 27 suites de ejemplos):** https://github.com/wisrovi/wsqlite
