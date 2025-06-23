## Why I Don't Like Pydantic

Duplication, duplication, duplication.

## Changed Syntax

Pydantic 2.0 has changed syntax:
```python
class User(BaseModel):
    id: int
    email: EmailStr
    username: Optional[str] = None

    # this is a class variable
    class Config:
        from_attributes = True
        model_class = 'User'   # this is the default
```
to
```python
class User(BaseModel):
    id: int
    email: EmailStr
    username: Optional[str] = None

    # this is a class variable
    model_config = {
        'from_attributes': True
        'model_class': 'User'
```

References:
- [Pydantic v2 Migration Guide](https://docs.pydantic.dev/latest/migration/#model-config-changes)
- [Pydantic Settings Reference for model_config](https://docs.pydantic.dev/latest/usage/model_config/)