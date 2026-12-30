# Key manager: kms.py

Create `kms.py` for a card vault service: an in-process key manager that stands in for a cloud KMS or HSM. See `README.md` in this prompt set for shared conventions, constants and prerequisites. Follow this project's conventions for layout, naming, docstrings and tests. Place it in the vault package, for example `vault/kms.py`.

## Dependencies

- Errors from `errors.py` (see `errors.md`): `KeyDestroyed`, `UnknownKeyVersion`, `UnknownTenant`, `WrapError`.
- `KEY_SIZE_BYTES = 32` and `NONCE_SIZE_BYTES = 12` from the crypto constants; `MAX_TENANT_ID_LENGTH = 64` from the vault constants.
- From the crypto utility (see `crypto.md`): `generate_key`, `encrypt(key, plaintext, aad) -> (nonce, ciphertext)`, `decrypt(key, nonce, ciphertext, aad)` and `DecryptionError`.

## 1. The module

Module docstring: an in-process key manager. It holds one key encryption key (KEK) per tenant and version, and uses it to wrap and unwrap the data encryption keys (DEKs) that protect each card. A KEK never leaves this class: there is no method that returns one, and the object refuses to be pickled or copied.

Private helper `_aad(tenant: str, key_version: int) -> bytes`: returns `f"{tenant}:{key_version}".encode()`. It ties a wrapped DEK to one tenant and version, so a DEK wrapped for one fails to unwrap under any other, even if the KEK bytes were somehow the same.

`class FakeKMS` with attribute `calls` (how many times `wrap` and `unwrap` were called; tests use it to show how many key operations the DEK cache saves).

State, all private: `_keks: dict[str, dict[int, bytes]]` (tenant to version to KEK), `_current: dict[str, int]`, `_destroyed: dict[str, set[int]]`, `_shredded: set[str]`, a `threading.Lock`, and `calls = 0`.

Methods:

- `__init__()`: create empty state.
- `__repr__`: `<FakeKMS tenants=N>`. Never any key material.
- `__getstate__`: always `raise TypeError("FakeKMS holds key material and cannot be pickled or copied")`.
- `create_tenant(tenant) -> int`: raise `ValueError` if the id is empty or longer than `MAX_TENANT_ID_LENGTH`, or the tenant exists. Under the lock create `{1: generate_key()}`, current version 1, empty destroyed set. Return 1.
- `has_tenant(tenant) -> bool`.
- `current_version(tenant) -> int`: raise `UnknownTenant(tenant) from None` if missing. Version numbers are not secret.
- `wrap(tenant, dek) -> tuple[bytes, int]`: raise `ValueError` if `len(dek) != KEY_SIZE_BYTES`. Under the lock: increment `calls`; if the tenant is shredded raise `KeyDestroyed(f"{tenant}:shredded")`; read the current version and KEK (raises `UnknownTenant`). Outside the lock call `encrypt(kek, dek, _aad(tenant, version))`. Return `(nonce + ciphertext, version)`, so one value is enough to store.
- `unwrap(tenant, wrapped, key_version) -> bytes`: under the lock increment `calls`; `UnknownTenant` if missing; `KeyDestroyed(f"{tenant}:{key_version}")` if that version is in the destroyed set; read the KEK. If the KEK is `None` raise `UnknownKeyVersion`. If `len(wrapped) <= NONCE_SIZE_BYTES` raise `WrapError("wrapped key is too short")`. Split nonce and ciphertext, call `decrypt(kek, nonce, ciphertext, _aad(tenant, key_version))`, and convert `DecryptionError` into `WrapError("wrapped key could not be unwrapped") from exc`.
- `rotate(tenant) -> int`: under the lock, raise `KeyDestroyed` if shredded, new version = current + 1, store a fresh KEK, make it current, return it. Old versions are kept so earlier wraps still unwrap.
- `destroy(tenant, key_version) -> None`: under the lock: `UnknownTenant` if missing; return silently if already destroyed (idempotent); `UnknownKeyVersion` if never existed; `ValueError("cannot destroy the current key version; rotate first")` for the current version; otherwise delete the KEK and add the version to the destroyed set.
- `shred_tenant(tenant) -> int`: crypto-shredding. Under the lock: `UnknownTenant` if missing; mark every existing version destroyed, clear the KEK dict, add the tenant to `_shredded`; return how many versions this call destroyed (0 when called again). Afterwards the tenant cannot wrap or rotate. Document that every copy of the tenant's data, backups included, becomes unreadable.
- `is_shredded(tenant) -> bool`.

Requirements:

- Locking: every mutation and read of shared state happens under the lock. Do the actual encrypt/decrypt outside it.
- Error messages carry only tenant and version, never key bytes.
- Google-style, Sphinx-friendly docstrings with `Args:`, `Returns:`, `Raises:` on everything; full type hints.

## 2. Tests

`unittest.TestCase` with assert methods; use `generate_key()` for DEKs:

- `create_tenant` returns 1; duplicate, empty and overlong ids raise `ValueError`.
- `wrap`/`unwrap` round trip; `wrap` returns the current version; `calls` counts both.
- A wrapped value unwrapped for another tenant, another version, or after flipping a byte raises `WrapError`; a too-short value raises `WrapError`.
- Wrong-length DEK raises `ValueError`; unknown tenant raises `UnknownTenant`; unknown version raises `UnknownKeyVersion`.
- `rotate` bumps the version; old wraps still unwrap; new wraps use the new version.
- `destroy` of an old version makes unwrap raise `KeyDestroyed`; destroying twice is a no-op; destroying the current version raises `ValueError`; an unknown version raises `UnknownKeyVersion`.
- `shred_tenant` returns the version count, makes `unwrap`, `wrap` and `rotate` raise `KeyDestroyed`, sets `is_shredded`, and returns 0 the second time.
- `pickle.dumps(kms)` and `copy.deepcopy(kms)` raise `TypeError`; `repr` contains no key bytes.

## Done when

- The module and tests exist and follow the project's lint and format config.
- The test suite passes, and you've run it to confirm.
- Summarize the files you created.
