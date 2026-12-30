# Storage: store.py

Create `store.py` for a card vault service: tenant-scoped storage of vault records. See `README.md` in this prompt set for shared conventions, constants and the `VaultRecord` model. Follow this project's conventions for layout, naming, docstrings and tests. Place it in the vault package, for example `vault/store.py`.

## Dependencies

- `AliasNotFound` and `DuplicateRecord` from `errors.py` (see `errors.md`).
- `MAX_FINGERPRINT_LENGTH` from the vault constants; the `VaultRecord` model; the ORM config's `db_session`.
- SQLAlchemy 2.x: `func`, `select`, `tuple_`, `IntegrityError`, `Session`, `scoped_session`; `UTC`, `datetime`.

## 1. The module

Module docstring: the store holds ciphertext and wrapped keys and knows nothing about encryption. Its job is to make tenant isolation hard to get wrong: every lookup takes a tenant id, and a record that belongs to another tenant is reported as not found.

`class Store`. The store flushes but never commits: the caller owns the transaction, so a tokenize and its audit entry can succeed or fail together.

- `__init__(self, session: Session | scoped_session[Session] | None = None)`: default to the shared `db_session`.
- `add(record: VaultRecord) -> VaultRecord`: inside `with self._session.begin_nested():` (a savepoint, so a rejected duplicate does not undo the caller's earlier work in the same transaction) add and flush. On `IntegrityError` raise `DuplicateRecord("alias or card fingerprint already stored") from exc`. Return the record.
- `get(tenant_id, alias) -> VaultRecord`: `select` filtered by both tenant and alias, `scalar_one_or_none`; raise `AliasNotFound(alias)` if none. Another tenant's alias is indistinguishable from a missing one.
- `find_by_fingerprint(tenant_id, fingerprint) -> VaultRecord | None`: used to avoid storing a card twice.
- `delete(tenant_id, alias) -> None`: `get`, then delete and flush. Raises `AliasNotFound`.
- `list_by_key_version(tenant_id, below_version, limit=100, after: tuple[int, str] | None = None) -> list[VaultRecord]`: the tenant's records with `key_version < below_version` and `shredded_at IS NULL`. When `after` is given, add `tuple_(key_version, alias) > tuple_(*after)` so a caller can step past a record it could not re-wrap instead of being handed it again. Order by `(key_version, alias)`, limit. Rotation calls this in batches until it returns nothing, using the `(tenant_id, key_version)` index.
- `count_by_key_version(tenant_id, key_version) -> int`: `count(*)` of the tenant's live (non-shredded) records with that version.
- `shred(tenant_id, alias) -> tuple[bytes, int] | None`: `get` the record. If already shredded return `None`. Otherwise remember `(encrypted_dek, key_version)`, set `encrypted_dek = b""`, set `fingerprint = f"shredded-{alias}"[:MAX_FINGERPRINT_LENGTH]` (a placeholder, so the row no longer links to the card and the tenant can store the same card again under a new alias), set `shredded_at = datetime.now(UTC)`, flush, and return the wiped pair so the caller can drop any cached DEK. The ciphertext is kept, but without the DEK it can never be decrypted.
- `update_wrapped_key(tenant_id, alias, encrypted_dek: bytes, key_version: int) -> VaultRecord`: `get`, set the two fields, flush, return. Ciphertext and nonce are untouched, because rotation does not re-encrypt card data.

Requirements:

- Every query filters on `tenant_id`.
- Never commit.
- Google-style, Sphinx-friendly docstrings with `Args:`, `Returns:`, `Raises:`; full type hints.

## 2. Tests

`unittest.TestCase` against in-memory SQLite, with a small helper that builds a `VaultRecord` with fake bytes (no real crypto is needed here):

- `add` then `get` round-trips; adding the same alias, or the same `(tenant, fingerprint)`, raises `DuplicateRecord`, and earlier uncommitted work in the same transaction survives the failed add (savepoint).
- Same fingerprint under a different tenant is allowed.
- `get`, `delete`, `shred` and `update_wrapped_key` with another tenant's alias, or an unknown one, raise `AliasNotFound`.
- `find_by_fingerprint` returns the record or `None`, and is tenant-scoped.
- `delete` removes the row.
- `list_by_key_version` honors `below_version`, skips shredded records, orders by `(key_version, alias)`, respects `limit`, and `after` returns only later records.
- `count_by_key_version` counts only live records of that version.
- `shred` wipes the DEK to `b""`, replaces the fingerprint, sets `shredded_at`, keeps ciphertext, returns the old `(dek, version)`, and returns `None` the second time; the same card can then be added again.
- `update_wrapped_key` changes only the DEK and version.

## Done when

- The module and tests exist and follow the project's lint and format config.
- The test suite passes, and you've run it to confirm.
- Summarize the files you created.
