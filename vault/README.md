# Card vault: prompt set

One prompt file per module of a card vault: a tokenization service that stores encrypted card numbers (PANs) under per-tenant keys and hands out random aliases. Each file is a self-contained prompt for Claude Code. Paste or point Claude Code at one file at a time, in the build order below.

## Build order

| # | Prompt | Builds | Needs |
| --- | --- | --- | --- |
| 0 | this file | shared constants, ORM models, project prerequisites | |
| 1 | `errors.md` | exception hierarchy | |
| 2 | `caller.md` | caller identity and roles | constants |
| 3 | `dek_cache.md` | TTL cache of unwrapped data keys | constants |
| 4 | `kms.md` | in-memory key manager (KEKs) | errors, crypto utils |
| 5 | `audit.md` | append-only audit log | models |
| 6 | `store.md` | tenant-scoped record storage | errors, models |
| 7 | `service.md` | tokenize, detokenize, delete, rotate, shred | everything above |
| 8 | `schemas.md` | REST request/response bodies | |
| 9 | `app.md` | FastAPI app | service, schemas, errors, caller |
| 10 | `openapi.md` | OpenAPI document generator | app |
| 11 | `__init__.md` | package marker | |

## Prerequisites (not in this set)

The vault builds on three small card utilities. Build them first from their own prompts (`pan.md`, `luhn.md`, `crypto.md`) or write them to this contract:

- `normalize_pan(pan: str) -> str | None`: strips spaces and dashes, returns digits only, or `None` if malformed (not ASCII digits, or length outside 13 to 19).
- `luhn_valid(pan: str) -> bool`.
- `crypto`: `generate_key() -> bytes` (32 random bytes), `encrypt(key, plaintext, aad) -> (nonce, ciphertext)` and `decrypt(key, nonce, ciphertext, aad) -> bytes` (AES-256-GCM, 12-byte nonce, raises `DecryptionError` on any failure), `fingerprint(secret, pan) -> str` (HMAC-SHA256 hex of the normalized PAN, 64 chars), and the constants `KEY_SIZE_BYTES = 32`, `NONCE_SIZE_BYTES = 12`.

Also needed: Python 3.12+, SQLAlchemy 2.x, FastAPI, Pydantic v2, PyYAML (only for `openapi`), and an ORM config module that exposes `Base` (declarative base), `engine` and `db_session` (a `scoped_session`). Tests use an in-memory SQLite database.

Adapt import paths to the new project's layout. The prompts use `api.constants.vault`, `api.models`, `api.models.config` and `api.labs.core.utils.*` as placeholders. Pick real paths once and keep them consistent.

## Conventions for every file

- Google-style docstrings (`Args:`, `Returns:`, `Raises:`) on every module, class and function, written to render with Sphinx. Use double backticks for literals and `:class:` / `:func:` / `:meth:` cross-references.
- Full type hints.
- Tests are `unittest.TestCase` classes using assert methods (`assertEqual`, `assertRaises`, `assertIs`, ...), never bare `assert`. Use `subTest` for looped cases.
- Never log, echo, or put a card number, key or plaintext in an exception message, a repr, an audit row or an error body. Only use well-known processor test numbers in tests, for example `4111111111111111`.
- Each prompt ends with: the module, its tests, the lint config and the full suite pass; summarize the files created.

## Shared constants

Create `constants/vault.py`:

```python
"""Constants for the card vault."""

from enum import StrEnum

ALIAS_PREFIX = "tok_"
"""Every alias the vault hands out starts with this, so an alias is easy to recognise."""

ALIAS_RANDOM_BYTES = 16
"""Random bytes in an alias, which is 128 bits. They are written in base 32 (see ``new_alias``)."""

MAX_TENANT_ID_LENGTH = 64
"""Longest tenant id accepted, in characters."""

MAX_ALIAS_LENGTH = 64
"""Longest alias, in characters, including ``ALIAS_PREFIX``."""

MAX_FINGERPRINT_LENGTH = 64
"""Length of a hex HMAC-SHA256 fingerprint, in characters."""

MAX_CALLER_LENGTH = 64
"""Longest audit ``caller`` value, in characters."""

MAX_AUDIT_ACTION_LENGTH = 16
"""Longest audit ``action`` value, in characters."""

MAX_AUDIT_OUTCOME_LENGTH = 16
"""Longest audit ``outcome`` value, in characters."""

DEK_CACHE_TTL_SECONDS = 30
"""How long an unwrapped data encryption key stays in the in-memory cache."""


class VaultRole(StrEnum):
    """Who is calling the vault. The role decides what the caller may do."""

    TENANT = "tenant"
    PROXY = "proxy"


class AuditAction(StrEnum):
    """What an audit entry records."""

    TOKENIZE = "TOKENIZE"
    DETOKENIZE = "DETOKENIZE"
    DELETE = "DELETE"
    SHRED = "SHRED"
    ROTATE = "ROTATE"
    DENIED = "DENIED"


class AuditOutcome(StrEnum):
    """How an audited call ended."""

    OK = "ok"
    DENIED = "denied"
    ERROR = "error"
```

