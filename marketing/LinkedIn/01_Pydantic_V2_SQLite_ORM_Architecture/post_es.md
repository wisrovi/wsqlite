Define tu modelo de FastAPI una sola vez y obtén un ORM SQLite tipado sin escribir CREATE TABLE

La mayoría de ORMs en Python son demasiado pesados (SQLAlchemy + migraciones Alembic por cada columna nueva) o demasiado básicos (sqlite3 crudo sin tipado ni pool de conexiones).

En wsqlite (v1.5.1, MIT), tu BaseModel de Pydantic v2 es el esquema de base de datos, con creación automática de tablas, sincronización de columnas y pooling en modo WAL:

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

Tres capacidades verificadas en v1.5.1:
1. Benchmark documentado de ~5,000+ inserciones/s, ~0.2ms de latencia media y <10MB de memoria.
2. ForensicModel empresarial (_forensic_audit_log) y decoradores declarativos @view con ordenamiento topológico de DDL.
3. Pools thread-safe síncronos y asíncronos (aiosqlite) con modo WAL, PRAGMA foreign_keys = ON y 27 suites de ejemplos.

Alcance técnico transparente: wsqlite está diseñado para SQLite embebido en nodo único; si necesitas clustering ACID distribuido multi-servidor, usa PostgreSQL. (Nota: ejecutar los 19 tests async requiere pytest-asyncio; los 325 tests síncronos pasan directamente).

Desliza la guía técnica de 7 diapositivas adjunta para ver la arquitectura Pydantic-a-SQLite.

¿Sigues manteniendo esquemas Pydantic y modelos ORM por separado en Python?

Pruébalo en 10s: pip install wsqlite
GitHub (MIT): https://github.com/wisrovi/wsqlite

#Python #SQLite #Pydantic #OpenSource #WisroviSuite
