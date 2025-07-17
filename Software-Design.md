
## REST Service for Backend

For a service using FastAPI, SqlAlchemy with ORM, and Pydantic,
a possible structure is:


### Project Structure

Packages have `__init__.py` files that are not shown here.
```bash
.env                            # Env variable definitions. Not committed to Git.
sample.env                      # Sample .env, with explanations.
backend/
├── app/
│   ├── routers/
│   │   ├── v1/                 # REST handlers for endpoints
│   │   │   ├── data_sources.py # Service handlers for "device" endpoints, e.g. an electric meter
|   │   │   ├── locations.py
│   │   │   ├── readings.py
│   │   │   ├── users.py
│   │   │   └── auth.py
│   ├── core/
│   │   ├── config.py           # App settings. Access to env variables and other app settings.
│   │   ├── database.py         # Database connection and session management
│   │   └── security.py         # Auth utilities
│   ├── data_access/            # Data access operations. Other names: data, persistence, storage
│   │   ├── base_dao.py         # Common code for DAO methods
│   │   ├── data_source_dao.py 
│   │   ├── ...
│   │   ├── 
│   │   └── users_dao.py
│   ├── models/                 # ORM models. Initially all models in a single file (models.py)
│   │   ├── data_source.py 
│   │   ├── ...
│   │   └── user.py
│   ├── schemas/                # Schema for models, including validation and serialization using Pydantic
|   |   |                       # Like models, initially these are in a single file schemas.py
│   │   ├── data_source.py      # Too much name confusion.
│   │   └── user.py
│   ├── services/               # Business logic
│   │   ├── home_service.py
│   │   └── sensor_service.py
│   ├── utils/
│   │   ├── jwt.py              # JWT token creation, validation, and data extraction
│   │   └── validators.py       # (Optional) Custom Pydantic validators. May be in schemas
│   └── main.py                 # FastAPI app initialization
├── tests/
│   ├── conftest.py             # Session level test configuration, i.e. startup and shutdown
│   ├── fixtures.py             # Test fixtures, available in tests using dependency injection
│   └── test_*.py               # Unit tests
├── migrations/                 # Alembic migrations
├── requirements.txt
├── README.md                   # README for the backend component
└── setup.cfg                   # Old-style "conf" file, used for pytest configuration, at least.
```

### Key Files Explained

#### 1. Database Layer and ORM

Using SqlAlchemy ORM for persistence operations. 
All models should extend a common `Base` class, which is defined in `core/database.py`
since it needs the database engine to perform any schema operations.

For models I use the SqlAlchemy 2.0 syntax, including `Mapped[type]` and `mapped_column`,
which differs from syntax used in most tutorials and examples.

For primary keys, I considered using UUID, especially chronologically ordered UUID (UUIDv7).
But most classes would not see a real benefit and UUID requires 16 bytes compared with 4 bytes
for an Integer id.

For measurements, I plan to use UUID so that measurements can be recorded off-line on Android devices,
without risk of id collision.

```python
"""User model"""
from datetime import datetime
from sqlalchemy import String, Integer, TIMESTAMP
from sqlalchemy.orm import Mapped, mapped_column, relationship
# database knows about the engine, so let it create a shared Base class
from app.core.database import Base, db
from app.config.config import MAX_EMAIL, MAX_NAME

class User(Base):
    __tablename__ = "users"

    id: Mapped[int] = mapped_column(primary_key=True, nullable=False)
    email: Mapped[str] = mapped_column(String(MAX_EMAIL), unique=True, nullable=False)
    username: Mapped[str] = mapped_column(String(MAX_NAME))
    created_at: Mapped[datetime] = mapped_column(TIMESTAMP(timezone=True), nullable=False, 
                                                 server_default=func.now())
```
Using server-side operations like `server_default=func.now()` with async code throws exceptions.
This is a known issue. So in actual code I replace server-side operations with client-side
such as:
```python
def utcnow() -> datetime:
    """Return the current datetime as a timezone aware value."""
    return datetime.now(timezone.utc)

class User(Base):
    ...
    created_at: Mapped[datetime] = mapped_column(TIMESTAMP(timezone=True), nullable=False, 
                                                 default=utc_now)
```

#### 2. Pydantic Schemas

Pydantic schemas perform data validation and provide some serialization/deserialization to/from JSON.
FastAPI makes considerable use of this in REST API endpoints, which eliminates a lot of routine serialization code.
For example, a schema object can be used a parameter and FastAPI will automatically populate it from the request body,
or the return type can be specified as a schema class and FastAPI will automatically construct the a JSON or XML return body using the data.