## Shared ORM models

Create a `models/vault/` package with `record.py`, `audit_entry.py` and an `__init__.py` that exports `AppendOnlyError`, `VaultAuditEntry` and `VaultRecord` (and re-export them from the top-level `models` package). Models use SQLAlchemy 2.x typed `Mapped[...]` columns and the shared `Base`.

### `VaultRecord` (table `vault_records`)

| Column | Type | Notes |
| --- | --- | --- |
| `alias` | `String(MAX_ALIAS_LENGTH)` | primary key; also the AES-GCM associated data |
| `tenant_id` | `String(MAX_TENANT_ID_LENGTH)` | owner; every read filters on it |
| `ciphertext` | `LargeBinary` | the card number encrypted with the DEK |
| `nonce` | `LargeBinary` | AES-GCM nonce for `ciphertext` |
| `encrypted_dek` | `LargeBinary` | the DEK wrapped by the tenant KEK (nonce followed by ciphertext) |
| `key_version` | `int` | KEK version that wrapped the DEK |
| `fingerprint` | `String(MAX_FINGERPRINT_LENGTH)` | hex HMAC-SHA256 of the card number |
| `created_at` | `DateTime(timezone=True)` | `server_default=func.now()` |
| `shredded_at` | `DateTime(timezone=True)`, nullable | set when shredded |

Table args: `UniqueConstraint("tenant_id", "fingerprint", name="uq_vault_records_tenant_fingerprint")` and `Index("ix_vault_records_tenant_key_version", "tenant_id", "key_version")`. `__repr__` shows alias and tenant only, never card data. The KEK and plaintext DEK are never columns.

### `VaultAuditEntry` (table `vault_audit_entries`)

| Column | Type | Notes |
| --- | --- | --- |
| `id` | `int` | primary key |
| `tenant_id` | `String(MAX_TENANT_ID_LENGTH)` | indexed |
| `caller` | `String(MAX_CALLER_LENGTH)` | for example `proxy:gateway` or `tenant:acme` |
| `action` | `String(MAX_AUDIT_ACTION_LENGTH)` | indexed; an `AuditAction` value |
| `alias` | `String(MAX_ALIAS_LENGTH)`, nullable, indexed | `None` for tenant-wide actions |
| `outcome` | `String(MAX_AUDIT_OUTCOME_LENGTH)` | an `AuditOutcome` value |
| `created_at` | `DateTime(timezone=True)` | `server_default=func.now()` |

No `updated_at`. Define `class AppendOnlyError(Exception)` in the same module, and register one function with `@event.listens_for(VaultAuditEntry, "before_update")` and `@event.listens_for(VaultAuditEntry, "before_delete")` that always raises `AppendOnlyError("audit entries are append-only")`.

### Model tests

- A `VaultRecord` round-trips through the database, and a second record with the same `(tenant_id, fingerprint)` violates the unique constraint, while the same fingerprint under another tenant is allowed.
- Updating or deleting a `VaultAuditEntry` through the ORM raises `AppendOnlyError`.
- Neither `repr` contains card data.

## Architecture in one paragraph

Each card gets its own random data encryption key (DEK). The card number is encrypted with AES-256-GCM under the DEK, using the alias as associated data. The DEK is wrapped by the tenant's key encryption key (KEK) inside a key manager, and only the ciphertext and wrapped DEK are stored. Only the `proxy` role may turn an alias back into a number. Rotation adds KEK versions and re-wraps DEKs without re-encrypting cards, and shredding destroys keys so data becomes unreadable everywhere, backups included. Every call is audited by alias, never by card value.
