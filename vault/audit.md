# Audit log: audit.py

Create `audit.py` for a card vault service: an append-only audit log. See `README.md` in this prompt set for shared conventions, constants and the `VaultAuditEntry` model. Follow this project's conventions for layout, naming, docstrings and tests. Place it in the vault package, for example `vault/audit.py`.

## Dependencies

- From the vault constants: `MAX_ALIAS_LENGTH`, `MAX_CALLER_LENGTH`, `MAX_TENANT_ID_LENGTH`, `AuditAction`, `AuditOutcome`.
- The `VaultAuditEntry` model and `AppendOnlyError` (see `README.md`, "Shared ORM models"), and the ORM config's `db_session`.
- SQLAlchemy 2.x (`select`, `Session`, `scoped_session`).

Create anything missing first.

## 1. The module

Module docstring: every tokenize, detokenize and delete writes one row saying who did what to which alias and whether it worked. A row never holds a card number: it names the alias, not the value. Like the store, the log flushes but never commits. A rolled back transaction takes its audit rows with it, so a caller that wants failed attempts kept must commit after an error. The API layer does this.

`class AuditLog`:

- `__init__(self, session: Session | scoped_session[Session] | None = None)`: use the given session, defaulting to the shared thread-local `db_session`.
- `record(tenant_id, caller, action: AuditAction, outcome: AuditOutcome, alias: str | None = None) -> VaultAuditEntry`: build a `VaultAuditEntry`, add it, `flush()`, return it. Truncate text fields to their column length: `tenant_id[:MAX_TENANT_ID_LENGTH]`, `caller[:MAX_CALLER_LENGTH]`, and the alias to `MAX_ALIAS_LENGTH` (keep `None` as `None`). Reason: callers can send any string, and a long one must not make the audit write fail and hide the attempt it describes.
- `entries(tenant_id, alias: str | None = None, limit: int = 100) -> list[VaultAuditEntry]`: select the tenant's entries, optionally filtered by alias, ordered by `id` ascending (oldest first), limited. One tenant never sees another's.

Requirements:

- Never commit. Only flush.
- Never store a card number or value.
- Google-style, Sphinx-friendly docstrings; full type hints.

## 2. Tests

`unittest.TestCase` against in-memory SQLite (create the tables in `setUp`, roll back or drop in `tearDown`):

- `record` returns a flushed entry with an `id`, and the stored fields match.
- Overlong tenant id, caller and alias are cut to their column lengths and the write succeeds.
- `alias=None` is stored as `None`.
- `entries` returns oldest first, filters by alias, respects `limit`, and never returns another tenant's rows.
- Updating or deleting an entry raises `AppendOnlyError`.
- After `rollback()`, entries recorded in that transaction are gone (the log does not commit).

## Done when

- The module and tests exist and follow the project's lint and format config.
- The test suite passes, and you've run it to confirm.
- Summarize the files you created.
