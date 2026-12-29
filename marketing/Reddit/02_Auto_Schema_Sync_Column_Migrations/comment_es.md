**Versión en español (primer comentario del autor):**

Hola comunidad. Dejo también el resumen en español de esta arquitectura.

Añadir un campo opcional a un `BaseModel` de Pydantic v2 suele dejar la tabla SQLite en disco desincronizada, provocando `sqlite3.OperationalError: table has no column named ...` en la siguiente escritura.

Construí `wsqlite` (`v1.5.1`, MIT, 4 dependencias core: `pydantic>=2.0.0`, `loguru>=0.7.0`, `click>=8.0.0`, `aiosqlite>=0.19.0`) para separar la evolución aditiva de esquemas de las migraciones destructivas explícitas:

1. **Sincronización aditiva (`TableSync` / `AsyncTableSync` en `src/wsqlite/core/sync.py#L156, L303`):** Inspecciona `PRAGMA table_info` al inicializar y ejecuta `ALTER TABLE ... ADD COLUMN ...` de forma no destructiva para campos nuevos del `BaseModel`.
2. **Migraciones explícitas (`src/wsqlite/migrations.py`):** Gestiona de forma deliberada cambios versionados o destructivos (eliminar columnas, renombrar tablas, backfills).
3. **Paridad sync y async:** Opera sobre modo WAL de SQLite y `PRAGMA foreign_keys = ON` por defecto, con `~5,000+ inserts/sec` y `~0.2 ms` de latencia documentados en `benchmark/run.py`.

Instalación: `pip install wsqlite`

Límites honestos: la autosincronización solo añade columnas (usa `wsqlite.migrations` para cambios destructivos), está diseñada para SQLite embebido en un solo nodo, y `PYTHONPATH=src pytest -q --tb=no` pasa 325 tests sync directamente mientras los 19 tests `@pytest.mark.asyncio` requieren `pytest-asyncio`.

¿Cómo mantenéis sincronizados vuestros modelos de validación Pydantic y las tablas SQLite?

Repo (MIT, 27 suites de ejemplo): https://github.com/wisrovi/wsqlite
