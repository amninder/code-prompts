# Billing: prompt set

A set of prompts for Claude Code that rebuilds a **safe recurring-billing module** in a new Python
project. One prompt file per source file. Give Claude Code this README first, then the prompts in
the build order below, one at a time. Run the tests after each one.

## What gets built

A card is saved once and charged every period (a month, say) through a payment processor (PSP).
The rules that matter:

1. **Never charge a subscription twice for the same period**, however many times the code is
   asked, from however many workers, and however the PSP misbehaves.
2. **A soft decline is retried** with exponential backoff. **A hard decline is final** and marks
   the subscription `past_due`.
3. **A timeout does not mean "not charged".** The outcome is unknown, so the charge stays
   `pending` until it is settled by asking the PSP again with the same idempotency key.
4. **The CVC is never stored, logged or returned.** It goes to the PSP and nowhere else.
5. **No card number is ever stored, sent or logged.** Only aliases (stand-ins) are used.
6. **Webhooks are strangers.** Verify the signature, refuse stale ones, de-duplicate, answer fast,
   and re-read the truth instead of believing the event.
7. **Several workers may bill at once** without taking the same subscription.

## Build order (each file only imports the ones above it)

```text
README.md        shared constants, models, conventions        (do this first)
model.md         the database models and the database module  (before everything else)
schema.md        the Pydantic schemas for the models          (after model.md)
__init__.md      the package marker
errors.md        the exceptions
mock_psp.md      a fake PSP you can script (and its HTTP face)
charge_service.md  the cashier: one charge per period, retries, recovery
billing_run.md   the manager: find who is due, charge, commit in batches
webhooks.md      the mailroom: signed, de-duplicated, re-read card updates
```

```text
<pkg>/
├── constants/billing.py        shared constants and enums (below)
├── models/                     Subscription, PaymentCard, Charge, WebhookEvent (model.md)
├── schemas/                    Pydantic v2 request and response schemas (schema.md)
└── billing/
    ├── __init__.py
    ├── errors.py
    ├── mock_psp.py             uses constants
    ├── charge_service.py       uses constants, models, errors
    ├── billing_run.py          uses constants, models, charge_service
    └── webhooks.py             uses constants, models, errors, a find_pans helper
```

Replace `<pkg>` with the project's package name. If the project already has models, constants or
a database module, reuse them and adapt the names below instead of duplicating them.

## Prerequisites

* Python 3.12 or newer.
* Libraries: `sqlalchemy` (2.x, synchronous `Session`), `fastapi`, `httpx`, `tenacity`; for
  tests `pytest`, `factory_boy`, optionally `testcontainers` with PostgreSQL.
* A database module that exposes `Base` (declarative base), `engine`, and a `db_session`
  (a `scoped_session`). Tests run on in-memory SQLite with `StaticPool`; the concurrency tests
  need real PostgreSQL.
* A helper `find_pans(text: str) -> list[str]` that returns every Luhn-valid run of 13 to 19
  digits found in `text` (spaces and dashes inside a number allowed). If the project does not
  have one, write it first in `<pkg>/utils/pans.py`: scan with a regex for digit runs, strip
  separators, keep those whose length is 13 to 19 and whose Luhn check passes.

## Shared constants: `<pkg>/constants/billing.py`

Create this file before anything else. Every constant has a docstring (a string literal under it).

```python
from enum import StrEnum

IDEMPOTENCY_KEY_FORMAT = "sub_{subscription_id}:{period}"   # period is YYYY-MM
PERIOD_FORMAT = "%Y-%m"
IDEMPOTENCY_HEADER = "Idempotency-Key"          # carries the key to the PSP
MAX_CHARGE_ATTEMPTS = 3                         # counting the first try
RETRY_WAIT_MULTIPLIER_SECONDS = 1.0             # wait before try n+1 is this * 2 ** (n - 1)
RETRY_WAIT_MAX_SECONDS = 60.0
PSP_TIMEOUT_SECONDS = 5.0
DEFAULT_BATCH_SIZE = 50                         # subscriptions claimed and committed at a time
SIGNATURE_HEADER = "X-Signature"                # value: t=<unix seconds>,v1=<hex HMAC-SHA256>
SIGNATURE_TOLERANCE_SECONDS = 300
CARD_UPDATED_EVENT = "card.updated"
CARD_CLOSED_EVENT = "card.closed"
SOFT_DECLINE_CODE = "insufficient_funds"        # used by the mock PSP
HARD_DECLINE_CODE = "stolen_card"               # used by the mock PSP


class ChargeStatus(StrEnum):        PENDING = "pending"; SUCCEEDED = "succeeded"; DECLINED = "declined"; FAILED = "failed"
class SubscriptionStatus(StrEnum):  ACTIVE = "active"; PAUSED = "paused"; CANCELLED = "cancelled"; PAST_DUE = "past_due"
class DeclineType(StrEnum):         SOFT = "soft"; HARD = "hard"
class PspMode(StrEnum):             APPROVE = "approve"; SOFT_DECLINE = "soft_decline"; HARD_DECLINE = "hard_decline"
                                    TIMEOUT = "timeout"; SERVER_ERROR = "server_error"; LATE_REPLY = "late_reply"
```

