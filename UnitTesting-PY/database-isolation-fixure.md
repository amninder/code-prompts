# Database isolation base test class

Give every test a clean database with one base test class. Every test class that touches the database inherits from it. Put it in `tests/base.py`. Adapt the import paths.

```python
"""Shared base class for tests that use the database."""

import os
import unittest

from sqlalchemy.pool import StaticPool

import myapp.models  # noqa: F401  (registers all models on Base)
from myapp.models.config import Base, configure_engines, db_session, engines

_URI = os.environ.get("SQLALCHEMY_CONNECTION_URI") or "sqlite://"

if _URI in ("sqlite://", "sqlite:///:memory:"):
    # In-memory SQLite: every connection must share the one database.
    configure_engines(
        {None: _URI},
        connect_args={"check_same_thread": False},
        poolclass=StaticPool,
    )
else:
    configure_engines({None: _URI})


class BaseTestClass(unittest.TestCase):
    """Parent of every test class that uses the database.

    Creates fresh tables before each test and drops them afterwards.
    """

    def setUp(self) -> None:
        """Create all tables on a clean database."""
        super().setUp()
        Base.metadata.create_all(engines[None])

    def tearDown(self) -> None:
        """Remove the thread's session, then drop all tables."""
        db_session.remove()
        Base.metadata.drop_all(engines[None])
        super().tearDown()
```

A test class uses it like this:

```python
"""Tests for the ``User`` model."""

from sqlalchemy.exc import IntegrityError

from myapp.models import User
from myapp.models.config import db_session

from tests.base import BaseTestClass


class UserTests(BaseTestClass):
    """Tests for :class:`myapp.models.User`."""

    def test_email_is_unique(self):
        """Two users cannot share an email address."""
        db_session.add(User(email="a@example.com", name="Ada", password_hash="x"))
        db_session.commit()
        db_session.add(User(email="a@example.com", name="Bob", password_hash="y"))

        with self.assertRaises(IntegrityError):
            db_session.commit()
```

Rules:

- Do not define a pytest `database()` fixture or any other autouse fixture for this. The base class does the work.
- Inherit from `BaseTestClass` instead of `unittest.TestCase` in every test class that uses the database. Tests that never touch the database may stay plain `unittest.TestCase`.
- `setUp` calls `Base.metadata.create_all(...)`. `tearDown` calls `Base.metadata.drop_all(...)`. Always call `super().setUp()` and `super().tearDown()` in subclasses that override them. In `tearDown`, call `db_session.remove()` before `drop_all`, so no open session holds locks on the tables.
- If a subclass defines its own `setUp`, call `super().setUp()` first, so the tables exist before it adds data.
- Import the models package in `tests/base.py` so every table is registered on `Base.metadata` before `create_all`.
- Read the connection URI from an environment variable (for example `SQLALCHEMY_CONNECTION_URI`). When it is unset or empty, use in-memory SQLite, so tests need no setup.
- For in-memory SQLite, use `StaticPool` and `connect_args={"check_same_thread": False}`. Every connection then shares one database.
- Engines are configured once, when `tests/base.py` is imported, not in every `setUp`.
- With several bind keys, loop in `setUp` and `tearDown`: `for key in bind_keys(): get_metadata(key).create_all(engines[key])`, and use `drop_all` in the same way.
- If the session is created with `autoflush=False`, call `db_session.flush()` or `commit()` before reading data back in a test.
- Use a real database (testcontainers) only for tests that need Postgres-specific behaviour.
