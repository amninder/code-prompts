# REST API: app.py

Create `app.py` for a card vault service: the vault as a REST API built with FastAPI. See `README.md` in this prompt set for shared conventions, constants and models. Follow this project's conventions for layout, naming, docstrings and tests. Place it in the vault package, for example `vault/app.py`.

Build these first (prompts in this set): `errors.md`, `caller.md`, `kms.md`, `audit.md`, `store.md`, `service.md`, `schemas.md`.

## Dependencies

FastAPI (`Depends`, `FastAPI`, `Header`, `Query`, `Request`, `Response`, `RequestValidationError`, `JSONResponse`), SQLAlchemy `Session`/`scoped_session`; `MAX_TENANT_ID_LENGTH` and `VaultRole` from the vault constants; `generate_key` from the crypto utility; `Base`, `db_session`, `engine` from the ORM config; and from the vault package `Caller`, every error in `errors.py`, `FakeKMS`, all schemas, `VaultService`, `Store`.

## 1. Module docstring

Include an endpoint table, then these three notes:

| Endpoint | Who | Does |
| --- | --- | --- |
| `POST /aliases` | tenant or proxy | Store a card. 201 new, 200 existing. |
| `GET /aliases/{alias}` | **proxy only** | Return the card number. |
| `DELETE /aliases/{alias}` | tenant or proxy | Remove a record. |
| `POST /aliases/{alias}/shred` | tenant or proxy | Destroy one record's key. |
| `POST /keys/rotate` | the tenant | Add a KEK version. |
| `POST /keys/rewrap` | the tenant | Move records to the current version. |
| `POST /keys/{version}/retire` | the tenant | Destroy an unused KEK version. |
| `POST /tenant/shred` | the tenant | Destroy all of the tenant's keys. |

- **Identity is faked.** The caller comes from the `X-Tenant` and `X-Role` headers, so any client can claim to be the proxy. Fine for a demo, wrong for production, where the role must come from something the client cannot forge (mutual TLS or a signed token).
- **Every request commits, failures included**, so a denied or failed attempt stays in the audit log. Only an unexpected crash rolls back.
- **The card number never appears in an error, a log line or a validation message.** Error bodies are fixed codes, and FastAPI's default validation error, which echoes the input, is replaced.
- Endpoints are `async def` with no `await`, so each request runs start to finish on the event loop thread. That keeps a thread-local database session and a single in-memory SQLite connection safe. The price is a blocked event loop, which a real deployment would avoid with a worker pool and connection pool.

## 2. Pieces

