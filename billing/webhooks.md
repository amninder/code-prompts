# Prompt: `<pkg>/billing/webhooks.py`

Read `README.md` in this prompt set first (constants, models, the `find_pans` prerequisite).
`errors.py` must already exist.

Create `<pkg>/billing/webhooks.py`: **receive card-updater webhooks safely.** A webhook is a
stranger knocking on the door, so trust nothing until it has been checked.

The module docstring lists the four checks, then the "answer fast, re-read the truth" rule:

1. **Signature.** `X-Signature` is `t=<unix seconds>,v1=<hex>`, where the hex is HMAC-SHA256 of
   `"<t>." + raw body` with a shared secret, compared in constant time.
2. **Freshness.** A signed timestamp more than `SIGNATURE_TOLERANCE_SECONDS` from now is refused,
   or someone who recorded a valid request could replay it forever.
3. **No card numbers.** A body that holds a Luhn-valid card number is refused and not stored.
   Events carry ids and statuses only.
4. **Duplicates.** `event_id` is unique in `webhook_events`. A second delivery is answered 200 and
   ignored, because senders retry and expect an acknowledgement.

Then **answer 200 at once** and process afterwards: a slow handler makes the sender time out and
send the event again. Processing **re-reads the card** from its source and writes what it finds,
instead of applying what the event says. Events can arrive late and out of order, so an event is
only a nudge ("this card changed, go and look"). Two events in any order lead to the same final
state.

## Imports

`hashlib`, `hmac`, `json`, `logging`, `time`, `collections.abc.Callable`, `dataclasses.dataclass`,
`datetime.UTC/datetime`, `typing.Any/Protocol`, `fastapi.BackgroundTasks/FastAPI/Request`,
`fastapi.responses.JSONResponse`, `sqlalchemy.select`, `sqlalchemy.exc.IntegrityError`,
`sqlalchemy.orm.Session/scoped_session`, constants `SIGNATURE_HEADER`,
`SIGNATURE_TOLERANCE_SECONDS`, `SubscriptionStatus`, `find_pans`, the models `PaymentCard`,
`Subscription`, `WebhookEvent`, the shared `db_session`, and `from .errors import SignatureError`.
Define `__all__ = ["CardReader", "CardSnapshot", "EventProcessor", "create_webhook_app", "sign",
"verify_signature"]`.

## Signing

* `sign(secret: bytes, body: bytes, timestamp: int) -> str`: digest is
  `hmac.new(secret, f"{timestamp}.".encode() + body, hashlib.sha256).hexdigest()`; return
  `f"t={timestamp},v1={digest}"`. The sender uses this, and so do the tests.
* `verify_signature(secret, body, header, *, now: float, tolerance=SIGNATURE_TOLERANCE_SECONDS)
  -> None`:
  * header absent or empty: `SignatureError("missing")`;
  * parse `key=value` pairs split on `,` (ignore items without `=`); `t` must be an int and `v1`
    present, else `SignatureError("malformed")` (`from None`);
  * recompute with `sign` and compare with **`hmac.compare_digest`**; a difference is
    `SignatureError("mismatch")`;
  * only then check age: `abs(now - timestamp) > tolerance` is `SignatureError("stale")`.
  * The signature is checked **before** the age, so a forged request learns nothing about the
    clock. `body` must be the raw bytes exactly as received; re-encoded JSON would not match.

## The card source

* `@dataclass(frozen=True) CardSnapshot`: `card_id`, `pan_alias: str | None`, `last4`,
  `bin: str | None`, `exp_month: int`, `exp_year: int`, `brand: str | None`,
  `card_type: str | None`, `closed: bool = False`.
* `class CardReader(Protocol)` with `fetch(self, card_id: str) -> CardSnapshot | None`. The real
  one calls the card platform's API; tests pass a fake. `None` means the source does not know the
  card.

## `EventProcessor(reader, session=None, clock=lambda: datetime.now(UTC))`

The session defaults to the shared `db_session`.

`process(event_id: str) -> bool`:

1. Load the `WebhookEvent` by `event_id`. If it is missing or `processed_at` is set, return
   `False` (so it is safe to call twice).
