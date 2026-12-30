# Package marker: __init__.py

Create the package marker `__init__.py` for the card vault package (for example `vault/__init__.py`). See `README.md` in this prompt set for the full build order.

## 1. The file

It contains only a one-line module docstring and nothing else (no imports, no re-exports):

```python
"""The card vault. Tokenize, detokenize and delete cards using envelope encryption."""
```

Why it stays empty: the modules import each other with relative imports (`from .errors import ...`), and importing the package must not pull in the database, FastAPI or the key manager. Keeping `__init__.py` free of imports avoids import cycles and keeps `import <package>.vault.errors` cheap.

Create it first, before any other module in the package, and make sure the tests directory has a matching `__init__.py` so the test runner can find the tests.

## 2. Test

A single `unittest.TestCase` test: `import importlib; module = importlib.import_module("<package>.vault")` succeeds, has a non-empty `__doc__`, and defines no public names other than the standard module attributes (`[n for n in vars(module) if not n.startswith("_")] == []`).

## Done when

- `__init__.py` and its test exist and follow the project's lint and format config.
- The test suite passes, and you've run it to confirm.
- Summarize the files you created.
