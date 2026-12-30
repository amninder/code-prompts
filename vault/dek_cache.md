# DEK cache: dek_cache.py

Create `dek_cache.py` for a card vault service: a short-lived, thread-safe, in-memory cache of unwrapped data encryption keys (DEKs). See `README.md` in this prompt set for shared conventions and constants. Follow this project's conventions for layout, naming, docstrings and tests. Place it in the vault package, for example `vault/dek_cache.py`.

## Why it exists (put this in the module docstring)

Unwrapping a DEK means a call to the key manager. In a real deployment that is a network round trip to an HSM or cloud KMS: slow, rate-limited and billed per call. A busy card is read many times, so the service keeps its plaintext DEK in memory for a few seconds. The trade-off: a plaintext key now sits in process memory for up to the TTL, and a key destroyed in the key manager can still be used from here until its entry expires. Keep the TTL short, and call `DekCache.invalidate_tenant` when a key is destroyed or a tenant is shredded.

## Dependency

`DEK_CACHE_TTL_SECONDS = 30` from the vault constants module (`README.md`).

## 1. The module

Imports: `threading`, `time`, `Callable` from `collections.abc`.

Module-level:

- `DEFAULT_MAX_ENTRIES = 1024` with docstring "The most keys held at once. The oldest entry is dropped to make room."
- `_Key = tuple[str, int, bytes]`: `(tenant_id, key_version, wrapped_dek)`.

`class DekCache` with attributes `hits` and `misses` (counters of lookups answered from the cache vs. finding nothing usable). The cache key includes the wrapped DEK bytes themselves, so if a stored record is altered or re-wrapped under a new version, its key changes and the cache misses.

Methods:

- `__init__(self, ttl_seconds: float = DEK_CACHE_TTL_SECONDS, clock: Callable[[], float] = time.monotonic, max_entries: int = DEFAULT_MAX_ENTRIES) -> None`. Store the settings, `_entries: dict[_Key, tuple[bytes, float]]` (value is `(dek, expires_at)`), a `threading.Lock`, `hits = misses = 0`. A `ttl_seconds` of zero or less turns caching off. The `clock` is injectable so tests use a fake.
- `__repr__`: `<DekCache entries=N ttl=T>`. Never shows a key.
- `__len__`: number of entries held, expired ones included until touched.
- `get(tenant_id, key_version, wrapped_dek) -> bytes | None`: under the lock, return the DEK and count a hit if the entry exists and `expires_at > clock()`. If it exists but is expired, delete it. Otherwise count a miss and return `None`.
- `put(tenant_id, key_version, wrapped_dek, dek) -> None`: do nothing if the TTL is zero or less. Under the lock: if the cache is at `max_entries`, first drop all expired entries; if still full, evict the oldest entries (first inserted, via `next(iter(...))`) until there is room. Store `(dek, now + ttl)`.
- `discard(tenant_id, key_version, wrapped_dek) -> None`: drop one entry if present (for example when its record is shredded).
- `invalidate_tenant(tenant_id) -> int`: drop every entry for the tenant and return how many were dropped.
- `clear() -> None`: drop everything.

Requirements:

- Every method that touches `_entries` holds the lock.
- Never log or repr key bytes.
- Google-style, Sphinx-friendly docstrings on everything; full type hints.

## 2. Tests

Use a `FakeClock` test helper (a callable with a mutable `now`) and `unittest.TestCase` with assert methods:

- `put` then `get` returns the DEK and increments `hits`; a `get` for an unknown key returns `None` and increments `misses`.
- An entry is returned just before the TTL and gone after it; the expired entry is removed (`len` drops).
- `ttl_seconds=0` stores nothing.
- Entries are keyed by tenant, version and wrapped bytes: changing any one misses.
- At `max_entries`, a new `put` drops expired entries first, then evicts the oldest.
- `discard` removes one entry; `invalidate_tenant` removes only that tenant's entries and returns the count; `clear` empties it.
- `repr` contains no key bytes.
- Concurrency: several threads doing `put`/`get` at once raise nothing and leave counters consistent (`hits + misses` equals total gets).

## Done when

- The module and tests exist and follow the project's lint and format config.
- The test suite passes, and you've run it to confirm.
- Summarize the files you created.
