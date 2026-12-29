# Pilares Editoriales — `wsqlite` v1.5.1

1. **Un Único Modelo Pydantic v2 (API + DB)**: Cero `CREATE TABLE` manual y validación estricta de contratos.
2. **Auto Schema Sync & Migraciones Versionadas**: Detección automática de nuevas columnas y rollbacks seguros.
3. **Pooling Thread-Safe WAL & Async (`aiosqlite`)**: `ConnectionPool`, `AsyncConnectionPool`, `PRAGMA foreign_keys = ON` y `retry_on_lock`.
4. **Auditoría Forense (`ForensicModel`) & Vistas `@view`**: Trazabilidad automática en `_forensic_audit_log` y vistas DDL topológicas read-only.
5. **QueryBuilder Seguro & Restricciones Declarativas**: `JOIN`, `GROUP BY`, `HAVING`, `UNION`, `unique:group_name`, `references:table.column` y 12 excepciones tipadas.
6. **Productividad con Mixins & Multi-Table Manager**: `AuditMixin`, `SoftDeleteMixin`, `TimestampMixin`, `app[User]` y CLI `wsqlite`.
