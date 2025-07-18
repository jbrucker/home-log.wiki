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
        values: Map[string,string]
        units: string[*]
    }
    class Reading {
        timestamp: Datetime
        created_by: User
        values: Map[string,Any]
    }
    class Location {
        name
        address
        coordinates?
    }
```

The `id` attribute of model classes is not part of the domain model, hence not shown.

In `DataSource` the `values` is a dict of `measurement_name`: `unit_name` for values measured by the data source.

In `Reading` the `values` is a dict of `measurement_name`: `value`, where `value` is the actual (numeric) value of some measurement. The `timestamp` is the date/time of the reading value, which may not be same as when the values were entered (`created_at`).

`Reading.values` may be implemented as a dict (Map), with value names as keys.