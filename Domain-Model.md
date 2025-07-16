Initial domain model

```mermaid
classDiagram
    User --> "*" DataSource: owns
    DataSource <-- "*" Reading: values from
    DataSource --> "0..1" Location

    class User {
        email: EmailStr
        username: string
        created_at: Datetime
        updated_at: Datetime

    }
    class DataSource {
        name: string
        description: string
        owner: User
        value_names: string[*]
        units: string[*]
    }
    class Reading {
        created_at: Timestamp
        created_by: User
        values: Any[*]
    }
    class Location {
        name
        address
        coordinates?
    }
```

The `id` attribute of model classes is not part of the domain model, hence not shown.

`Reading.values` may be implemented as a dict (Map), with value names as keys.