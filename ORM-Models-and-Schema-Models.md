[ORM Models](#orm-table-models) describe the structure of entity objects that are persisted to database or other persistent storage.  SqlAlchemy defines the syntax for ORM Models.

[Schema Models](#schema-models) describe how entity objects are represented. Schema models also provide validation rules and serialization/deserialization. Pydantic defines the syntax for Schema models.

You can [Populate a ORM Model from a Schema Model](#populate-a-orm-model-from-a-schema-model) and vice versa.

[Referenced Objects and Reverse Relationships](#referenced-objects-and-reverse-relationships), how to define an attribute for an object referenced by a foreign key, and how to create a corresponding reverse relationship. By default, SqlAlchemy uses *lazy instantiation* but you can require *eager instantiation* either in the schema or as an option in a query.

[Validation](#validation) can be done by Pydantic or SqlAlchemy.

## ORM Table Models

The **SqlAlchemy 2.0** official style is:

```python
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column
from sqlalchemy import Integer, String
from sqlalchemy.ext.async import AsyncAttrs

class Base(AsyncAttrs, DeclarativeBase):
    pass

class User(Base):
     __tablename__ = "users"
    id: Mapped[int] = mapped_column(primary_key=True)
    username: Mapped[str] = mapped_column(String(50), nullable=False)

class UserPassword(Base):
    __tablename__ = "user_passwords"
    hashed_password: Mapped[str] = mapped_column(String, nullable=False)
    user_id: Mapped[int] = mapped_column(ForeignKey("users.id", ondelete="CASCADE"), nullable=False)
```
Inferred values can be omitted, such as `Integer` for primary key(in code above). 
You can completely omit `mapped_column` and accepted inferred or default values, as in:

```python
     username: Mapped[str]  # inferred column type is `String`
```

Explanation

- `Mapped[int]` is a generic marker meaning "this is an ORM-mapped attribute"
- `mapped_column(...)` creates a Column object under the hood, but designed to work with Python typing.
- in `mapped_column` it is **not necessary** to specify the datatype if it can be inferred from the type hint.
- the entire `mapped_column` can be omitted if you want the default datatype and inferred properties, i.e.
  `username: Mapped[str]` defaults to `mapped_column('String', nullable=True)`
- specify the data type if you need to add detail (`String(50)` or `DateTime(timezone=True)`), disambiguate, or add options:
  `created_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), nullable=False)`

## Old-Style ORM Models

Prior to SqlAlchemy 2.0, ORM table models were written as:
```python
Base = declarative_base()

class User(Base):
    __tablename__ = "users"
    id = Column(Integer, primary_key=True, nullable=False)
    username = Column(String(50), unique=True, nullable=False)
```
Reasons for the change in SqlAlchemy 2.0:
- Type hints to enable type checking tools
- "Clarity" (ha!)

## Schema Models

You can have multiple Pydantic schema models for one persistence model.
Each schema provides a subset of attributes for a particular purpose.

```python
import pydantic
from pydantic import EmailStr
from datetime import datetime, timezone

class UserCreate(pydantic.BaseModel):
    """User attributes that are given to a service endpoint to create a new User entity."""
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
or:
```python
    model_config = ConfigDict(from_attributes=True, model_class="User")
```

## Populate a ORM Model from a Schema Model

Any of these techniques can be used.

**1. Use `**user_data.model_dump()` (Pydantic v2) or `**user_data.dict()` (v1 or v2)**
```python
def save_user(user_data: schemas.UserCreate):
    user = models.User(**user_data.model_dump())
```
- This assumes attribute names in `UserCreate` schema match those in `User` model.

**2. Explicit Assignment of Attributes**

```python
def save_user(user_data: schemas.UserCreate):
    user = models.User(
             username=user_data.username,
             email=user_data.email
           )
```
- Requires manual updating if new attributes added to model and schema.


**3. Factory method in User model or UserCreate schema**

Define your own method to perform the conversion.
Models should not depend on schema, so put the method in UserCreate schema or a separate factory class:
```python
def save_user(user_data: schemas.UserCreate):
    user = user_data.as_model()

# schemas class
class UserCreate(BaseModel):

    def as_model(self) -> models.User:
        return models.User(username=self.username, email=self.email)
```

## Validation

Validation is done by Pydantic.

1. **Schema classes** automatically apply validation rules when you create a new schema object, but not if you assign a new value to an object.
   ```python
   import schemas
   user = schema.UserCreate(username="Santa", email="santa@xmas.org")
   # but doesn't validate email here:
   user.email = "santa@"
   ```

2. **`model_validate(obj)** class method validates the parameter. `obj` can be a model, a dict, or another schema object and returns a new Pydantic model instance.
   ```python
   import schemas
   user_in = schemas.UserCreate(username="Santa", email="santa@xmas.org")
   # validate & create a different schema object (User)
   user = schemas.User.model_validate(user_in)

   data = {'username': 'harry', 'email': 'hackers@com'}
   user = schemas.User.model_validate(data)
   # raises ValidationError because 'email' is malformed
   ```

3. `model_validate_json(json_data)` validate JSON data (against a schema class) and returns an instance of the schema class. 


## Update an Existing Model Instance from a Pydantic Schema instance

Suppose `user` is an existing SqlAlchemy model (`models.User`) and `user_data` is a schema instance (`schemas.User`).
To update only explicitly set fields:

```python
update_data = user_data.model_dump(exclude_unset=True)

for field, value in update_data.items():
    setattr(user, field, value)
```


## Referenced Objects and Reverse Relationships

A `DataSource` model contains a `owner_id` foreign key referencing the primary key of a `User`:
```python
class DataSource(Base):
    """A source of data values, such as a meter or sensor."""
    __tablename__ = "data_sources"
    id: Mapped[int] = mapped_column(primary_key=True, nullable=False)
    name: Mapped[str] = mapped_column(String(MAX_NAME), nullable=False)
    owner_id: Mapped[int] = mapped_column(
                                    Integer,
                                    # Poor Abstraction: "users.id" instead of User.id
                                    ForeignKey("users.id", ondelete="SET NULL"),
                                    nullable=True
                                    )
```
You can define an attribute for the object referenced by `owner_id`:
```python
class DataSource(Base):

    owner: Mapped[User] = relationship("User")
```

By default, SqlAlchemy uses *lazy instantiation* so that this query:
```python
source_id = 1
source = await session.get(DataSource, source_id)
```
does **not instantiate** the `source.owner` reference. `owner` is lazily instantiated when referenced in code:
```python
owner_name = source.owner.name  # owner (User) is instantiated
```
this can cause an async error ("Missing Greenlet") or session expired error if done outside the scope of the session.

### Eager Instantiation in Query

To request that `owner` be populated in the query for DataSource, use:
```python
source = await session.get(DataSource, source_id, 
                           options=[joinedload(DataSource.owner)])
```
`joinedload` uses a JOIN so that both objects are fetched in a single query.

To do the same thing is a `select` statement:
```python
stmt = select(DataSource).options(joinedload(DataSource.owner)).where(DataSource.id == source_id)
result = await session.execute(stmt)
source = result.scalar_one_or_none()
```

An alternative to `joinedload` is `selectinload`, which uses 2 queries but may be better for large 1-to-many collections.

### Reverse Relationships

To define a synchronized, 2-way association use one of these options in the `relationship`:

- `backpopulates` - an explicit, 2-sided definition
- `backref` - 1-side defined both ends of the relationship

Both of these can be used with other options for lazy/eager instantiation, cascading (deletion), 1-to-many, and whether each end should be a list or single value.

### Reverse Relationship using `back_populates`

Explicitly define each end of the association. Each end may have different options.

```python
class User(Base):
    __tablename__ = "users"
    id: Mapped[int] = mapped_column(primary_key=True)
    ...
    data_sources: Mapped[list[DataSource]] = relationship(
                      "DataSource",          # can omit class name if it can be inferred.
                      backpopulates="user",
                      cascade="all, delete-orphan",
                      lazy="select"  # lazily load objects when accessed
                      )

class DataSource(Base):
    __tablename__ = "data_sources"
    id: Mapped[int] = mapped_column(primary_key=True)
    owner_id: Mapped[int] = mapped_column(
                      Integer,
                      ForeignKey("users.id", ondelete="SET NULL"),
                      nullable=True
                      )
    owner = relationship("User",
                      back_populates="data_sources",
                      lazy="joined"   # use JOIN to eagerly fetch related object
                      )
```

### Reverse Relationship using `backref`
   
One end declares and controls both ends of the relationship.

```python
from sqlalchemy.orm import backref

class User(Base):
    __tablename__ = 'users'
    id = mapped_column(Integer, primary_key=True)
    data_sources = relationship("DataSource", backref="user")
```

This automatically creates the `user` attribute on `UserPassword`.

If you want to customize the other side, use `backref(...)` with parameters:

```python
user_password = relationship(
    "UserPassword",
    backref=backref("user", lazy="joined", cascade="all, delete")
)
```

How `back_populates` and `backref` differ:

| Feature                  | `back_populates`                              | `backref`                                    |
| ------------------------ | --------------------------------------------- | -------------------------------------|
| **Explicit declaration** | Declare relationships on **both sides**       | Declare **both sides in one place**  |
| **Control**              | Greater control; each side has its own config | Both sides share config              |
| **Clarity**              | Explicit; easier to read in large schemas     | More concise for simple relationships |
| **Customization** | Each side can have independent `cascade`, `lazy`, etc. | Must use `backref()` to customize other side |


## User - UserPassword Example


### Using `back_populates` (explicit, two-sided)

```python
class User(Base):
    __tablename__ = 'users'
    id = mapped_column(Integer, primary_key=True)
    user_password = relationship("UserPassword", back_populates="user",
                    uselist=False)  # 1-to-1 relationship

class UserPassword(Base):
    __tablename__ = 'user_passwords'
    id = mapped_column(Integer, primary_key=True)
    user_id = mapped_column(ForeignKey("users.id", ondelete="cascade"))
    user = relationship("User", back_populates="user_password")
```

This requires you to define the relationship on **both sides**, and each side can have its own configuration 
(e.g., `lazy`, `cascade`, `uselist`, etc.).

---

### Using `backref` (automatic, one-sided)



## When to Use

| Use `back_populates` when...                                          |
| --------------------------------------------------------------------- |
| You want **fine-grained control** over each side                      |
| You need to **customize `lazy`, `cascade`, or `uselist`** differently |
| You want **explicit clarity** in model definitions                    |

| Use `backref` when...                                            |
| ---------------------------------------------------------------- |
| You want **concise code** for simple bidirectional relationships |
| Both sides can share the same configuration                      |


- `back_populates` is **explicit, flexible**, and preferred in complex or production-grade code.
- `backref` is **concise and automatic**, suitable for simpler cases.
- Should **not use both together** on the same relationship.  Use one or the other.

