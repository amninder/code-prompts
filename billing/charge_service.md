# Prompt: `<pkg>/billing/charge_service.py`

Read `README.md` in this prompt set first (constants, models, conventions). `errors.py` and
`mock_psp.py` must already exist. This is the heart of the module. Take your time.

Create `<pkg>/billing/charge_service.py`: **charge a subscription once per billing period, however
many times it is asked.**

The module docstring explains the five rules below.

## The five rules

1. **Idempotency.** A charge's key is `sub_{subscription_id}:{YYYY-MM}` and `charges` has a unique
   constraint on it. The first request inserts the row and calls the PSP. A later request for the
   same period hits the constraint, reads the first request's row and returns the first result. The
   PSP is not called again. The PSP is *also* given a key in the `Idempotency-Key` header, so even
   if our database forgets, the PSP will not charge twice.
2. **The service never commits.** Insert, PSP call and update all happen in the caller's
   transaction; the service only `flush`es. A concurrent duplicate waits on the unique index until
   the first request finishes, then reads its final result. If a worker dies after the PSP call
   but before its commit, the row is rolled back and the next run sends the same key to the PSP,
   which answers with the original result.
3. **Declines.** A *soft* decline is retried with exponential backoff (`tenacity`), each try with
   its **own** PSP key (`<key>:a2`, `<key>:a3`), because a PSP replays a decline for a key it has
   already answered. A *hard* decline is final: the subscription becomes `past_due`, nothing is
   retried.
4. **Unknown outcomes.** A timeout or a 5xx means we do not know whether the card was charged. The
   **same** PSP key is tried again (safe). If the tries run out the charge stays `pending`, and
   `recover_pending` settles it later by asking the PSP again with the same key.
5. **The CVC rule.** A CVC alias (one-hour life) is passed in for the first charge only. It goes to
   the PSP and nowhere else: not into the database, a log line, an exception or a result.

## Imports

`calendar`, `logging`, `time`, `collections.abc.Callable`, `dataclasses.dataclass`,
`datetime.date`, `typing.Any`, `httpx`, `sqlalchemy.select`, `sqlalchemy.exc.IntegrityError`,
`sqlalchemy.orm.Session`, from `tenacity`: `Retrying`, `retry_if_exception_type`,
`stop_after_attempt`, `wait_exponential`, and `tenacity.wait.wait_base`; the constants
(`IDEMPOTENCY_HEADER`, `IDEMPOTENCY_KEY_FORMAT`, `MAX_CHARGE_ATTEMPTS`, `PERIOD_FORMAT`,
`PSP_TIMEOUT_SECONDS`, `RETRY_WAIT_MAX_SECONDS`, `RETRY_WAIT_MULTIPLIER_SECONDS`, `ChargeStatus`,
`DeclineType`, `SubscriptionStatus`); the models `Charge`, `PaymentCard`, `Subscription`; and from
`.errors`: `PspRejected`, `PspTimeout`, `PspUnavailable`, `SoftDeclined`.

`logger = logging.getLogger(__name__)` and `CREDENTIAL_TYPE = "pan_alias"` (documented: the
credential sent is a PAN alias that an outbound proxy turns into a number).

## Helpers (module-level functions)

* `period_of(day: date) -> str`: `day.strftime(PERIOD_FORMAT)`, e.g. `2026-12`.
* `idempotency_key(subscription_id: int, period: str) -> str`: e.g. `sub_7:2026-12`.
* `advance(day: date, interval: str) -> date`: next billing date. `week` adds 7 days. `month` and
  `year` (12 months) add whole months, and a day that does not exist in the target month lands on
  that month's last day (`2026-01-31` plus a month is `2026-02-28`). Any other interval raises
  `ValueError(f"unsupported billing interval: {interval!r}")`. Use `calendar.monthrange`.

## Data classes

* `@dataclass(frozen=True) PspResult`: `approved: bool`, `psp_charge_id: str | None = None`,
  `decline_code: str | None = None`, `decline_type: DeclineType | None = None`.
