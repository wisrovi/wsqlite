# Sincronización de Esquemas SQLite Sin Drift desde Modelos Pydantic v2 en Python

## Cómo inspeccionar PRAGMA table_info al arrancar mantiene tus tablas SQLite alineadas con modelos BaseModel en evolución sin escribir ALTER TABLE a mano

En servicios FastAPI, herramientas CLI y pipelines locales en Python, los esquemas cambian constantemente. Añadir un solo campo opcional a un `BaseModel` de Pydantic v2 suele provocar el mismo problema: la capa de validación ya conoce el campo nuevo, pero tu tabla SQLite en disco no—lanzando `sqlite3.OperationalError: table has no column named ...` en la siguiente escritura.

Este artículo explica cómo **wsqlite** (`v1.5.1`, licencia MIT, 4 dependencias core: `pydantic>=2.0.0`, `loguru>=0.7.0`, `click>=8.0.0`, `aiosqlite>=0.19.0`) resuelve automáticamente el drift aditivo de esquemas y dónde entran las migraciones explícitas.

---

## 1. Decisiones arquitectónicas: auto-sync aditivo frente a migraciones versionadas

`wsqlite` separa la evolución aditiva cotidiana del refactoring destructivo de base de datos:

1. **Reconciliación aditiva (`TableSync` / `AsyncTableSync` en `src/wsqlite/core/sync.py`):** Al inicializar, `wsqlite` inspecciona las columnas existentes con `PRAGMA table_info`, las compara contra los campos del `BaseModel` y ejecuta sentencias no destructivas `ALTER TABLE ... ADD COLUMN ...` para campos nuevos (`sync.py#L156, L303`).
2. **Migraciones explícitas (`src/wsqlite/migrations.py`):** Para cambios destructivos o de múltiples pasos—como eliminar columnas, renombrar tablas o hacer backfill—`wsqlite.migrations` ofrece control versionado explícito.
3. **Paridad síncrona y asíncrona:** Tanto `TableSync` como `AsyncTableSync` operan sobre modo WAL de SQLite y `PRAGMA foreign_keys = ON` por defecto.

---

## 2. Implementación y ejemplo ejecutable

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

Si `app.db` ya existía de una versión previa de `User` sin `role`, `WSQLite(User, "app.db")` reconcilia la columna faltante automáticamente al arrancar antes de ejecutar `insert()`.

---

## 3. Rendimiento verificado y trade-offs

En 27 suites de ejemplos ejecutables, `README.md` y `benchmark/run.py` documentan **~5,000+ inserts/seg**, **~0.2 ms de latencia media** y **<10 MB de memoria** en SQLite de un solo nodo.

**Límites honestos de ingeniería:**
- **Auto-sync solo aditivo:** `TableSync` añade columnas nuevas de forma segura (`ADD COLUMN`) en lugar de borrar o renombrar columnas en tablas activas; usa `wsqlite.migrations` para cambios destructivos.
- **Alcance de un solo nodo:** `wsqlite` está orientado a SQLite embebido en un nodo; si necesitas clustering ACID distribuido entre múltiples servidores, usa PostgreSQL.
- **Dependencias de test:** `PYTHONPATH=src pytest -q --tb=no` pasa 325 tests síncronos directo, mientras los 19 tests `@pytest.mark.asyncio` requieren `pytest-asyncio` instalado.

---

## 4. Conclusiones

Combinar sincronización aditiva automática con `PRAGMA table_info` y migraciones explícitas versionadas elimina la causa más frecuente de drift de esquemas SQLite en Python manteniendo los cambios destructivos bajo control.

¿Cómo mantienes sincronizados tus modelos Pydantic y tus tablas SQLite cuando evoluciona el esquema?

**Recursos:**
- Código fuente y 27 suites de ejemplos ejecutables (MIT): https://github.com/wisrovi/wsqlite
