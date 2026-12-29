# Migraciones sin Alembic: Adición automática de columnas con TableSync.

¿Por qué añadir un campo opcional a un modelo Pydantic debería obligarte a generar y correr una migración de Alembic? TableSync de wsqlite añade columnas faltantes de forma automática.

La mayoría de desarrolladores en Python que usan SQLite se conforman con SQL en texto plano propenso a inyecciones o arrastran ORMs gigantes que complican los microservicios. Cuando el esquema cambia, las aplicaciones fallan por columnas ausentes o bloqueos de base de datos.

En el Día 02 de la serie wsqlite, exploramos **TableSync & Zero-Downtime Column Addition**:
- Integración nativa con Pydantic v2 para validación estricta en runtime.
- Migraciones automáticas de columnas con TableSync sin archivos de migración manuales.
- Pool de conexiones seguro multihilo con modo WAL por defecto (+5.000 inserciones/seg).

```python
from typing import Optional
from pydantic import BaseModel
from wsqlite import WSQLite

# Initial Model
class UserV1(BaseModel):
    id: int
    name: str

db = WSQLite(UserV1, "app.db")
db.insert(UserV1(id=1, name="Alice"))

# Later: Add a new column to the model
class UserV2(BaseModel):
    id: int
    name: str
    email: Optional[str] = None  # New column!

# Re-initializing instantly executes ALTER TABLE ADD COLUMN
db2 = WSQLite(UserV2, "app.db")
db2.insert(UserV2(id=2, name="Bob", email="bob@example.com"))
print(db2.get_all())
```

Revisa la guía adjunta de 7 diapositivas con diagramas de flujo, análisis de fallos y benchmarks.

Repositorio: https://github.com/wisrovi/wsqlite
PyPI: https://pypi.org/project/wsqlite/

#Python #SQLite #Pydantic #FastAPI #ArquitecturaSoftware #DevOps #WisroviSuite
