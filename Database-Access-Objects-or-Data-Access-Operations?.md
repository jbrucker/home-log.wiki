# CRUD Operations for Entities with SqlAlchemy ORM & Pydantic Schemas

Most code for CRUD operations using SqlAlchemy ORM is written as functions, at least the code I have seen.

In Java and Kotlin frameworks, these functions would be encapsulated in a *Data Access Object* class.  In Java, of course, all code must be in a class so you don't have much choice. :-)  DAO classes provide clarity and nice encapsulation.  Here's a comparison of approaches.

## Option 1: Functional Approach

DeepSeek recommends this approach for FastAPI applications.

```python
from typing import Optional
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession
from pydantic import EmailStr
from datetime import datetime, timezone
from . import schemas
from .models import User

async def get_user(session: AsyncSession, user_id: int) -> Optional[schemas.User]:
    """Get a user by ID and return as Pydantic schema."""
    stmt = select(User).where(User.id == user_id)
    result = await session.execute(stmt)
    if user := result.scalar_one_or_none():
        return schemas.User.model_validate(user)
    return None

async def get_user_by_email(session: AsyncSession, email: EmailStr) -> Optional[schemas.User]:
    """Get a user by email and return as Pydantic schema."""
    stmt = select(User).where(User.email == email)
    result = await session.execute(stmt)
    if user := result.scalar_one_or_none():
        return schemas.User.model_validate(user)
    return None

async def create_user(session: AsyncSession, user_data: schemas.UserCreate) -> schemas.User:
    """Create a new user from Pydantic schema."""
    user = User(
        email=user_data.email,
        username=user_data.username
    )
    session.add(user)
    await session.commit()
    await session.refresh(user)
    return schemas.User.model_validate(user)

async def update_user(
        session: AsyncSession,
        user_id: int,
        user_data: schemas.UserCreate
    ) -> Optional[schemas.User]:
    """Update user data from Pydantic schema."""
    stmt = select(User).where(User.id == user_id)
    result = await session.execute(stmt)
    if user := result.scalar_one_or_none():
        user.email = user_data.email
        user.username = user_data.username
        user.updated_at = datetime.now(timezone.utc)
        await session.commit()
        await session.refresh(user)
        return schemas.User.model_validate(user)
    return None

async def delete_user(session: AsyncSession, user_id: int) -> bool:
    """Delete a user by ID."""
    stmt = select(User).where(User.id == user_id)
    result = await session.execute(stmt)
    if user := result.scalar_one_or_none():
        await session.delete(user)
        await session.commit()
        return True
    return False
```

## Option 2: DAO Class Approach

Recommended for more complex applications.

```python
class UserDAO:
    def __init__(self, session: AsyncSession):
        self.session = session

    async def get(self, user_id: int) -> Optional[schemas.User]:
        stmt = select(User).where(User.id == user_id)
        result = await self.session.execute(stmt)
        if user := result.scalar_one_or_none():
            return schemas.User.model_validate(user)
        return None

    async def get_by_email(self, email: EmailStr) -> Optional[schemas.User]:
        stmt = select(User).where(User.email == email)
        result = await self.session.execute(stmt)
        if user := result.scalar_one_or_none():
            return schemas.User.model_validate(user)
        return None

    async def create(self, user_data: schemas.UserCreate) -> schemas.User:
        user = User(
            email=user_data.email,
            username=user_data.username
        )
        self.session.add(user)
        await self.session.commit()
        await self.session.refresh(user)
        return schemas.User.model_validate(user)

    async def update(
        self,
        user_id: int,
        user_data: schemas.UserCreate
    ) -> Optional[schemas.User]:
        if user := await self.get(user_id):
            user.email = user_data.email
            user.username = user_data.username
            user.updated_at = datetime.now(timezone.utc)
            await self.session.commit()
            await self.session.refresh(user)
            return schemas.User.model_validate(user)
        return None

    async def delete(self, user_id: int) -> bool:
        if user := await self.get(user_id):
            await self.session.delete(user)
            await self.session.commit()
            return True
        return False
```

## Key Improvements

1. **Type Safety**: All functions return proper Pydantic schema objects
2. **Schema Validation**: Inputs are validated using `UserCreate` schema
3. **Consistent Interface**: All operations return Pydantic models
4. **Time Handling**: Explicit UTC timezone handling for timestamps
5. **Modern Pydantic**: Uses `model_validate()` instead of deprecated `from_orm()`

## Usage in FastAPI Example

```python
from fastapi import APIRouter, Depends, HTTPException
from sqlalchemy.ext.asyncio import AsyncSession
from . import schemas
from .database import get_async_session
from .crud import get_user, create_user

router = APIRouter(prefix="/users", tags=["users"])

@router.post("/", response_model=schemas.User)
async def create_new_user(
    user_data: schemas.UserCreate,
    db: AsyncSession = Depends(get_async_session)
):
    if await get_user_by_email(db, user_data.email):
        raise HTTPException(status_code=400, detail="Email already registered")
    return await create_user(db, user_data)

@router.get("/{user_id}", response_model=schemas.User)
async def read_user(
    user_id: int,
    db: AsyncSession = Depends(get_async_session)
):
    if user := await get_user(db, user_id):
        return user
    raise HTTPException(status_code=404, detail="User not found")
```