2. If it has a `card_id`: `reader.fetch(card_id)` inside `try`. Any exception is logged with
   `logger.exception` (the message names only the event id) and the method returns `False`,
   leaving the event unprocessed so it can be tried again. A non-`None` snapshot goes to
   `_apply`.
3. Set `processed_at = clock()`, `session.commit()`, return `True`.

`_apply(snapshot)`: find the `PaymentCard` by `card_id`; if none, return. Overwrite `pan_alias`,
`last4`, `bin`, `exp_month`, `exp_year`, `brand`, `card_type` **from the snapshot, not from the
event**. If `snapshot.closed`, set every `ACTIVE` subscription that uses this card to `PAUSED`, so
the billing run stops charging it.

## The app: `create_webhook_app(secret, reader, *, session=None, clock=time.time, run_later=_run_later) -> FastAPI`

`_run_later(tasks, function, event_id)` is the default scheduler: `tasks.add_task(function,
event_id)`. Tests pass a `run_later` that only collects the task, to prove the response does not
wait for processing. `_store_event(session, event) -> bool` inserts a `WebhookEvent`
(`event_id=event["id"]`, `event_type=event["type"]`, `card_id=(event.get("data") or
{}).get("card_id")`, `payload=event`) inside `session.begin_nested()` with `add` and `flush`; an
`IntegrityError` returns `False`, success `True`.

`POST /webhooks/account-updater` (an `async def`; do not `await` database calls, so the work stays
on the event-loop thread):

1. `body = await request.body()`.
2. `verify_signature(secret, body, request.headers.get(SIGNATURE_HEADER), now=clock())`. A
   `SignatureError` gives **401** `{"error": "stale_timestamp"}` if its code is `stale`, else
   `{"error": "invalid_signature"}`. The code never says which check failed beyond that.
3. `find_pans(body.decode("utf-8", errors="replace"))` non-empty gives **400**
   `{"error": "card_number_in_event"}`. Nothing is stored.
4. Parse JSON. It must be an object with string `id` and string `type`, else **400**
   `{"error": "invalid_event"}` (catch `ValueError` and `KeyError`).
5. `_store_event` then `commit`, and in a `finally` release the session (`db.remove()` for a
   `scoped_session`, else `db.close()`).
6. Not new: **200** `{"status": "duplicate"}`. New: `run_later(tasks, process, event["id"])` and
   **200** `{"status": "accepted"}`.

The inner `async def process(event_id)` calls `processor.process(event_id)` and releases the
session in a `finally`.

Refusals are **fixed codes and never repeat the request**, so a log of responses never holds a card
number.

## Tests (`tests/billing/test_webhooks.py`)

Fix `clock`, use a fake `CardReader`, and a `TestClient`. Use `4111111111111111` only to test the
refusal.

* `sign` then `verify_signature` passes. A changed body, a wrong secret (`mismatch`), a missing or
  empty header (`missing`), garbage such as `"t=abc"` or `"v1=00"` (`malformed`), an old timestamp
  and a far-future one (`stale`): loop with `subTest`. Show that a wrong signature with a stale
  timestamp reports `mismatch`.
* App: valid event gives 200 `accepted` and a stored row; the same event again gives `duplicate`
  and a single row; bad signature gives 401 `invalid_signature`; stale gives 401
  `stale_timestamp`; a body with a Luhn-valid number gives 400 `card_number_in_event` and **no
  row**; a body that is not JSON, or lacks `id` or `type`, gives 400 `invalid_event`.
* The response does not wait: with a `run_later` that only collects, the row exists, the card is
  unchanged, `processed_at` is `None`. Run the collected task and then it changes.
* Re-read, not trust: an event that claims `exp_year` 1999 leaves the card with the reader's year.
* Two events for one card arriving in either order give the same final card.
* A closed card pauses its active subscriptions and leaves paused ones alone.
* The reader raising an error leaves `processed_at` `None`, `process` returns `False`, and a later
  call succeeds. An unknown card id still marks the event processed. Processing twice returns
  `True` then `False`.
* The 401 and 400 response bodies contain neither the secret nor any digits from the request.