* `@dataclass(frozen=True) ChargeResult`: `charge_id: int`, `idempotency_key: str`,
  `status: ChargeStatus`, `decline_code: str | None`, `duplicate: bool`, `attempts: int`.
  `duplicate` is `True` when the period already had a charge, so nothing went to the PSP.

## `PspClient`

`PspClient(client: httpx.Client, name: str = "A", timeout: float = PSP_TIMEOUT_SECONDS)`. `name`
is stored on the charge's `psp` column. One method:

`charge(payload: dict, key: str) -> PspResult` does `client.post("/charges", json=payload,
headers={IDEMPOTENCY_HEADER: key}, timeout=timeout)` and maps:

* `httpx.TimeoutException` becomes `PspTimeout("no reply from the PSP")` (chain with `from exc`);
* any other `httpx.TransportError` becomes `PspUnavailable("could not reach the PSP")`. Order
  matters: catch the timeout first, because it is a subclass;
* status `>= 500` becomes `PspUnavailable(f"PSP answered {status}")`;
* status `402` becomes `PspResult(approved=False, decline_code=body.get("decline_code"),
  decline_type=DeclineType(body.get("decline_type", "hard")))`. An unknown type means hard;
* status `200` or `201` becomes `PspResult(approved=True, psp_charge_id=body.get("id"))`;
* anything else becomes `PspRejected(f"PSP answered {status}")`.

Error messages hold no request data.

## `ChargeService`

`ChargeService(psp: PspClient, *, max_attempts=MAX_CHARGE_ATTEMPTS, wait: wait_base | None = None,
sleep: Callable[[float], None] = time.sleep)`. Default `wait` is
`wait_exponential(multiplier=RETRY_WAIT_MULTIPLIER_SECONDS, max=RETRY_WAIT_MAX_SECONDS)`. Tests
inject `sleep` (a recorder) so no test really waits.

### `charge(session, subscription, period=None, *, cvc_alias=None) -> ChargeResult`

1. `period = period or period_of(subscription.next_billing_date)`; `key = idempotency_key(...)`.
2. Build a `Charge` row: subscription id, key, the subscription's amount and currency, status
   `PENDING`, `credential_type=CREDENTIAL_TYPE`, `attempt=1`.
3. Insert it inside `with session.begin_nested():` (a savepoint) with `add` and `flush`.
4. On `IntegrityError` the period was already charged: select the existing row by key (`.one()`),
   call `_sync_subscription(subscription, existing)` (it repairs the date after a replayed
   success), log at info and return `_result(existing, duplicate=True)`. **No PSP call.**
5. Otherwise call `_run(session, charge, subscription, start_attempt=1, cvc_alias=cvc_alias)` and
   return `_result(charge, duplicate=False)`.

The savepoint is why a duplicate does not poison the caller's transaction.

### `recover_pending(session, limit=100) -> list[ChargeResult]`

Select `Charge` rows with status `PENDING`, ordered by id, `.limit(limit)`,
`.with_for_update(skip_locked=True)`. For each, call `_run(session, charge, charge.subscription,
start_attempt=charge.attempt, cvc_alias=None)` (the CVC alias is gone by now) and collect
`_result(charge, duplicate=False)`. Safe to run at any time and from several workers: rows are
locked with SKIP LOCKED and the PSP key stops a second charge.

### Private methods (each with a docstring)

* `_payload(subscription, cvc_alias)`: `{"amount", "currency", "source": {"alias":
  card.pan_alias, "exp_month", "exp_year"}}` from `subscription.payment_method`, plus
  `"cvc_alias"` only when one was given. **Never a card number.**
