# Service layer: service.py

Create `service.py` for a card vault service: the orchestration layer that tokenizes, detokenizes, deletes, rotates keys and shreds. See `README.md` in this prompt set for shared conventions, constants, models and prerequisites. Follow this project's conventions for layout, naming, docstrings and tests. Place it in the vault package, for example `vault/service.py`.

Build these first (their prompts are in this set): `errors.md`, `caller.md`, `dek_cache.md`, `kms.md`, `audit.md`, `store.md`.

## Dependencies

- Vault constants: `ALIAS_PREFIX`, `ALIAS_RANDOM_BYTES`, `AuditAction`, `AuditOutcome`, `VaultRole`.
- Card utilities: `normalize_pan`, `luhn_valid`, and from the crypto utility `DecryptionError`, `decrypt`, `encrypt`, `fingerprint`, `generate_key`.
- The `VaultRecord` model.
- Sibling modules: `AuditLog`, `Caller`, `DekCache`, the errors (`DetokenizeFailed`, `DuplicateRecord`, `InvalidCard`, `KeyDestroyed`, `KeyInUse`, `PermissionDenied`, `RecordShredded`, `UnknownTenant`, `VaultError`, `WrapError`), `FakeKMS`, `Store`.

## 1. Module docstring (summarize these points)

Each card is encrypted with its own random DEK. The DEK is wrapped by the tenant's KEK inside the key manager, and only the ciphertext and wrapped DEK are stored. The alias is the AES-GCM associated data, so a stored ciphertext cannot be copied onto another record. Only the proxy role may detokenize; tenant code can store and delete its own cards but never read a number back, and a refused attempt is audited as `DENIED`. Unwrapped DEKs are cached briefly in a `DekCache`. Key management (`rotate_kek`, `rewrap_all`, `retire_key_version`, `shred`, `shred_tenant`) is for the tenant's own credentials only. Every call is audited, including calls that fail with a vault error. The service flushes but never commits: the caller owns the transaction and must commit after an error if it wants the failed attempt kept.

## 2. Module-level pieces

- `new_alias() -> str`: `ALIAS_PREFIX + base32(secrets.token_bytes(ALIAS_RANDOM_BYTES))` with `=` padding stripped and lowercased (26 random chars). Use base 32 (letters and digits 2 to 7), not hex. Reason, which belongs in the docstring: a 32-char hex string holds a run of 13+ digits often enough (about 1 alias in 250) that a card-number sniffer would flag audit logs and outputs as false alarms.
- `@dataclass(frozen=True) TokenizeResult`: `alias: str`, `created: bool` (`True` if this call stored the card, `False` if the tenant already had it; the API uses it to answer 201 or 200).
- `@dataclass(frozen=True) RewrapResult`: `rewrapped: int`, `failed: int` (records that could not be moved because their old KEK version is destroyed or their wrapped key is damaged; they stay as they were).

## 3. `class VaultService`

`__init__(self, kms: FakeKMS, store: Store, fingerprint_secret: bytes, audit: AuditLog | None = None, dek_cache: DekCache | None = None)`. Default `audit` to a new `AuditLog()` so auditing cannot be forgotten, and `dek_cache` to a new `DekCache()` (pass `DekCache(ttl_seconds=0)` to turn caching off).

Private `_log(tenant_id, caller: Caller | None, action, outcome, alias)`: `who = caller or Caller.tenant(tenant_id)`, then `self._audit.record(tenant_id, who.label, action, outcome, alias)`.

### tokenize

`tokenize(tenant_id, pan, caller=None) -> TokenizeResult`: call `_tokenize`; on `VaultError` log `TOKENIZE/ERROR` with alias `None` and re-raise; on success log `TOKENIZE/OK` with the alias.

`_tokenize` steps, in order:

1. `UnknownTenant` if the KMS has no such tenant; `KeyDestroyed(f"{tenant_id}:shredded")` if shredded.
2. `digits = normalize_pan(pan)`; if `None` or not `luhn_valid`, raise `InvalidCard("not a valid card number")`. Never include the number.
3. `card_fingerprint = fingerprint(self._fingerprint_secret, digits)`. If the store already has this fingerprint for the tenant, return `TokenizeResult(existing.alias, created=False)` and store nothing.
4. New alias, new DEK (`generate_key()`), `nonce, ciphertext = encrypt(dek, digits.encode(), alias.encode())` (alias as AAD), `wrapped, version = kms.wrap(tenant_id, dek)`, build the `VaultRecord`, `store.add`.
5. If `add` raises `DuplicateRecord` (a concurrent request stored the same card first), look up the fingerprint again; return that alias with `created=False`, or re-raise if none.

### detokenize

`detokenize(tenant_id, alias, caller=None) -> str`: `who = caller or Caller.tenant(tenant_id)`. If `who.role is not VaultRole.PROXY`: log `DENIED/DENIED` with the alias, raise `PermissionDenied("detokenize requires the proxy role")`. This is checked before any lookup, so a refusal never reveals whether the alias exists. Otherwise call `_detokenize`; on `VaultError` log `DETOKENIZE/ERROR` and re-raise; on success log `DETOKENIZE/OK`. Never log the card.

`_detokenize`: `record = store.get(...)`; raise `RecordShredded("record was shredded")` if `shredded_at` is set. Then: look in the DEK cache by `(tenant, key_version, encrypted_dek)`; on a miss call `kms.unwrap` and `put` the result. `decrypt(dek, record.nonce, record.ciphertext, record.alias.encode()).decode()`. Convert `WrapError` or `DecryptionError` into `DetokenizeFailed("record could not be decrypted") from exc`. Let `KeyDestroyed`, `UnknownTenant` and similar pass through.

