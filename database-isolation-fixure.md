# Database isolation fixture

Give every test a clean database with one autouse fixture in `tests/conftest.py`. Adapt the import paths.

```python
"""Shared pytest fixtures."""

import pytest

import myapp.models  # noqa: F401  (registers all models on Base)
from myapp.db import Base, db_session, engine


@pytest.fixture(autouse=True)
def database():
    """Create fresh tables for every test and drop them afterwards.

    The thread-local session is removed before the tables are dropped.
    """
    Base.metadata.create_all(engine)
    yield
    db_session.remove()
    Base.metadata.drop_all(engine)
```

Rules:
- Import the models package so every table is registered on `Base.metadata` before `create_all`.
- Create tables before each test. After it, remove the session first and then drop the tables.
- The fixture is autouse, so tests never request it and never clean up after themselves.
- Read the connection URI from an environment variable (for example `SQLALCHEMY_CONNECTION_URI`). When it is unset or empty, use in-memory SQLite, so tests need no setup.
- For in-memory SQLite, use `StaticPool` and `connect_args={"check_same_thread": False}`. Every connection then shares one database.

```python
from sqlalchemy import create_engine
from sqlalchemy.pool import StaticPool

engine = create_engine(
    "sqlite://",
    connect_args={"check_same_thread": False},
    poolclass=StaticPool,
)
```

- If the session is created with `autoflush=False`, call `db_session.flush()` or `commit()` before reading data back in a test.
- Use a real database (testcontainers) only for tests that need Postgres-specific behaviour.
