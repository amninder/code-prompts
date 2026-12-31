# Prompt: `<pkg>/billing/__init__.py`

Read `README.md` in this prompt set first. It holds the shared constants, the models and the
conventions.

Create the package `<pkg>/billing/` with an `__init__.py` that holds **only a one-line module
docstring**, such as:

```python
"""Save a card and bill it every period, safely."""
```

Rules:

* No imports, no re-exports, no code. Each module is imported by its full path, for example
  `from <pkg>.billing.charge_service import ChargeService`, so importing the package stays free of
  side effects.
* Create `tests/billing/__init__.py` too (empty, with a docstring), and make sure every
  directory under `tests/` has an `__init__.py`.

Done when `python -c "import <pkg>.billing"` works.
