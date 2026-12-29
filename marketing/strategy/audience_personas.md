# Personas Objetivo — `wsqlite` v1.5.1

## PERSONA A — Enterprise / CTO & Security Lead
- **Intereses:** Auditoría forense (`_forensic_audit_log`), integridad referencial (`PRAGMA foreign_keys = ON`), defensa frente a SQL injection, 12 excepciones tipadas y migraciones con rollback.
- **Conversión:** Evaluación técnica de `examples/18_ghost_table_audit/` y suite `pytest` (`325` tests síncronos verificados).

## PERSONA B — Data / ML & FastAPI Architect
- **Intereses:** Reutilizar exactamente los mismos modelos Pydantic v2 de FastAPI en SQLite, rendimiento `~5,000+ inserts/s` / `~0.2ms` / `<10MB`, vistas `@view` topológicas y `AsyncConnectionPool`.
- **Conversión:** Prueba de `examples/16_v15_features/` y `benchmark/run.py`.

## PERSONA C — Python Developer / Indie Builder
- **Intereses:** `pip install wsqlite`, cero Alembic/SQLAlchemy boilerplate, mixins (`SoftDeleteMixin`, `TimestampMixin`) y 27 suites de ejemplo.
- **Conversión:** `pip install wsqlite` y estrella en `https://github.com/wisrovi/wsqlite`.