### delete

`delete(tenant_id, alias, caller=None) -> None`: `store.delete`; log `DELETE/ERROR` on `VaultError` and re-raise, else `DELETE/OK`.

### key management

`_require_tenant_admin(tenant_id, caller) -> Caller`: allow only `role is TENANT and identity == tenant_id` (default caller is the tenant). Otherwise log `DENIED/DENIED` (alias `None`) and raise `PermissionDenied("key management requires the tenant's own credentials")`. The proxy has no say over keys, and one tenant has none over another's.

- `rotate_kek(tenant_id, caller=None) -> int`: require admin; `kms.rotate`; log `ROTATE` with `ERROR` or `OK`; return the new version. New cards use it at once; stored records stay readable.
- `rewrap_all(tenant_id, batch_size=100, caller=None, on_batch: Callable[[int], None] | None = None) -> RewrapResult`: require admin. `current = kms.current_version`. Loop `while batch := store.list_by_key_version(tenant_id, current, batch_size, cursor)`: set `cursor = (batch[-1].key_version, batch[-1].alias)`; for each record `unwrap` with its old version then `wrap` with the current one; on `KeyDestroyed` or `WrapError` count it as `failed` and continue; otherwise `store.update_wrapped_key` and count `rewrapped`. After each batch call `on_batch(rewrapped)` if given (a caller that wants a checkpoint commits there; tests can read between batches). Card ciphertext is never touched, so a record is readable before, during and after. Safe to stop and rerun. After the loop `dek_cache.invalidate_tenant` (cached DEKs were keyed by the old wrapped bytes). Log `ROTATE` as `ERROR` if any failed, else `OK`. Return `RewrapResult`.
- `retire_key_version(tenant_id, key_version, caller=None) -> None`: require admin. `ValueError("cannot retire the current key version; rotate first")` for the current version. If `store.count_by_key_version(...)` is non-zero, log `ROTATE/ERROR` and raise `KeyInUse(f"{tenant_id}:{key_version}")`. Else `kms.destroy`, invalidate the tenant's cache, log `ROTATE/OK`.
- `shred(tenant_id, alias, caller=None) -> None`: `wiped = store.shred(...)`; on `VaultError` log `SHRED/ERROR` and re-raise; if `wiped` is not `None` call `dek_cache.discard(tenant_id, wiped[1], wiped[0])`; log `SHRED/OK`. The alias keeps answering, now with `RecordShredded`. Document that a copy of the row taken before the shred, such as a backup, still holds the wrapped DEK and stays readable while the tenant's KEK exists; `shred_tenant` covers that.
- `shred_tenant(tenant_id, caller=None) -> int`: require admin; `kms.shred_tenant`; on `VaultError` log `SHRED/ERROR` and re-raise; invalidate the cache; log `SHRED/OK`; return the number of destroyed versions. Every record, replica and backup becomes unreadable at once. Rows stay in place; the tenant cannot store cards afterwards.

Requirements:

- Never put a card number in a log, audit row or exception message.
- The service flushes but never commits.
- Google-style, Sphinx-friendly docstrings with `Args:`, `Returns:`, `Raises:` on everything (including private helpers); full type hints.

## 3. Tests

`unittest.TestCase` classes against in-memory SQLite and a real `FakeKMS`; helper to build a service with a fresh `generate_key()` fingerprint secret. Use only test cards `4111111111111111` and `5555555555554444`. Cover:

- **tokenize:** returns an alias starting with `tok_` and `created=True`; same card again (also typed with spaces/dashes) returns the same alias with `created=False`; invalid Luhn or malformed input raises `InvalidCard`; unknown tenant raises `UnknownTenant`; shredded tenant raises `KeyDestroyed`; the stored ciphertext does not contain the PAN; the same card under two tenants gets two aliases; a simulated `DuplicateRecord` race returns the winner's alias.
- **detokenize:** proxy gets the number back; tenant caller raises `PermissionDenied` and the audit log has a `DENIED` row, even for an unknown alias; another tenant's alias raises `AliasNotFound`; altered ciphertext, wrong alias binding, or a record moved onto another alias raises `DetokenizeFailed`; shredded record raises `RecordShredded`.
- **audit:** every call writes one row (OK, ERROR or DENIED), rows name the alias and never contain a PAN (scan every row's fields for the digits).
- **delete:** removes the record; unknown alias raises `AliasNotFound` and logs `ERROR`.
- **keys:** `rotate_kek` bumps the version and old records still read; `rewrap_all` moves everything to the new version without changing ciphertext, reports counts, calls `on_batch`, is resumable, and counts a record with a destroyed old version as `failed`; `retire_key_version` raises `KeyInUse` until records are re-wrapped, then succeeds, and refuses the current version; non-admin callers (proxy, another tenant) get `PermissionDenied` on rotate, rewrap, retire and `shred_tenant`.
- **shredding:** `shred` makes the alias raise `RecordShredded`, drops the cached DEK, lets the same card be stored again under a new alias; `shred_tenant` makes every record unreadable and blocks tokenize.
- **`new_alias`:** prefix, length, uniqueness across many calls, and a 100k-sample check that no alias contains a 13+ digit run.

## Done when

- The module and tests exist and follow the project's lint and format config.
- The test suite passes, and you've run it to confirm.
- Summarize the files you created.
