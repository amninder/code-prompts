# Errors: errors.py

Create `errors.py` for a card vault service: a tokenization vault that stores encrypted card numbers (PANs) under per-tenant keys. This module holds only exception classes, with no logic and no imports. Follow this project's conventions for layout, naming, docstrings and tests. Place it in the vault package, for example `vault/errors.py`. See `README.md` in this prompt set for shared conventions.

## 1. The module

Use the module docstring "Errors raised by the card vault."

Define one base class and eleven subclasses. Each class has a docstring and no body other than the docstring, so no `pass` and no custom `__init__`.

```python
class VaultError(Exception):
    """Base class for every error the vault raises on purpose."""

class UnknownTenant(VaultError):
    """The tenant has no keys, so nothing can be wrapped or unwrapped for it."""

class UnknownKeyVersion(VaultError):
    """The key version never existed for this tenant."""

class KeyDestroyed(VaultError):
    """The key version existed but has been destroyed, so data wrapped with it is unreadable."""

class WrapError(VaultError):
    """A wrapped key could not be unwrapped: it was altered, truncated or belongs to another tenant."""

class AliasNotFound(VaultError):
    """No record has this alias for this tenant. Another tenant's alias looks the same."""

class DuplicateRecord(VaultError):
    """A record with this alias, or the same card fingerprint for this tenant, already exists."""

class InvalidCard(VaultError):
    """The value is not a well-formed card number. The message never contains the number."""

class DetokenizeFailed(VaultError):
    """A record could not be decrypted: it was altered, or its key or alias does not match.

    The message is deliberately vague, so a failure does not tell an attacker which part broke.
    """

class PermissionDenied(VaultError):
    """The caller's role does not allow this action. The API answers 403."""

class RecordShredded(VaultError):
    """The record was shredded: its ciphertext remains but its key is gone, so it can never be read."""

class KeyInUse(VaultError):
    """A KEK version cannot be retired because records are still wrapped by it."""
```

Design rules, which should show up in the docstrings and in how the errors are used elsewhere:

- Every direct subclass inherits from `VaultError`, so callers can catch the whole family with one `except VaultError`.
- Never put a card number, key, plaintext or other secret in an exception message. `InvalidCard` messages must never contain the number. `DetokenizeFailed` stays vague on purpose, so a failure doesn't tell an attacker which part broke.
- `AliasNotFound` must look the same whether the alias doesn't exist or belongs to another tenant, so nothing leaks across tenants.
- Keep lines within the project's line limit.

## 2. Mapping to HTTP (informational)

The REST layer (see `app.md`) maps errors to responses in a single table, using a fixed message per error and never `str(exc)`. Don't build the HTTP layer in this step. For reference:

| Error | Status | Code | Message |
| --- | --- | --- | --- |
| `InvalidCard` | 422 | `invalid_card` | not a valid card number |
| `PermissionDenied` | 403 | `permission_denied` | this role may not do that |
| `AliasNotFound` | 404 | `alias_not_found` | no such alias |
| `UnknownTenant` | 404 | `unknown_tenant` | no such tenant |
| `UnknownKeyVersion` | 404 | `unknown_key_version` | no such key version |
| `RecordShredded` | 410 | `record_shredded` | the record was shredded |
| `KeyDestroyed` | 410 | `key_destroyed` | the key was destroyed |
| `KeyInUse` | 409 | `key_in_use` | records still use that key version |
| `DuplicateRecord` | 409 | `conflict` | the record already exists |
| `DetokenizeFailed` | 500 | `decrypt_failed` | record could not be decrypted |
| `WrapError` | 500 | `decrypt_failed` | record could not be decrypted |
| `VaultError` | 500 | `vault_error` | the vault could not complete the request |

## 3. Tests

Write the tests as a `unittest.TestCase` class using assert methods, not bare `assert`. Cover:

- Every subclass is a subclass of `VaultError`, and `VaultError` is a subclass of `Exception`. Use `subTest` over a list of all eleven.
- Each error can be raised and caught as `VaultError`.
- Each class has a non-empty docstring.
- `str(InvalidCard("not a valid card number"))` contains no digits.

## Done when

- `errors.py` and its tests exist and follow the project's lint and format config.
- The test suite passes, and you've run it to confirm.
- Summarize the files you created.
