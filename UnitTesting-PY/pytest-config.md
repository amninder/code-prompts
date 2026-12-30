# Pytest config

Set up pytest with a root-level `pytest.ini`. If the project already has pytest config (`pytest.ini`, `pyproject.toml`, `tox.ini`), extend it instead of creating a second one.

```ini
[pytest]
asyncio_mode = auto
asyncio_default_fixture_loop_scope = function
testpaths = tests
markers =
    external: hits a live third-party service or sandbox
```

Rules:

- `asyncio_mode = auto` lets `async def` tests run without `@pytest.mark.asyncio`. It needs `pytest-asyncio`.
- `asyncio_default_fixture_loop_scope = function` gives each test its own event loop, so tests stay independent.
- `testpaths = tests` means a bare `pytest` only collects `tests/`.
- Register every custom marker in `markers`. Use `external` for tests that hit a live network service, and deselect them with `pytest -m "not external"`.
- Mock outbound HTTP with `respx` (httpx) instead of calling real services in normal tests.

Dev dependencies to include in the dev requirements file:

```text
pytest>=8.0
pytest-asyncio>=0.23
pytest-cov>=5.0
respx>=0.21
factory_boy>=3.3
```

Add `testcontainers[postgres]` only if tests need a real Postgres.

Run tests inside the project's virtualenv. `pytest` may not be on PATH outside it.