I use the Pydantic v2 syntax for `model_config` instead of `Config` inner class.

```python
class UserCreate(BaseModel):
    """User attributes that are specified to create a new User entity."""
    email: EmailStr
    username: Optional[str] = None

class User(UserCreate):
    """The complete User schema."""
    id: int
    # In model classes, these default to current time
    created_at: datetime = datetime.now(timezone.utc)
    updated_at: datetime = datetime.now(timezone.utc)
    # model_config replaces the Config inner-class in Pydantic 2.0
    model_config = ConfigDict(from_attributes=True)
```

#### 3. Persistence (CRUD) Operations

I decided to use async code for ORM persistence operations because it offers 2X - 10X higher
throughput when used with FastAPI (according to claims).  
Another motivating factor is deployment:
the database may be on a separate (virtual) server and in any event is containerized,
so network latency may offer significant delay. Async code is a good way to avoid 
tying up threads of execution waiting for database operations.

Initially I am not using classes for CRUD methods -- just plain functions.
May change this if the class-based approach offers opportunity for code reuse.

This decision has a big effect on the code. You need specialized database drivers
along with the corresponding URL, e.g. `postgresql+async://hostname/db_name`).
Even the unit test code is affected.

In CRUD functions, the **input** is a *schema object* and any returned entities are **model object(s)**.
Deepseek recommended that return values be schema objects. I think its too much coupling (trying to guess
what the caller wants to do with the object) and unnecessary overhead (converting models returned by
SqlAlchemy into schema instances).

```python
async def create_user(session: AsyncSession, user_data: schemas.UserCreate) -> models.User:
    """Add a new user to persistent storage, assigning a user.id and creation date.

    :param session: database connection "session" object
    :param user_data: schema object containing attributes for a new user entity
    :returns: a User model object populated with values of the corresponding User entity
    :raises IntegrityError: if uniqueness constraint(s) violated
    :raises ValueError: if any required values are missing or invalid
    """
    user = models.User(**user_data.model_dump())
    session.add(user)
    await session.commit()
    await session.refresh(user)
    return user
```


#### 4. API Endpoints (FastAPI route handlers)

The API endpoints try to follow REST design guidelines, and implemented using FastAPI.

`Depends` performs dependency injection. Most of the example code on the Internet uses
misleading names for the database session. There are mountains of code
like this:
```python
   db: AsyncSession = Depends(get_db)
```
The type hint (`AsyncSession`) is a clue that this is bogus.

```python
from fastapi import APIRouter, Depends, HTTPException
from app import schemas
from app.core.database import get_session
from app.data_access import user_dao

router = APIRouter(prefix="/api/v1/measurements", tags=["measurements"])

@router.post("/users", response_model=schemas.User)
async def create_user(user: schemas.UserCreate, session: AsyscSession = Depends(get_session)):
    user = await user_dao.create_user(session, obj_in=measurement)
    return user

```

#### 5. Service Layer (`app/services/sensor_service.py`)

This code provided by a coding Chatbot. I haven't tried it yet.

```python
from app.db import crud, schemas
from app.db.session import get_db

class SensorService:
    def __init__(self):
        self.crud = crud.CRUDMeasurement()

    async def add_measurement(
        self, measurement: schemas.MeasurementCreate, db: AsyncSession
        ) -> schemas.MeasurementResponse:
        # Add business logic (e.g., validate sensor exists)
        return await self.crud.create(db, obj_in=measurement)
```

### Design Principles 

According to the code generating Chat-bots, this code shows:

1. **Separation of Concerns**:
   - `models.py`: Pure database schema (SQLAlchemy)
   - `schemas.py`: API data contracts (Pydantic)
   - `user_dao.py`: Database operations
   - `services/`: Business logic
   - `routers/`:  Route handling

2. **Async First**:
   - Use `asyncpg` + SQLAlchemy 2.0 async sessions
   - All endpoints are `async def`

3. **Validation Layers**:
   - Pydantic: Validates API input/output
   - SQLAlchemy: Enforces database constraints

4. **Testability**:
   - Isolated service layer for easy mocking
   - Example test:
     ```python
     async def test_create_measurement(async_client):
         response = await async_client.post(
             "/homelog/v1/measurements/",
             json={"sensor_id": 1, "value": 42.5}
         )
         assert response.status_code == 200
         assert response.json()["value"] == 42.5
     ```

This structure promotes:

- **Maintainability**: Clear boundaries between components
- **Scalability**: Ready for distributed systems
- **Consistency**: Matches your exact database schema
- **Documentation**: Auto-generated OpenAPI specs (`/docs` endpoint)
