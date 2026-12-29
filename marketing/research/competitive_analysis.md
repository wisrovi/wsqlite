# Análisis Competitivo — `wsqlite` v1.5.1

| Alternativa | Propuesta de Valor | Fortalezas | Debilidades frente a `wsqlite` | Diferenciador real de `wsqlite` |
|---|---|---|---|---|
| `SQLAlchemy` | ORM multi-motor estándar en Python | Ecosistema enorme, soporta Postgres/MySQL/SQLite | Alto boilerplate, requiere Alembic para migraciones de columnas, curva de aprendizaje elevada | Cero `CREATE TABLE` manual, auto-migración de columnas y validación Pydantic v2 nativa |
| `SQLModel` | ORM Pydantic + SQLAlchemy (FastAPI) | Misma clase para Pydantic y SQLAlchemy | Hereda complejidad de sesiones/Alembic de SQLAlchemy y carece de ghost audit log nativo | `ForensicModel`, vistas `@view` topológicas, mixins y pooling WAL listos en `pip install wsqlite` |
| `Peewee` | ORM ligero y expresivo para Python | API simple y rápida | No usa modelos Pydantic v2 nativos ni validación automática de contratos FastAPI | Integración directa con `BaseModel` de Pydantic v2 + `AsyncConnectionPool` |
| `Tortoise ORM` | ORM async inspirado en Django | Buen soporte `asyncio` | Modelos propios acoplados al ORM (no Pydantic v2 directo) | Un único modelo Pydantic v2 para API + DB + sincronización automática |
| `sqlite3` / `aiosqlite` crudo | Drivers directos sin capa ORM | Control total y cero abstracción | SQL manual repetitivo, sin validación de tipos, sin migraciones ni pooling WAL | `WSQLite(Model, "app.db")` con pooling WAL, `QueryBuilder` seguro y auditoría forense |
