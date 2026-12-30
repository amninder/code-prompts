# PAN normalizer

Create a small utility module that normalizes payment card numbers (PANs) before they are validated or hashed. Follow this project's existing conventions for layout, naming, docstrings and tests. If the project has no suitable utils package, create one.

## 1. Constants module

Create a constants module for card data (for example `constants/cards.py`) with:

- `PAN_MIN_LENGTH = 13`: shortest accepted card number, in digits.
- `PAN_MAX_LENGTH = 19`: longest accepted card number, in digits.
- `PAN_SEPARATORS = " -"`: characters people type between digit groups. They are stripped before any check.
- Put a short docstring under each constant.

If the project already has a constants location, use it.

## 2. Utility module

Create `utils/pan.py` with a module docstring ("Cleaning of card numbers (PANs) before they are checked or hashed.") and one pure function:

```python
def normalize_pan(pan: str) -> str | None:
```

Behavior:

1. Remove every character in `PAN_SEPARATORS` from the input. Use `str.translate` with `str.maketrans("", "", PAN_SEPARATORS)`.
2. Return `None` if what is left is not ASCII digits only. Check `digits.isascii() and digits.isdigit()`. Both checks are needed, because `isdigit()` alone accepts non-ASCII digits such as full-width ones.
3. Return `None` if the length is outside `PAN_MIN_LENGTH`..`PAN_MAX_LENGTH` inclusive.
4. Otherwise return the digits-only string.

Requirements:

- No I/O, no logging, no side effects, and no exceptions raised for bad input. Invalid input returns `None`.
- Never log or echo the card number.
- Write a Google-style docstring with `Args:` and `Returns:` sections. Make it Sphinx-friendly, and use double backticks for literals such as ``None``.
- Add full type hints.

## 3. Tests

Write the tests as a `unittest.TestCase` class and use assert methods such as `assertEqual` and `assertIsNone`, not bare `assert`. Cover:

- Spaces and dashes are stripped: `"4111 1111-1111 1111"` returns `"4111111111111111"`.
- Malformed input returns `None`. Use `subTest` for each of these cases: empty string, letters inside (`"41a1"`), too short (12 digits), too long (20 digits), and full-width non-ASCII digits.
- Boundary lengths of exactly 13 and exactly 19 digits are accepted.

## Done when

- The module, constants and tests exist and follow the project's lint and format config.
- The test suite passes, and you've run it to confirm.
- Summarize the files you created.
