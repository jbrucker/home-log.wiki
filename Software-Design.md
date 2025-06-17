
## REST Service for Backend

For a service using FastAPI, SqlAlchemy with ORM, and Pydantic,
a possible structure is:


### Project Structure

```bash
homelog/
├── app/
│   ├── api/
│   │   ├── v1/
│   │   │   ├── __init__.py
│   │   │   ├── homes.py
│   │   │   ├── sensors.py
│   │   │   ├── measurements.py
│   │   │   └── auth.py
│   ├── core/
│   │   ├── __init__.py
│   │   ├── config.py       # App settings
│   │   └── security.py     # Auth utilities
│   ├── db/                 # Other names: data, persistence, repositories, database, storage
│   │   ├── __init__.py
│   │   ├── models.py       # SQLAlchemy models (1:1 with schema)
│   │   ├── schemas.py      # Pydantic models
│   │   ├── crud.py         # Database operations
│   │   └── session.py      # Async database setup
│   ├── services/
│   │   ├── __init__.py
│   │   ├── home_service.py # Business logic
│   │   └── sensor_service.py
│   ├── utils/
│   │   ├── __init__.py
│   │   └── validators.py   # Custom Pydantic validators
│   └── main.py             # FastAPI app initialization
├── tests/
│   ├── __init__.py
│   ├── conftest.py         # Test fixtures
│   ├── test_api/           # API endpoint tests
│   └── test_services/      # Service layer tests
├── migrations/             # Alembic migrations
├── requirements.txt
└── README.md
```

### Key Files Explained

#### 1. Database Layer (`app/db/`)
```python
# models.py (SQLAlchemy - exact schema match)
from sqlalchemy import Column, Integer, String, Float, DateTime, Boolean, ForeignKey
from sqlalchemy.orm import declarative_base

Base = declarative_base()

class Home(Base):
    __tablename__ = "homes"
    id = Column(Integer, primary_key=True)
    name = Column(String(100), nullable=False)
    address = Column(String(200))
    timezone = Column(String(50), default="UTC")

class Measurement(Base):
    __tablename__ = "measurements"
    id = Column(Integer, primary_key=True)
    sensor_id = Column(Integer, ForeignKey("sensors.id"), nullable=False)
    value = Column(Float, nullable=False)
    timestamp = Column(DateTime, nullable=False, server_default=func.now())
```

#### 2. Pydantic Schemas (`app/db/schemas.py`)
```python
from pydantic import BaseModel, Field
from datetime import datetime

class MeasurementCreate(BaseModel):
    sensor_id: int = Field(..., gt=0)
    value: float = Field(..., description="Sensor reading value")
    timestamp: datetime | None = None
    notes: str | None = Field(None, max_length=200)

    class Config:
        json_schema_extra = {
            "example": {
                "sensor_id": 1,
                "value": 42.5,
                "notes": "Evening peak usage"
            }
        }

class MeasurementResponse(MeasurementCreate):
    id: int
    class Config:
        from_attributes = True  # Enables ORM mode
```

#### 3. CRUD Operations (`app/db/crud.py`)
```python
from sqlalchemy import select
from app.db.models import Measurement

class CRUDMeasurement:
    async def create(self, db: AsyncSession, *, obj_in: MeasurementCreate) -> Measurement:
        db_obj = Measurement(**obj_in.dict(exclude_unset=True))
        db.add(db_obj)
        await db.commit()
        return db_obj

    async def get_by_sensor(
        self, db: AsyncSession, sensor_id: int, skip: int = 0, limit: int = 100
    ) -> list[Measurement]:
        result = await db.execute(
            select(Measurement)
            .where(Measurement.sensor_id == sensor_id)
            .offset(skip)
            .limit(limit)
        )
        return result.scalars().all()
```

#### 4. API Endpoints (`app/api/v1/measurements.py`)
```python
from fastapi import APIRouter, Depends, HTTPException
from app.db import crud, schemas
from app.db.session import get_db

router = APIRouter(prefix="/api/v1/measurements", tags=["measurements"])

@router.post("/", response_model=schemas.MeasurementResponse)
async def create_measurement(
        measurement: schemas.MeasurementCreate,
        db: AsyncSession = Depends(get_db)
        ):
    return await crud.CRUDMeasurement().create(db, obj_in=measurement)

@router.get("/sensor/{sensor_id}/", response_model=list[schemas.MeasurementResponse])
async def read_measurements(
        sensor_id: int, skip: int = 0, limit: int = 100,
        db: AsyncSession = Depends(get_db)
        ):
    return await crud.CRUDMeasurement().get_by_sensor(db, sensor_id, skip, limit)
```

#### 5. Service Layer (`app/services/sensor_service.py`)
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

1. **Separation of Concerns**:
   - `models.py`: Pure database schema (SQLAlchemy)
   - `schemas.py`: API data contracts (Pydantic)
   - `crud.py`: Database operations
   - `services/`: Business logic
   - `api/`: Only route handling

2. **Async First**:
   - Uses `asyncpg` + SQLAlchemy 2.0 async sessions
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
             "/api/v1/measurements/",
             json={"sensor_id": 1, "value": 42.5}
         )
         assert response.status_code == 200
         assert response.json()["value"] == 42.5
     ```

---

### How to Run

1. Initialize the database (Alembic):
   ```bash
   alembic upgrade head
   ```

2. Start FastAPI:
   ```bash
   uvicorn app.main:app --reload
   ```

3. Access docs:
   - OpenAPI: `http://localhost:8000/docs`
   - Redoc: `http://localhost:8000/redoc`


This structure promotes:
- **Maintainability**: Clear boundaries between components
- **Scalability**: Ready for distributed systems
- **Consistency**: Matches your exact database schema
- **Documentation**: Auto-generated OpenAPI specs

