# Using factory_boy

Create test data with `factory_boy` factories in `tests/factories/`, one file per model.

`tests/factories/user_factory.py`:

```python
"""factory_boy factory for :class:`myapp.models.User`."""

from factory.alchemy import SQLAlchemyModelFactory
from factory.declarations import Sequence
from factory.faker import Faker

from myapp.db import db_session
from myapp.models import User


class UserFactory(SQLAlchemyModelFactory):
    """Build fake users. Rows are flushed into the shared ``db_session``."""

    class Meta:
        """Factory options: model, session and persistence mode."""

        model = User
        sqlalchemy_session = db_session
        sqlalchemy_session_persistence = "flush"

    email = Sequence(lambda n: f"user{n}@example.com")
    name = Faker("name")
```

`tests/factories/__init__.py`:

```python
"""factory_boy factories used to create mock data in tests."""

from .user_factory import UserFactory

__all__ = ["UserFactory"]
```

Usage in a test:

```python
from tests.factories import UserFactory

user = UserFactory()                       # defaults
other = UserFactory(email="a@example.com")  # override a field
db_session.commit()                        # only if the test needs a commit
```

Rules:

- Set `sqlalchemy_session` to the shared session and `sqlalchemy_session_persistence = "flush"`. Rows are flushed, not committed.
- Use `Sequence` for unique fields and `Faker` for realistic values.
- Use `SubFactory` for foreign keys, so related rows are created automatically.
- Re-export every factory in `tests/factories/__init__.py` and list it in `__all__`.
- Add a factory (and its export) whenever you add a model.
- Fake emails use `example.com`. Never put real personal, financial or credential data in a factory.
