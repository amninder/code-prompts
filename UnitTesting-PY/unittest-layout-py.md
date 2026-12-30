# Test style and conventions

Match the style already used in the repo. For new tests, or in a new project, use the following.

Style:

- Write `unittest.TestCase` classes, run by pytest.
- Assert with `assertEqual(actual, expected)` and the other `assert*` methods. Do not use bare `assert`.
- Loop over cases with `self.subTest(...)`. Do not use `@pytest.mark.parametrize`.
- Use `unittest.mock` for patching and `self.addCleanup(...)` for teardown.
- Share setup through a base `TestCase` subclass (a temp directory, an app and `TestClient`, a fake service) and reuse it.
- Do not rewrite existing tests in another style unless asked.

Example:

```python
"""Tests for ``myapp.pricing``."""

import unittest

from myapp.pricing import apply_discount


class ApplyDiscountTests(unittest.TestCase):
    """Tests for :func:`myapp.pricing.apply_discount`."""

    def test_known_rates(self):
        """Each rate reduces the price by that percentage."""
        for price, rate, expected in [(100, 10, 90), (200, 50, 100), (80, 0, 80)]:
            with self.subTest(price=price, rate=rate):
                self.assertEqual(apply_discount(price, rate), expected)
```

Docstrings:

- Write a Google-style docstring for every test, helper, class and module, so Sphinx can build docs from them.
- Include `Args:` and `Returns:` where they apply.

Test data:

- Use fake or well-known public test values. Never use real personal, financial or credential data.
- Fix the clock: pass a fixed `today` or `now` callable, or patch time, so tests don't depend on the real date.
- Replace external services with in-memory fakes (a fake mailer, a fake KMS, a fake payment client). Use `respx` for HTTP.
- Mark tests that hit a live service with `@pytest.mark.external`, and keep them out of the default run.

Before finishing any change, run `make lint` and `make test`.
