# Luhn validator and card brand detector

Create a small module with a Luhn checksum validator and a card brand detector for payment card numbers (PANs). Follow this project's existing conventions for layout, naming, docstrings and tests. If the project has no suitable utils package, create one.

## Dependency

This module depends on `normalize_pan` and the PAN constants (`PAN_MIN_LENGTH`, `PAN_MAX_LENGTH`, `PAN_SEPARATORS`). They are specified in the prompt file `pan.md`. Read `pan.md` and implement it first if `normalize_pan` and those constants don't exist yet. Don't redefine them here. Import `normalize_pan` relatively: `from .pan import normalize_pan`.

## 1. Constants

In the card constants module created by `pan.md`, add:

```python
import re
from enum import StrEnum

class CardBrand(StrEnum):
    """Card brands that can be recognised from the first digits (the BIN)."""
    VISA = "visa"
    MASTERCARD = "mastercard"
    AMEX = "amex"
    DISCOVER = "discover"

CARD_BRAND_PATTERNS: dict[CardBrand, re.Pattern[str]] = {
    CardBrand.VISA: re.compile(r"^4"),
    CardBrand.MASTERCARD: re.compile(r"^(5[1-5]|222[1-9]|22[3-9]\d|2[3-6]\d{2}|27[01]\d|2720)"),
    CardBrand.AMEX: re.compile(r"^3[47]"),
    CardBrand.DISCOVER: re.compile(r"^(6011|65|64[4-9])"),
}
```

Put a docstring under `CARD_BRAND_PATTERNS`: "Prefix pattern for each brand. The patterns do not overlap, so the first match wins."

## 2. Luhn module

Create `utils/luhn.py` with the module docstring "Luhn checksum and card brand detection." and two pure functions:

- `luhn_valid(pan: str) -> bool`
  - Normalize with `normalize_pan`. Return `False` if it returns `None`.
  - Walk the digits from the right with `enumerate(reversed(digits))`. Double every second digit (odd positions, counting from 0). If the doubled value is above 9, subtract 9.
  - Sum all the digits, and return `total % 10 == 0`.
  - The docstring should say this catches typos, not fake numbers, and says nothing about whether the card exists.
- `detect_brand(pan: str) -> CardBrand | None`
  - Normalize with `normalize_pan`. Return `None` if it returns `None`.
  - Loop over `CARD_BRAND_PATTERNS.items()`, and return the first brand whose pattern matches the digits with `.match`. Otherwise return `None`.
  - The docstring should say it only looks at the prefix and does not run the Luhn check.

Requirements:

- Pure functions: no I/O, no logging, no side effects, and no exceptions raised for bad input.
- Never log or echo the card number.
- Write a Google-style docstring with `Args:` and `Returns:` on every function and class. Make it Sphinx-friendly, and use double backticks for literals and `:class:` cross-references.
- Add full type hints.

## 3. Tests

Write the tests as `unittest.TestCase` classes and use assert methods such as `assertIs`, `assertEqual` and `assertIsNone`, not bare `assert`. Use `subTest` for the looped cases. Use only these well-known processor test numbers:

```python
VISA = "4111111111111111"
MASTERCARD = "5555555555554444"
MASTERCARD_2_SERIES = "2223003122003222"
AMEX = "378282246310005"
DISCOVER = "6011111111111117"
```

`luhn_valid`:

- All five test numbers return `True`.
- Changing the last digit of each by one returns `False`.
- Spaces and dashes are ignored: `"4111 1111 1111 1111"`, `"4111-1111-1111-1111"`, `"3782 822463 10005"`.
- Malformed input returns `False`: empty string, letters, mixed digits and letters, too short (12 digits), too long (20 digits), and full-width non-ASCII digits.

`detect_brand`:

- Each brand is detected from its prefix, including these edge cases: `"6500000000000001"` and `"6440000000000000"` are Discover, `"2720999999999999"` and `"2221000000000000"` are Mastercard, and `"4111 1111 1111 1111"` is Visa.
- These return `None`: `"9111111111111111"` (unknown prefix), `"2220000000000001"` and `"2721000000000000"` (just outside the Mastercard 2-series range), `""` and `"abc"`.

## Done when

- The module, constants and tests exist and follow the project's lint and format config.
- The test suite passes, and you've run it to confirm.
- Summarize the files you created.
