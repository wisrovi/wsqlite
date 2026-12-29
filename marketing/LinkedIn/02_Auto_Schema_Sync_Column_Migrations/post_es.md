Sincronización Automática de Esquemas SQLite desde Modelos Pydantic v2 en Python

Añadir un campo opcional a un modelo Pydantic v2 no debería obligarte a escribir SQL ALTER TABLE a mano en herramientas locales o servicios FastAPI.

En wsqlite (v1.5.1, MIT, 4 dependencias core), TableSync y AsyncTableSync comparan tu tabla SQLite existente contra tu BaseModel de Pydantic y aplican automáticamente actualizaciones no destructivas ALTER TABLE ADD COLUMN al inicializar.

Capacidades clave verificadas:
- Única fuente de verdad: Añade un campo nuevo a tu BaseModel y WSQLite / TableSync reconcilia las columnas faltantes automáticamente mediante PRAGMA table_info.
- Paridad síncrona y asíncrona: TableSync y AsyncTableSync comparten el mismo flujo de reconciliación sobre modo WAL de SQLite y PRAGMA foreign_keys = ON.
- Límite seguro de migración: La sincronización automática gestiona columnas aditivas de forma segura, mientras que wsqlite.migrations cubre migraciones explícitas versionadas para cambios destructivos.

Instala y prueba:
pip install wsqlite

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

Límites honestos: La sincronización automática añade columnas nuevas sin eliminar ni renombrar columnas existentes en vivo, wsqlite está pensado para SQLite embebido en un solo nodo (usa PostgreSQL para clústeres ACID distribuidos), y ejecutar todos los tests requiere pytest-asyncio para los 19 casos async junto a los 325 tests síncronos.

¿Cómo mantienes sincronizados tus modelos Pydantic y tus tablas SQLite cuando evoluciona el esquema?

https://github.com/wisrovi/wsqlite

#Python #SQLite #Pydantic #FastAPI #WisroviSuite
