```text
backend/
├── app/                                   # Main application package
│   ├── api/                               # API layer (routes and dependencies)
│   │   └── v1/                            # Versioned API namespace
│   │       ├── deps.py                    # Dependency injection utilities (e.g., current user)
│   │       └── routers/                   # Routers split by domain
│   │           ├── auth.py                # Authentication endpoints (login, register)
│   │           ├── entries.py             # Endpoints for data entries
│   │           ├── sources.py             # Endpoints for home data sources
│   │           └── users.py               # Endpoints related to user accounts
│   ├── core/                              # Application configuration
│   │   └── config.py                      # Settings management via Pydantic and environment
│   ├── crud/                              # CRUD logic for database models
│   │   ├── entry.py                       # Create, read, update, delete for entries
│   │   ├── source.py                      # CRUD for data sources
│   │   └── user.py                        # User-related database operations
│   ├── db/                                # Database initialization and session management
│   │   ├── base.py                        # SQLAlchemy base model class
│   │   └── session.py                     # Async session and engine setup
│   ├── models/                            # SQLAlchemy ORM model definitions
│   │   ├── entry.py                       # Entry model (timestamped data for sources)
│   │   ├── source.py                      # Source model (e.g., water, electricity meters)
│   │   └── user.py                        # User model
│   ├── schemas/                           # Pydantic schemas for request/response validation
│   │   ├── entry.py                       # Entry-related schemas
│   │   ├── source.py                      # Source-related schemas
│   │   └── user.py                        # User-related schemas
│   └── main.py                            # FastAPI application entry point
├── docker-compose.yml                     # Docker Compose configuration for multi-service setup
├── Dockerfile                             # Backend Docker image build instructions
├── .env                                   # Environment variables used in config and Docker
└── requirements.txt                       # Python dependencies
```

## Use SQLAlchemy Only or SQLAlchemy + Pydantic?

