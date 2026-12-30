
# Crypto

Create a small crypto helper module for protecting payment card numbers (PANs) at rest. Follow this project's existing conventions for layout, naming, docstrings and tests. Use the `cryptography` package (add it to the project's dependencies if it is missing). If the project has no suitable utils package, create one.

This module depends on a `normalize_pan(pan: str) -> str | None` helper defined in ./pan.md (ask me to provide you the details of pan.py) that strips spaces and dashes and returns digits only, or `None` if the input is malformed (not ASCII digits, or length outside 13-19). If the project doesn't have it yet, create it first in a sibling `pan.py` and import it relatively (`from .pan import normalize_pan`).

## 1. Constants module

Create a constants module for crypto (for example `constants/crypto.py`) with a module docstring and a short docstring under each constant:

- `KEY_SIZE_BYTES = 32`: AES-256 key length in bytes. Also the minimum length accepted for an HMAC secret.
- `NONCE_SIZE_BYTES = 12`: AES-GCM nonce length in bytes. 96 bits is the size GCM is designed around.

## 2. Crypto module

Create `utils/crypto.py` with the module docstring "AES-256-GCM encryption and keyed card fingerprints." Imports: `hashlib`, `hmac`, `os`, `InvalidTag` from `cryptography.exceptions`, `AESGCM` from `cryptography.hazmat.primitives.ciphers.aead`.

Contents:

- `class DecryptionError(Exception)`: raised when decryption fails because of a wrong key, wrong associated data, or altered data.
- `generate_key() -> bytes`: return `KEY_SIZE_BYTES` random bytes from `os.urandom`.
- `_check_key(key: bytes) -> None` (private): raise `ValueError(f"key must be {KEY_SIZE_BYTES} bytes, got {len(key)}")` if the length is wrong.
- `encrypt(key: bytes, plaintext: bytes, aad: bytes) -> tuple[bytes, bytes]`:
  - Validate the key with `_check_key`.
  - Generate a fresh random nonce of `NONCE_SIZE_BYTES` for every call. Never reuse a nonce with the same key, because that breaks GCM.
  - Return `(nonce, AESGCM(key).encrypt(nonce, plaintext, aad))`. The ciphertext ends with the 16-byte tag.
  - Explain in the docstring that the AAD is not encrypted but is authenticated. Recommend a record id so a ciphertext can't be copied onto another row.
- `decrypt(key: bytes, nonce: bytes, ciphertext: bytes, aad: bytes) -> bytes`:
  - Validate the key with `_check_key`.
  - Raise `ValueError` if the nonce isn't `NONCE_SIZE_BYTES` long.
  - Catch `InvalidTag` and re-raise `DecryptionError("decryption failed") from exc`. Don't leak details about why it failed.
- `fingerprint(secret: bytes, pan: str) -> str`:
  - A keyed duplicate-card detector using HMAC-SHA256, returned as a 64-character hex digest.
  - Raise `ValueError` if `len(secret) < KEY_SIZE_BYTES`.
  - Normalize the PAN with `normalize_pan`, and raise `ValueError("pan is not a well-formed card number")` if it returns `None`.
  - Return `hmac.new(secret, digits.encode(), hashlib.sha256).hexdigest()`.
  - The same card gives the same fingerprint, and separators in the input are ignored.
- `plain_hash(pan: str) -> str`:
  - Unkeyed SHA-256 of the normalized digits, returned as hex. Raise the same `ValueError` for a malformed PAN.
  - Mark it in the docstring as **not safe, for demos and tests only**. Anyone can hash every candidate in a BIN range (about 10^10 guesses per BIN) and compare, which is why `fingerprint` exists.

Requirements:

- Never log or echo keys, plaintext or card numbers.
- Don't invent your own crypto. Use only `AESGCM`, `hmac` and `hashlib` as described.
- Write a Google-style docstring (`Args:`, `Returns:`, `Raises:`) on every function and class. Make it Sphinx-friendly, and use double backticks for literals and `:func:` cross-references.
- Add full type hints.

## 3. Tests

Write the tests as `unittest.TestCase` classes and use assert methods such as `assertEqual`, `assertNotEqual`, `assertRaises` and `assertNotIn`, not bare `assert`. Use only the well-known test PAN `4111111111111111` and AAD `b"alias_123"`. Cover:

`generate_key`:

- The key length is `KEY_SIZE_BYTES`.
- Two keys differ.

`encrypt` / `decrypt` (create the key and encrypt one value in `setUp`):

- Round trip returns the original plaintext.
- The nonce length is `NONCE_SIZE_BYTES`.
- The plaintext does not appear in the ciphertext.
- The same plaintext encrypts to a different nonce and ciphertext each time.
- Flipping one ciphertext byte raises `DecryptionError`.
- Flipping one tag byte (the last) raises `DecryptionError`.
- Wrong AAD, wrong key and wrong nonce each raise `DecryptionError`.
- A key of the wrong length raises `ValueError` in both functions.
- A nonce of the wrong length raises `ValueError`.

`fingerprint`:

- The same secret and card give the same value.
- A different secret gives a different value.
- A different card gives a different value.
- Spaces and dashes are ignored.
- The output is 64 hex characters.
- It does not equal `plain_hash` for the same card.
- A short secret raises `ValueError`.
- A malformed PAN raises `ValueError`.

`plain_hash`:

- It is deterministic and ignores separators.
- A malformed PAN raises `ValueError`.

## Done when

- The module, constants and tests exist and follow the project's lint and format config.
- The test suite passes, and you've run it to confirm.
- Summarize the files you created.