- `_CALLER_ID = re.compile(r"[A-Za-z0-9._-]{1,32}")`.
- `_ERRORS: list[tuple[type[VaultError], int, str, str]]`: status, code and fixed message per error, **most specific first, `VaultError` last**. Use the HTTP table in `errors.md` (`InvalidCard` 422, `PermissionDenied` 403, `AliasNotFound`/`UnknownTenant`/`UnknownKeyVersion` 404, `RecordShredded`/`KeyDestroyed` 410, `KeyInUse`/`DuplicateRecord` 409, `DetokenizeFailed`/`WrapError` 500 `decrypt_failed`, `VaultError` 500 `vault_error`). Messages are fixed text, never `str(exc)`, because some exceptions carry request values.
- `class AuthError(Exception)`: the request did not say who is calling.
- `@dataclass(frozen=True) Credentials`: `tenant_id: str`, `caller: Caller`.
- `async def get_credentials(x_tenant, x_role, x_caller_id) -> Credentials`: FastAPI dependency. Headers `X-Tenant` (required, 1 to 64 chars), `X-Role` (`tenant` or `proxy`, case-insensitive, required), `X-Caller-Id` (optional name for a proxy in the audit log). Raise `AuthError` if tenant is missing or too long, role is missing or not a `VaultRole`, or `X-Caller-Id` does not fully match `_CALLER_ID`. For `proxy` build `Caller.proxy(x_caller_id)` (or `Caller.proxy()` when absent); for `tenant` build `Caller.tenant(x_tenant)` (a tenant caller's identity is always its tenant id).
- `CurrentCredentials = Annotated[Credentials, Depends(get_credentials)]`.
- `_ERROR_DESCRIPTIONS`: 401 header missing or not accepted; 403 role may not do this; 404 no such alias, tenant or key version (another tenant's alias looks the same); 409 conflicts with state; 410 shredded or destroyed, never readable; 422 not valid, names fields never values; 500 could not complete, never says why.
- `_errors(*statuses) -> dict`: builds OpenAPI `responses` entries `{status: {"model": ErrorResponse, "description": ...}}`.
- `_can_be_invalid(operation: dict) -> bool`: `True` if the OpenAPI operation takes a body, a query parameter, or a non-string path parameter.
- `_error(status, code, message, fields=None) -> JSONResponse`: body is `ErrorResponse(...).model_dump(exclude_none=True)`.
- `_CREDENTIAL_HEADERS = ("x-tenant", "x-role")` and `_HEADER_SCHEMAS` (JSON schemas for the three headers: tenant string 1 to 64 chars, role enum of `VaultRole` values, caller id with the `_CALLER_ID` pattern).

## 3. `create_app(service: VaultService, session=None) -> FastAPI`

Use `db = session or db_session`. Create `FastAPI(title="Card vault", version="1.0.0", summary=..., description=..., servers=[{"url": "http://localhost:8000", "description": "Local demo app"}], openapi_tags=[aliases, keys, tenant], docs_url=None, redoc_url=None)`. The description repeats the proxy-only rule, the faked identity, and that every request is committed.

Inner `run(operation: Callable[[], T]) -> T`: run one request's work in its own transaction. Catch `VaultError` -> `db.commit()` then re-raise (so the audit entry for the denied or failed call is kept). Catch any other `BaseException` -> `db.rollback()` and re-raise. On success `db.commit()` and return. In `finally`, `db.remove()` if it has one, else `db.close()`.

Exception handlers:

- `AuthError` -> 401 `unauthenticated`, "X-Tenant and X-Role headers are required".
- `VaultError` -> walk `_ERRORS` in order with `isinstance`; fall back to 500 `vault_error`.
- `RequestValidationError` -> 422 `invalid_request`, "the request is not valid", with `fields` = sorted unique dotted `loc` paths (dropping `"body"`), **never the input values**.
- `Exception` -> 500 `internal_error`, "something went wrong".

Routes (all `async def`, all use `CurrentCredentials`, each with `operation_id`, `tags`, `summary`, and `responses` built from `_errors`):

- `POST /aliases` (`tokenize`): body `TokenizeRequest`. Call `service.tokenize(who.tenant_id, body.pan.get_secret_value(), caller=who.caller)` inside `run`. Set the response status to 201 if `created` else 200. Returns `TokenizeResponse`. Errors 401, 404, 410, 422.
- `GET /aliases/{alias}` (`detokenize`): `service.detokenize`; set `Cache-Control: no-store`; returns `DetokenizeResponse`. Errors 401, 403, 404, 410, 500.
- `DELETE /aliases/{alias}` (`delete_alias`): 204, no body. Errors 401, 404.
- `POST /aliases/{alias}/shred` (`shred_alias`): 204. Description notes that a copy of the row taken earlier keeps its wrapped key and `/tenant/shred` covers backups. Errors 401, 404.
- `POST /keys/rotate` (`rotate_key`): returns `KeyVersionResponse`. Errors 401, 403, 404, 410.
- `POST /keys/rewrap` (`rewrap_records`): query `batch_size` int, `ge=1, le=1000`, default 100. Call `service.rewrap_all(..., on_batch=lambda _total: db.commit())`, so an interrupted run keeps its progress. Returns `RewrapResponse(rewrapped, failed)`. Errors 401, 403, 404, 422.
- `POST /keys/{version}/retire` (`retire_key_version`): `version: int`. 204. A `ValueError` from the service (current version) becomes a 409 `current_key_version`, "the current key version cannot be retired". Errors 401, 403, 404, 409.
- `POST /tenant/shred` (`shred_tenant`): returns `ShredTenantResponse(destroyed)`. Errors 401, 403, 404. Description: irreversible.

Custom OpenAPI (`app.openapi = custom_openapi`, cached in `app.openapi_schema`): start from `FastAPI.openapi(app)` and then (a) for the three credential headers set `required` (`x-tenant` and `x-role` required, `x-caller-id` optional) and replace their schema from `_HEADER_SCHEMAS` (FastAPI marks defaulted headers optional, but here a missing one is a 401); (b) delete a `422` response from operations where `_can_be_invalid` is false; (c) where a 422 remains and is FastAPI's own `HTTPValidationError`, point it at `#/components/schemas/ErrorResponse` with the 422 description; (d) remove the `HTTPValidationError` and `ValidationError` component schemas.

## 4. `create_demo_app() -> FastAPI`

`Base.metadata.create_all(engine)`, a `FakeKMS` with a tenant created for each name in the `VAULT_TENANTS` environment variable (comma separated, stripped, default `acme,globex`), and `create_app(VaultService(kms, Store(), generate_key()))`. Run with `uvicorn <package>.app:create_demo_app --factory`. Document that keys live in this process only, so tokens cannot be read back after a restart.

Requirements:

- No `str(exc)` or request data in any response body.
- Google-style, Sphinx-friendly docstrings; full type hints.

## 5. Tests

Use FastAPI's `TestClient`, in-memory SQLite, a `FakeKMS` with two tenants, and only test cards `4111111111111111` / `5555555555554444`. Cover:

- Missing, malformed or unknown `X-Tenant`/`X-Role`/`X-Caller-Id` give 401 `unauthenticated`.
- Tokenize: 201 first time, 200 for the same card (including spaces/dashes), 422 for an invalid card with body `invalid_card`, 422 `invalid_request` for a missing/empty/overlong `pan` or an extra field, with `fields` listing names and the response text never containing the number.
- Detokenize: proxy gets 200 with the number and `Cache-Control: no-store`; tenant role gets 403 and an audit `DENIED` row persists (commit on failure); another tenant's alias is 404; shredded record is 410.
- Delete and shred return 204 and then 404 / 410 as appropriate.
- Rotate returns a new version; rewrap returns counts and rejects `batch_size=0` and `1001` with 422; retire returns 204, 409 `key_in_use` while records use the version, and 409 `current_key_version` for the current one; `/tenant/shred` returns the destroyed count and later tokenize is 410; a proxy or another tenant calling key endpoints gets 403.
- A no-leak test: send many requests, collect every response body, header and the audit rows, and assert none contains a card number.
- An unexpected exception inside a route returns 500 `internal_error` with the fixed body and rolls back.
- The OpenAPI document has required `x-tenant` and `x-role` headers, no `HTTPValidationError`, and a 422 only on operations that can be invalid.
- `create_demo_app` builds an app whose tenants come from `VAULT_TENANTS`.

## Done when

- The module and tests exist and follow the project's lint and format config.
- The test suite passes, and you've run it to confirm.
- Summarize the files you created.
