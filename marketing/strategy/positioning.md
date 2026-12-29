# Estrategia de Posicionamiento — `wsqlite` v1.5.1

## Problema Principal
Los ORMs Python tradicionales son demasiado pesados y verbosos (SQLAlchemy + Alembic para crear tablas y migrar columnas) o demasiado básicos (`sqlite3` crudo sin validación de tipos, pooling WAL ni protección contra inyección SQL).

## Solución (`wsqlite` v1.5.1, MIT)
ORM empresarial sobre **Pydantic v2** para SQLite que utiliza el mismo `BaseModel` de tu API (FastAPI) para definir tablas, sincronizar columnas automáticamente (`TableSync`, `AsyncTableSync`), gestionar pools thread-safe y asíncronos (`ConnectionPool`, `AsyncConnectionPool`) con modo WAL y `PRAGMA foreign_keys = ON`, definir vistas `@view` topológicas y registrar auditoría forense automática (`ForensicModel` / `_forensic_audit_log`).

## Propuesta de Valor & Diferenciadores Verificados
1. **Cero Boilerplate:** Un único modelo Pydantic v2 para API + DB con auto-creación y migración automática de columnas.
2. **Enterprise Forensic Audit & Views:** `ForensicModel` (`_forensic_audit_log` para `INSERT`/`UPDATE`/`DELETE`) y `@view(name=..., depends_on=..., query=...)` con protección read-only `OperationError`.
3. **Rendimiento & Pooling WAL Sync/Async:** Benchmark documentado de `~5,000+ inserciones/s`, `~0.2ms` latencia media y `<10MB` de huella en memoria, con `aiosqlite` nativo y `PRAGMA foreign_keys = ON`.

## Objeciones y Trade-offs Honestos
- Diseñado exclusivamente para **SQLite** (single-node/embebido); para clústeres multi-servidor distribuidos se recomienda PostgreSQL.
- Requiere `pytest-asyncio` instalado para ejecutar las 19 pruebas asíncronas de la suite (`325 passed, 19 failed` en entorno sin `pytest-asyncio`).