* `_run(session, charge, subscription, *, start_attempt, cvc_alias)`:
  * Build the payload once. Keep `state = {"n": start_attempt, "sent": start_attempt,
    "latency_ms": None}`.
  * Inner `attempt()`: set `state["sent"] = state["n"]`; time the call with
    `time.perf_counter()` (record `latency_ms` in a `finally`); call
    `self._psp.charge(payload, f"{charge.idempotency_key}:a{state['n']}")`. If the result is a
    soft decline, do `state["n"] += 1` and `raise SoftDeclined(result)`; otherwise return it.
  * `Retrying(stop=stop_after_attempt(max_attempts), wait=self._wait,
    retry=retry_if_exception_type((SoftDeclined, PspTimeout, PspUnavailable)),
    sleep=self._sleep, reraise=True)`.
  * Set `charge.psp = self._psp.name`, then `result = retrying(attempt)` with these outcomes:
    `SoftDeclined` (tries ran out): `result = exc.result`. `PspTimeout` / `PspUnavailable` (tries
    ran out): `result = None`, the charge stays `PENDING`. `PspRejected`: status `FAILED`,
    `decline_code = "psp_rejected"`, `result = None`, no retry.
  * Set `charge.attempt = state["sent"]` and `charge.latency_ms`. If `result` is not `None`, call
    `_settle`. `session.flush()` and log `charge <key> -> <status> after <n> try(ies)`. **Never
    commit.**
  * Why the key differs: after a soft decline the next try gets `:a2` (a new PSP key). After a
    timeout or 5xx `state["n"]` does not change, so the **same** key is reused. That is the
    difference between "ask again" and "try again".
* `_settle(charge, subscription, result)`: approved gives `SUCCEEDED`, `decline_code = None` and
  `_sync_subscription`. Otherwise `DECLINED` with the code, and if the decline is hard,
  `subscription.status = PAST_DUE`.
* `_sync_subscription(subscription, charge)`: do nothing unless the charge `SUCCEEDED`. Do nothing
  unless `charge.idempotency_key` equals the key of the subscription's *current*
  `next_billing_date` period. Then `next_billing_date = advance(...)`. It is idempotent: a replay
  after a crash fixes the date once, and a later replay finds the date already moved and does
  nothing.
* `_result(charge, *, duplicate)`: build the `ChargeResult` (`ChargeStatus(charge.status)`,
  `attempts=charge.attempt`).

## Tests (`tests/billing/test_charge_service.py`, plus `support.py`)

`support.py`: a `BillingTestCase` base with a fixed `TODAY`, a helper `make_client(psp)` that
builds `httpx.Client(base_url="http://psp.test", transport=psp.transport())`, a `CVC_ALIAS`
constant, `begin_transaction()` (see the README's SQLite quirk) and
`everything_in_the_database()` that returns every cell of every table as a string, for the CVC test.
Factories for the models, in `tests/factories/`.

Cases (use `subTest` where several inputs share one assertion):

* Happy path: `succeeded`, 1 attempt, `next_billing_date` moved one interval, PSP body holds the
  alias and expiry and **no card number**.
* **Duplicate**: a second `charge` for the same period returns `duplicate=True`, the same
  `charge_id`, and the PSP was called once. Same result after a `commit`.
* Soft decline then approve: `succeeded`, 2 attempts, one recorded sleep of 1.0, PSP key
  `...:a2`. Soft declines until the tries run out: `declined`, `insufficient_funds`, 3 attempts,
  sleeps `[1.0, 2.0]`, subscription still `active`.
* Hard decline: `declined`, `stolen_card`, 1 attempt, no sleeps, subscription `past_due`.
* `server_error` then approve: the **same** key reused (no `:a2`). Timeout until the tries run out
  with `max_attempts=1`: `pending`. Then `recover_pending` settles it: `succeeded`, still one
  PSP charge, date moved.
* `late_reply`: the card was charged once, the retry with the same key replays the approval, and
  the result is `succeeded`.
* A `PspRejected` (for example the PSP answers 422): `failed`, `psp_rejected`, no retry.
* **CVC**: the PSP saw one, `everything_in_the_database()` does not contain it, and neither do the
  captured log records or the result.
* Rollback: after `begin_transaction()`, a `session.rollback()` removes the charge row.
* `advance`: week, month, end-of-month clamp (`subTest`), year, leap day, bad interval raises.
* `PspClient` mapping of each status and each httpx exception (`subTest`).
* Optional Postgres tests (`@pytest.mark.postgres`, skipped without Docker): 20 threads charging the
  same subscription give exactly one charge row and one PSP charge.
