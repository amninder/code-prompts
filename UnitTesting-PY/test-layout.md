# Test layout

Structure of the `tests/` directory:

```text
tests/
  __init__.py
  conftest.py              # autouse database fixture and other shared fixtures
  factories/               # factory_boy factories, one file per model
    __init__.py
    user_factory.py
  models/                  # mirrors myapp/models/
    test_user.py
  api/                     # mirrors myapp/api/
    support.py             # shared base TestCase for API tests
    test_users.py
```

Rules:

- `tests/` mirrors the source package. Every directory has an `__init__.py`.
- One test file per source module, named `test_<module>.py`.
- Put helpers and base classes shared by a folder in `support.py` next to the tests that use them.
- Put fixtures that many tests need in the nearest `conftest.py`.
- Keep the factories in `tests/factories/` and import them with `from tests.factories import ...`.
- Keep each test independent. Rely on the autouse database fixture, not on test order.
