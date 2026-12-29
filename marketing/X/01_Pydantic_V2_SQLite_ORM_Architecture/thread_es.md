### Tweet 1/3
Mantener un BaseModel de Pydantic v2 para validar datos y aparte otro modelo ORM o SQL crudo para SQLite genera drift silencioso en cada cambio de campo.

wsqlite (v1.5.1, MIT) convierte tu BaseModel en la única fuente de verdad. 🧵

### Tweet 2/3
from pydantic import BaseModel
from wsqlite import WSQLite

class User(BaseModel):
    name: str

db = WSQLite(User, "app.db")
db.insert(User(name="Ada"))

WAL + FK ON, ForensicModel, @view y ~5k+ inserts/s (benchmark/run.py).

### Tweet 3/3
Pensado para SQLite en un nodo (usa PostgreSQL para clústeres ACID distribuidos); tests async requieren pytest-asyncio.

pip install wsqlite

¿Sigues duplicando esquemas Pydantic y ORM?
https://github.com/wisrovi/wsqlite

#Python #Pydantic #WisroviSuite
