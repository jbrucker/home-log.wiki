## Backend

Uses SqlAlchemy and FastAPI.  Application deployed in a Docker container.
```
homelog/
├── app/
│   ├── core/
│   │   ├── config.py
│   │   └── db.py
│   ├── models/
│   │   └── user.py
│   └── main.py
├── db/
│   └── init.d/
│       └── 00-schema.sql
├── alembic/           <-- created later via Alembic init
├── docker-compose.yml
├── Dockerfile
├── requirements.txt
└── .env
```