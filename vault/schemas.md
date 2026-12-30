# Schemas: schemas.py

Create `schemas.py` for a card vault service: the Pydantic v2 request and response bodies for its REST API. See `README.md` in this prompt set for shared conventions. Follow this project's conventions for layout, naming, docstrings and tests. Place it in the vault package, for example `vault/schemas.py`. It imports only `pydantic`.

## 1. The module

Module docstring: the card number appears in exactly two bodies, the request that tokenizes it and the response that detokenizes it. In the request it is a `SecretStr`, so printing or logging the model shows `**********` instead of the number.

Constant: `MAX_PAN_INPUT_LENGTH = 32` with docstring "Longest card number accepted as typed: 19 digits plus separators, with room to spare."

Models (all Pydantic `BaseModel`, all with Google-style docstrings that list `Attributes:`):

- `VaultSchema(BaseModel)`: base for every body, `model_config = ConfigDict(extra="forbid")` so unknown fields are rejected.
- `TokenizeRequest(VaultSchema)`: body of `POST /aliases`. `pan: SecretStr = Field(min_length=1, max_length=MAX_PAN_INPUT_LENGTH, examples=["4111 1111 1111 1111"])`. With or without spaces and dashes. Never shown in a repr or log.
- `TokenizeResponse(VaultSchema)`: `alias: str` (example `tok_yw5mu7vbc3s4dwrm6ac4sxyb4i`), `created: bool` (`True` if this call stored the card, `False` if the tenant already had it).
- `DetokenizeResponse(VaultSchema)`: `pan: str = Field(repr=False, examples=["4111111111111111"])`. Digits only; the one place a real number leaves the vault. `repr=False` keeps it out of the model's repr.
- `KeyVersionResponse(VaultSchema)`: `key_version: int` (the tenant's new current KEK version).
- `RewrapResponse(VaultSchema)`: `rewrapped: int`, `failed: int`.
- `ShredTenantResponse(VaultSchema)`: `destroyed: int` (KEK versions destroyed).
- `ErrorResponse(VaultSchema)`: body of every error, never containing text from the request. `error: str` (fixed machine-readable code, example `alias_not_found`), `message: str` (fixed sentence, example `no such alias`), `fields: list[str] | None = None` (for a malformed request, names of the fields at fault, never their values).

Requirements:

- Do not add validators that echo input values into messages.
- Full type hints; Sphinx-friendly docstrings.

## 2. Tests

`unittest.TestCase` with assert methods; use only the test card `4111111111111111`:

- `TokenizeRequest(pan="4111 1111 1111 1111")` accepts input; `repr` and `str` of the model do not contain the digits and show the masked form; `get_secret_value()` returns the original.
- Empty `pan` and a 33-character `pan` raise `ValidationError`.
- Every schema rejects an unknown extra field.
- `repr(DetokenizeResponse(pan="4111111111111111"))` does not contain the number, while `.pan` still returns it.
- `ErrorResponse(...).model_dump(exclude_none=True)` omits `fields` when it is `None` and includes it when set.
- `TokenizeResponse`, `KeyVersionResponse`, `RewrapResponse` and `ShredTenantResponse` round-trip through `model_dump()`.

## Done when

- The module and tests exist and follow the project's lint and format config.
- The test suite passes, and you've run it to confirm.
- Summarize the files you created.