## Recommendation

- **For FastAPI applications**, use the functional approach as it integrates seamlessly with FastAPI's dependency injection
- **For complex domain logic**, consider the DAO pattern to encapsulate business rules
- **Always convert to Pydantic schemas** at the boundary of your data layer to ensure proper validation and serialization


## SqlAlchemy Becoming More Async?

SqlAlchemy 2.0 appears to be making more operations async by default.  The async `select` method for example.

In version 1.x you need to write:
```python
from sqlalchemy.future import select

# usage (`models.User` is an SqlAlchemy "model" class that extends `Base`):
async def get_user_by_id(session: AsyncSession, user_id: int) -> models.User | None:
    stmt = select(models.User).where(models.User.id == user_id)
    result = await session.execute(stmt)
    return result.scalar_one_or_none()
``` 

but (according to Chat bots) in version 2.0 you can write simply:
```python
from sqlalchemy import select
```

---

## Should DAO operations return model objects or schema objects?

In the example code above, the CRUD operations return Pydantic **schema objects** instead of ORM **model objects**.

Returning Pydantic schema objects instead of SQLAlchemy model objects is an architectural choice that offers some important benefits, especially in web applications and API development. Here's why this pattern is recommended:

### 1. Separation of Concerns
- **SQLAlchemy Models** represent your database structure (data layer)
- **Pydantic Schemas** represent your API contracts (presentation layer)
  
By returning schemas, you enforce a clean separation between how data is stored and how it's presented.

### 2. Security & Data Filtering

SQLAlchemy models contain all fields, including sensitive ones you might not want to expose:
```python
# In your SQLAlchemy model
class User(Base):
    __tablename__ = "users"
    password_hash: Mapped[str] = mapped_column(String(255))  # Should NEVER be returned via API!
```

Pydantic schemas let you control exactly what gets exposed:
```python
class UserPublic(BaseModel):
    id: int
    email: EmailStr
    username: Optional[str]
    # No password_hash here!
```

**My View:** 
- This is unnecessary. A REST endpoint would serialize the result itself (typically JSON), or convert it to a schema object and let FastAPI do automatic serialization.
- This gives the REST endpoint a chance to catch validation errors itself, instead of doing it at the data access layer. 


### 3. Serialization Safety

SQLAlchemy objects:
- Contain circular relationships (e.g., `user.posts[0].author`)
- Have lazy-loaded attributes that may trigger unexpected DB queries
- Include SQLAlchemy-specific metadata that shouldn't be serialized

Pydantic schemas:
- Provide predictable serialization
- Explicitly define what can be serialized
- Prevent accidental data leaks or N+1 query problems

**My View:**
- Lazy instantiation can be useful at the application layer.  Unused data (esp. 1-to-many refs) is never retrieved from the database.
- On the other hand, if the session is closed before lazy attributes are instantiated it can cause an exception.
- The application layer would use Pydantic to perform serialization anyway, so there is no risk of leaking metadata or sensitive data.

### 4. Validation Guarantees

When you return a Pydantic schema:
```python
@router.get("/users/{id}", response_model=schemas.User)
async def get_user(id: int):
    # The response will be automatically validated against the schema
    return await crud.get_user(id)
```

You get automatic validation that:
- All required fields are present
- Data types match what your API promises
- No extra fields slip through

**My View:**
- The application layer (FastAPI function) can perform serialization itself. This gives it a chance to catch any validation or serialization errors.  
- A validation error would indicate the Pydantic `User` schema is inconsistent with the database constraints.

### **5. Versioning & API Stability**

If you need to change your database structure:
1. Your SQLAlchemy models can evolve independently
2. Your API contracts (Pydantic schemas) remain stable
3. You can support multiple schema versions simultaneously

**My View:**
- #1 seems like a good feature to have
- #3 seems like over future-proofing for most applications (YAGNI)


### 6. Performance Optimization

Pydantic schemas let you:

- Compute derived fields (e.g., `full_name = f"{first} {last}"`)
- Apply different serialization rules (e.g., datetime formatting)
- Exclude computationally expensive relationships when not needed

### When Might You Return SQLAlchemy Models Directly?

There are rare cases where bypassing schemas makes sense:

1. **Internal Microservice Communication** (when caller needs full ORM capabilities)
2. **Admin Interfaces** (where you need access to everything)
3. **Performance-Critical Bulk Operations** (though still risky)
4. **Want lazy instantiation of related objects**, esp. 1-to-many relations.

### Best Practice Implementation

The cleanest pattern is:
1. **Accept Pydantic schemas** as input (validation)
2. **Work with SQLAlchemy models** internally (business logic)
3. **Return Pydantic schemas** as output (serialization)

This approach gives you strong guarantees about data integrity while maintaining clean layer separation.

```python
# In your CRUD layer
async def create_user(db: AsyncSession, user_data: schemas.UserCreate) -> schemas.User:
    # Input validated by UserCreate schema
    db_user = User(**user_data.model_dump())  # Convert to SQLAlchemy
    db.add(db_user)
    await db.commit()
    return schemas.User.model_validate(db_user)  # Convert back to schema
```