(Write the enums one member per line in the real file.)

## Models (SQLAlchemy 2.x, `Mapped[...]` / `mapped_column`)

The full prompt for these is `model.md`, and `schema.md` covers the matching Pydantic schemas. The
summary below is the quick reference. If a model exists, only add what is missing. Add each model's tables to the autouse test fixture.

**`PaymentCard`** (table `payment_methods`): `id` PK; `card_id` `String(64)` unique indexed (the
card platform's id); `pan_alias` `String(128)` nullable; `last4` `String(4)`; `bin`
`String(8)` nullable; `exp_month` `SmallInteger`; `exp_year` `SmallInteger`; `brand`
`String(32)` nullable; `card_type` `String(16)` nullable (`credit`, `debit`, `prepaid`);
`created_at`, `updated_at` (server default `now()`, `onupdate`). There is **deliberately no
column** for a card number, a CVC, a network token or a cryptogram. `__repr__` shows only
`card_id` and the last four.

**`Subscription`** (table `subscriptions`): `id` PK; `payment_method_id` FK to
`payment_methods.id` indexed, with relationship `payment_method`; `sku` `String(64)`;
`amount_cents` int; `currency` `String(3)`; `interval` `String(16)` default `"month"` (`week`,
`month` or `year`); `status` `String(16)` default `"active"` indexed; `next_billing_date`
`Date`; `created_at`, `updated_at`. A `customer_id` FK is fine if the project has customers.

**`Charge`** (table `charges`): `id` PK; `subscription_id` FK indexed, with relationship
`subscription`; `idempotency_key` `String(128)` **unique** indexed; `amount_cents` int;
`currency` `String(3)`; `status` `String(16)` default `"pending"` indexed; `psp` `String(16)`
nullable; `credential_type` `String(16)` nullable; `decline_code` `String(32)` nullable;
`latency_ms` int nullable; `attempt` int default 1; `created_at`. The unique key is what makes
"one charge per period" a database guarantee. It records only the *kind* of credential used.

**`WebhookEvent`** (table `webhook_events`): `id` PK; `event_id` `String(128)` **unique**
indexed; `event_type` `String(64)` indexed; `card_id` `String(64)` nullable indexed; `payload`
JSON default `{}`; `received_at` (server default `now()`); `processed_at` nullable.

## Conventions (change them if the new project differs)

* Every module, class, function, method, test, factory and fixture has a **Google-style
  docstring** (`Args:`, `Returns:`, `Raises:`, `Attributes:`), so Sphinx with napoleon can build
  docs. Add each public module to `docs/api.rst` as an `automodule`.
* Tests are `unittest.TestCase` classes run by pytest. Use `assertEqual(actual, expected)` and
  the other `assert*` methods, never bare `assert`. Use `self.subTest(...)` instead of
  `parametrize`. Async tests use `unittest.IsolatedAsyncioTestCase`.
* `pytest.ini`: `asyncio_mode = auto`, `testpaths = tests`, and a registered marker
  `postgres: needs Docker, starts a real PostgreSQL with testcontainers`.
* An autouse fixture creates and drops all tables around every test (in-memory SQLite,
  `StaticPool`, `check_same_thread=False`). Factories use `factory_boy` with
  `sqlalchemy_session_persistence = "flush"`.
* Fix the clock in tests. Replace the PSP with the mock. Use only well-known public test card
  numbers such as `4111111111111111`, and only inside the sniffer's allow-list or in tests of the
  refusal itself.
* Tests live in `tests/billing/`, one file per module, with shared helpers in
  `tests/billing/support.py`.

### SQLite quirk to remember

`pysqlite` does not open a transaction for `SAVEPOINT` or `SELECT`, only for a write. A test that
checks "a rollback undoes the charge" must perform a harmless write first (for example
`UPDATE subscriptions SET id = id WHERE id = 0`) in a helper such as `begin_transaction()`.
PostgreSQL does not have this problem.

## Known gap (leave it, but document it in the charge service's docstring)

A soft decline that has used up its retries is not rescheduled for a later day. The subscription
stays due, and a re-run returns the stored decline without calling the PSP again.
