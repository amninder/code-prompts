# Prompt: `<pkg>/billing/mock_psp.py`

Read `README.md` in this prompt set first (constants, models, conventions). Build `errors.py`
before this file is *used*; this file itself only needs the constants.

Create `<pkg>/billing/mock_psp.py`: a **scriptable fake payment processor**. The real logic is a
plain object, so tests are fast and need no network. A thin FastAPI app puts the same object
behind HTTP so a person can also run it by hand.

The module docstring explains the modes table below, the idempotency behaviour and the "no card
numbers" rule.

## Imports

`asyncio`, `json`, `collections.deque`, `dataclasses.dataclass/field`, `typing.Annotated/Any`,
`httpx`, `fastapi.FastAPI/Header/Request`, `fastapi.responses.JSONResponse`, and from the
constants: `HARD_DECLINE_CODE`, `IDEMPOTENCY_HEADER`, `SOFT_DECLINE_CODE`, `DeclineType`,
`PspMode`.

## Modes (`PspMode`) and what the client sees

| Mode | Reply | Is the card charged? |
| --- | --- | --- |
| `approve` | 201 with an id | yes |
| `soft_decline` | 402, `decline_type: "soft"` | no |
| `hard_decline` | 402, `decline_type: "hard"` | no |
| `timeout` | no reply at all | **no** |
| `server_error` | 503 | **no** |
| `late_reply` | no reply in time | **yes** (the nasty one) |

## Public API

* `Reply = tuple[int, dict[str, Any]]` (status, JSON body), with a docstring.
* `class PspNoReply(Exception)`: raised inside the mock when it chooses to say nothing.
* `@dataclass(frozen=True) ChargeRecord`: `psp_id`, `idempotency_key`, `amount`, `currency`,
  `alias`, `saw_cvc: bool`. It never keeps the CVC alias, only whether one was present.
* `@dataclass MockPsp` with fields `default_mode: PspMode = APPROVE`, `hang_seconds: float = 30.0`,
  `calls: int = 0`, `replays: int = 0`, `charges: list[ChargeRecord]`, `bodies: list[dict]`, and
  private `_script: deque[PspMode]` and `_answers: dict[str, Reply]`. Methods:
  * `set_mode(mode)`: answer every new charge this way from now on.
  * `script(*modes)`: use these modes for the next new charges, one each, then fall back to the
    default. It replaces any earlier script.
  * `scripted` property: tuple of scripted modes not used yet, next one first.
  * `handle(key, payload) -> Reply`: see below. Raises `PspNoReply`.
  * `transport() -> httpx.MockTransport`: see below.
* `create_mock_psp_app(psp: MockPsp | None = None) -> FastAPI`: see below.

Private helpers (each with a docstring): `_next_mode`, `_remember`, `_charge`, `_json`,
`_validate`, `_decline`.

## `handle(key, payload)` step by step

1. `calls += 1`.
2. `_validate(payload)`. If it returns a code, answer `(422, {"error": code})`. A refused request
   is not recorded and not remembered.
3. Append a copy of the body **without `cvc_alias`** to `bodies`. Tests scan `bodies` for card
   numbers, and the CVC alias must not be kept anywhere.
4. If `key` is already in `_answers`: `replays += 1` and return that stored answer. **No second
   charge.** This is what makes retrying after a timeout safe.
5. Otherwise take the next mode (`_script.popleft()` if the script is not empty, else
   `default_mode`) and act:
   * `timeout`: `raise PspNoReply`. Nothing is stored, nothing is charged.
   * `server_error`: return `(503, {"error": "unavailable"})`. Nothing stored.
   * `soft_decline` / `hard_decline`: build the decline, **remember it under the key**, return it.
     A PSP replays a decline for a key it has already answered, so the client must use a new key to
     try again.
   * `approve`: `_charge`, remember the answer, return it.
   * `late_reply`: `_charge`, remember the answer, **then** `raise PspNoReply`. The card is charged
     but the caller never hears.

`_charge(key, payload)` appends a `ChargeRecord` with id `f"psp_{n:06d}"` (n = number of charges
including this one) and returns `(201, {"id", "status": "approved", "amount", "currency",
"idempotency_key"})`.

`_decline(code, kind)` returns `(402, {"status": "declined", "decline_code": code, "decline_type":
kind.value})` using `SOFT_DECLINE_CODE` / `HARD_DECLINE_CODE`.

## `_validate(payload) -> str | None`

Return a **fixed error code**, never a value from the payload:

* `source` missing, not a dict, or `source.alias` not a string: `"source_alias_required"`.
* `"number"` or `"pan"` inside `source`, or `"pan"` at the top level: `"card_number_not_accepted"`.
  The PSP never accepts a card number, so a bug that sends a real PAN fails loudly.
* `amount` not an `int`, a `bool`, or `<= 0`: `"invalid_amount"`.
* `currency` not a string of length 3: `"invalid_currency"`.
* otherwise `None`.

## `transport()`

Return an `httpx.MockTransport` whose handler:

* reads the `Idempotency-Key` header; if absent, `httpx.Response(400, json={"error":
  "idempotency_key_required"})`;
* decodes the body with `_json(request)` (an empty dict if the body is not a JSON object), calls
  `handle`, and returns `httpx.Response(status, json=body)`;
* turns `PspNoReply` into `raise httpx.ReadTimeout("no reply", request=request) from None`, which
  is what a real hung connection raises.

## `create_mock_psp_app(psp)`

A FastAPI app titled "Mock PSP", with `app.state.psp = psp`:

* `POST /charges`: needs the `Idempotency-Key` header (`Header(alias=IDEMPOTENCY_HEADER)`), else
  400 `idempotency_key_required`. Read the JSON body (an empty dict on a bad body). Call `handle`.
  On `PspNoReply`: `await asyncio.sleep(psp.hang_seconds)` then answer 504 `gateway_timeout`, so a
  client with a shorter timeout gives up first.
* `GET /charges`: the charges made so far, as `{"id", "idempotency_key", "amount"}`. No card data.
* `PUT /behaviour`: body `{"mode": "...", "script": ["...", ...]}`, both optional. Applies
  `set_mode` and `script`. Returns `{"mode": <default>, "script": [<remaining>]}`.

## Tests (`tests/billing/test_mock_psp.py`)

* Approve: 201, an id `psp_000001`, one charge recorded.
* **Same key twice**: identical answers, `len(charges) == 1`, `replays == 1`.
* Hard and soft declines: 402 with the right code and type; the same key replays the decline, a
  new key can succeed after the mode changes.
* `timeout`: `PspNoReply`, nothing charged; the same key works afterwards. `server_error`: 503,
  nothing charged. `late_reply`: `PspNoReply` **and** one charge; the same key then replays the
  approval.
* `script(SERVER_ERROR, SOFT_DECLINE)` then the default gives `[503, 402, 201]`; `scripted`
  shrinks as modes are used.
* `_validate`: each error code (`subTest`), a `pan` field gives `card_number_not_accepted`, and a
  refused request does not touch `charges`, `bodies` or `_answers`.
* `bodies` never contains `cvc_alias`, while `ChargeRecord.saw_cvc` is `True` for that request.
* Transport: 201 over `httpx.Client(base_url=..., transport=psp.transport())`; a missing header
  gives 400; `timeout` raises `httpx.ReadTimeout`.
* FastAPI app with `TestClient`: POST, GET and PUT `/behaviour`; set `hang_seconds` to `0` to test
  the 504 without waiting.
