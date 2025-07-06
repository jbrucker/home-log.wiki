Initial domain model

```mermaid
classDiagram
    User <-- "*" Device: owns
    Device <-- "*" Reading: read value of
    Device --> "0..1" Location

    class User {
        email: EmailStr
        username: string
        created_at: Datetime
        updated_at: Datetime

    }
    class DataSeries {
        name: string
        description: string
        owner: User
        unit: Enum~string~
    }
    class Reading {
        created_at: Timestamp
        created_by: User
        value: float | int
    }
    class Location {
        name
        address
        coordinates?
    }
```

The `id` attribute of model classes is not part of the domain model, hence not shown.