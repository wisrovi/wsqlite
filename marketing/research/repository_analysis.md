# Análisis Técnico y Ejecutivo del Repositorio — `wsqlite` v1.5.1

## 1. Resumen Ejecutivo
`wsqlite` (`v1.5.1`, licencia MIT, Python `>=3.9`) es un ORM para SQLite construido directamente sobre **Pydantic v2** que elimina el boilerplate de sentencias `CREATE TABLE` y migraciones manuales de columnas. Combina modelos Pydantic tipados con sincronización automática de esquemas (`TableSync`, `AsyncTableSync`), pooling thread-safe en modo WAL, soporte asíncrono (`aiosqlite`), vistas declarativas `@view` con resolución topológica y auditoría forense automática (`ForensicModel` / `_forensic_audit_log`).

## 2. Stack Tecnológico Verificado
- **Core:** `pydantic >=2.0.0`, `loguru >=0.7.0`, `click >=8.0.0`, `aiosqlite >=0.19.0`.
- **CLI:** `wsqlite = "wsqlite.cli:main"`.
- **Calidad y tests:** `PYTHONPATH=src pytest` ejecutado con resultado verificado: **325 passed, 19 failed (4.97s)** (los 19 fallos corresponden a `@pytest.mark.asyncio` por falta de `pytest-asyncio` en el entorno global).

## 3. Capacidades y Diferenciadores Clave
1. **Pydantic v2 nativo + Auto Schema Sync:** Usa el mismo modelo `BaseModel` para API (FastAPI) y persistencia SQLite, creando tablas y agregando columnas nuevas automáticamente.
2. **Auditoría Forense (`ForensicModel`):** Registra automáticamente mutaciones `INSERT`, `UPDATE` y `DELETE` en la tabla fantasma `_forensic_audit_log`.
3. **Vistas Declarativas (`@view`):** Define vistas SQLite con `depends_on=[...]` para ordenamiento topológico DDL y protección read-only (`OperationError`).
4. **Pooling Sync/Async + WAL + Foreign Keys:** `ConnectionPool` y `AsyncConnectionPool` con modo WAL y `PRAGMA foreign_keys = ON` activos por defecto.
5. **Restricciones declarativas y QueryBuilder:** Claves primarias autoincrementales, `unique:group_name`, `references:table.column`, `JOIN`, `GROUP BY`, `HAVING`, `UNION`, mixins (`AuditMixin`, `SoftDeleteMixin`, `TimestampMixin`) y 27 suites de ejemplo.

## 4. Limitaciones Documentadas
- Diseñado específicamente para **SQLite** (embebido/single-node); no es un ORM multi-motor para PostgreSQL/MySQL distribuidos.
- Requiere instalar `pytest-asyncio` en el entorno para ejecutar las 19 pruebas asíncronas (`test_async.py` y `TestAsyncTableSync`).
