# Deja de duplicar esquemas FastAPI y modelos ORM: Pydantic v2 como tu motor SQLite nativo

## Cómo `wsqlite` v1.5.1 convierte un único `BaseModel` en una tabla SQLite tipada con modo WAL, sincronización automática de columnas, auditoría forense y vistas `@view`

En backends modernos en Python —especialmente servicios FastAPI, agentes IA locales y herramientas CLI— los equipos suelen mantener dos definiciones paralelas por cada entidad: un `BaseModel` de Pydantic v2 para validación y un modelo ORM (o strings SQL crudos en `sqlite3`) para persistencia.

Cada vez que cambia una columna, ambas capas se desincronizan salvo que mantengas herramientas pesadas de migración.

---

## 1. El Problema Técnico

Al elegir SQLite embebido en Python suele aparecer un dilema incómodo:

1. **ORMs pesados:** Incorporar frameworks multi-dialecto completos para una base SQLite de nodo único añade complejidad y dependencias innecesarias.
2. **Boilerplate con `sqlite3` crudo:** Escribir `CREATE TABLE` a mano, tuplas posicionales y mapeos manuales pierde validación de tipos en runtime y a menudo olvida `PRAGMA foreign_keys = ON` o el modo WAL.
3. **Brechas de concurrencia y auditoría:** Sin pooling thread-safe/async, `retry_on_lock` ni registro de mutaciones, las lecturas y escrituras concurrentes sufren bloqueos o pierden trazabilidad.

---

## 2. Decisiones Arquitectónicas

`wsqlite` (`v1.5.1`, MIT, Python `>=3.9`, empaquetado con `hatchling`) mantiene solo 4 dependencias core (`pydantic>=2.0.0`, `loguru>=0.7.0`, `click>=8.0.0`, `aiosqlite>=0.19.0`) y articula la persistencia en cinco decisiones:

- **Única fuente de verdad:** Tu `BaseModel` de Pydantic v2 define columnas, clave primaria y restricciones `unique`.
- **WAL y claves foráneas por defecto:** `ConnectionPool` y `AsyncConnectionPool` activan el modo WAL y `PRAGMA foreign_keys = ON` desde el inicio.
- **Auditoría forense empresarial:** `ForensicModel` registra automáticamente mutaciones `INSERT`, `UPDATE` y `DELETE` en `_forensic_audit_log`, junto a `AuditMixin`, `SoftDeleteMixin` y `TimestampMixin`.
- **Vistas `@view` y `QueryBuilder`:** `@view(name=..., depends_on=..., query=...)` ordena el DDL topológicamente y protege contra escrituras con `OperationError`, mientras `QueryBuilder` soporta `JOIN`, `GROUP BY`, `HAVING` y `UNION`.
- **12 excepciones personalizadas y CLI:** Errores tipados más el comando oficial `wsqlite` (`wsqlite.cli:main`).

---

## 3. Implementación y Código Real

Instala el paquete:

```bash
pip install wsqlite
```

Ejemplo completo y ejecutable verificado contra `src/wsqlite`:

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

Para endpoints asíncronos en FastAPI, `AsyncConnectionPool`, `AsyncTransaction` y `AsyncTableSync` ofrecen acceso `aiosqlite` sin bloquear el event loop.

---

## 4. Trade-offs y Alcance Honesto

- **Enfoque en nodo único embebido:** `wsqlite` está diseñado para SQLite embebido en un solo nodo; si tu arquitectura requiere clustering ACID distribuido multi-servidor o sharding horizontal de escrituras, usa PostgreSQL.
- **Transparencia en tests:** Al ejecutar `PYTHONPATH=src pytest -q --tb=no` pasan **325** tests síncronos directamente; los **19** tests `@pytest.mark.asyncio` requieren tener instalado `pytest-asyncio`.

---

## 5. Verificación y Resultados Observados

- **Benchmark documentado (`README.md` y `benchmark/run.py`):** **~5,000+ inserts/seg**, **~0.2 ms de latencia media** y **<10 MB de consumo de memoria**, con suite reproducible en el repositorio.
- **27 suites de ejemplos ejecutables:** Desde `examples/01_crud` hasta `examples/26_complex_types` más `examples/wsqlite`, cubriendo transacciones, paginación, SQL crudo, `18_ghost_table_audit`, `23_wpipe` y `24_wauth`.

---

## 6. Conclusiones

Si tu servicio Python ya valida datos con Pydantic v2 y persiste estado en SQLite, eliminar la segunda capa de esquema ORM reduce el boilerplate mientras gana concurrencia WAL, auditoría forense y vistas topológicas.

¿Sigues manteniendo DTOs de Pydantic y modelos ORM SQLite por separado en tus servicios Python?

---

## Recursos

- **Repositorio GitHub (MIT, 27 suites de ejemplos):** https://github.com/wisrovi/wsqlite
