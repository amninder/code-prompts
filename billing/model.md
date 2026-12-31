# Prompt: the database models for billing

Read `README.md` in this prompt set first (conventions, constants). **Build these before
everything else**, even before `errors.md`. The billing code needs them, and the shared constants
(`ChargeStatus`, `SubscriptionStatus`) must already exist.

Create the SQLAlchemy 2.x models below in `<pkg>/models/`, one file per model, with a package
`__init__.py` that imports every model (so `Base.metadata` knows all tables) and lists them in
`__all__`. If the project already has some of these models or a database module, **reuse them**
and only add the missing columns.

## Prerequisite: the database module

`<pkg>/models/config/` must expose:

* `Base`: `declarative_base()`.
* `engine`: built from the `SQLALCHEMY_CONNECTION_URI` environment variable (load `.env` with
  `python-dotenv`). **When it is unset or empty, use in-memory SQLite** with `StaticPool` and
  `connect_args={"check_same_thread": False}` so every connection shares one database. Tests rely
  on this.
* `db_session`: a `scoped_session` (one session per thread) over a `sessionmaker(bind=engine,
  autoflush=False, expire_on_commit=False)`, built by a `make_scoped_session(session_options=None)`
  function that also accepts a `scopefunc`. Also export `SessionLocal = db_session.session_factory`.

`autoflush=False` means code must `flush()` or `commit()` before reading back what it wrote.

## `mixins.py`: `TimestampMixin`

Two columns, both filled in by the database:

```python
created_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), server_default=func.now())
updated_at: Mapped[datetime] = mapped_column(
    DateTime(timezone=True), server_default=func.now(), onupdate=func.now()
)
```

Document them under `Attributes:`.

## `customer.py`: `Customer(TimestampMixin, Base)`, table `customers`

`id` PK; `email` `String(255)` unique indexed; `name` `String(255)`. `__repr__` shows only the id
(`<Customer 7>`), so an email never reaches a log.

## `payment_card.py`: `PaymentCard(TimestampMixin, Base)`, table `payment_methods`

A saved card. Only the card platform's id, an alias and display fields are stored. The class
docstring states: **there is deliberately no column for a PAN, CVC, network token or cryptogram.**

| Column | Type | Notes |
| --- | --- | --- |
| `id` | int PK | |
| `customer_id` | `ForeignKey("customers.id")`, nullable, indexed | relationship `customer: Mapped[Customer \| None]` |
| `card_id` | `String(64)`, unique, indexed | the card platform's stable id |
| `pan_alias` | `String(128)`, nullable | refreshable stand-in for the card number |
| `last4` | `String(4)` | |
| `bin` | `String(8)`, nullable | first 6 to 8 digits |
| `exp_month` | `SmallInteger` | 1 to 12 |
| `exp_year` | `SmallInteger` | four digits |
| `brand` | `String(32)`, nullable | such as `visa` |
| `card_type` | `String(16)`, nullable | `credit`, `debit` or `prepaid` |

`__repr__` shows only `card_id` and the last four: `<PaymentCard card_123 ****4242>`.

## `subscription.py`: `Subscription(TimestampMixin, Base)`, table `subscriptions`

A recurring order billed to one saved card.

| Column | Type | Notes |
| --- | --- | --- |
| `id` | int PK | |
| `customer_id` | `ForeignKey("customers.id")`, indexed | relationship `customer` |
| `payment_method_id` | `ForeignKey("payment_methods.id")`, indexed | relationship `payment_method: Mapped[PaymentCard]` |
| `sku` | `String(64)` | product being billed |
| `amount_cents` | int | price per period, minor units |
| `currency` | `String(3)` | ISO 4217 |
| `interval` | `String(16)`, default `"month"` | `week`, `month` or `year` |
| `status` | `String(16)`, default `"active"`, indexed | `active`, `paused`, `cancelled`, `past_due` (a hard decline) |
| `next_billing_date` | `Date` | day of the next renewal |

`__repr__`: `<Subscription 3 pizza-box active>`. The docstring's `status` line mentions
`past_due`.

## `charge.py`: `Charge(Base)`, table `charges`

One charge attempt for a billing period. The unique `idempotency_key`
(`sub_{subscription_id}:{YYYY-MM}`) is what stops a period from being charged twice, as a
database guarantee and not just a code convention. Only the *kind* of credential is recorded.

| Column | Type | Notes |
| --- | --- | --- |
| `id` | int PK | |
| `subscription_id` | `ForeignKey("subscriptions.id")`, indexed | relationship `subscription` |
| `idempotency_key` | `String(128)`, **unique**, indexed | |
| `amount_cents` | int | |
| `currency` | `String(3)` | |
| `status` | `String(16)`, default `"pending"`, indexed | `pending`, `succeeded`, `declined`, `failed` |
| `psp` | `String(16)`, nullable | which PSP handled it, such as `A` |
| `credential_type` | `String(16)`, nullable | `network_token` or `pan_alias` |
| `decline_code` | `String(32)`, nullable | |
| `latency_ms` | int, nullable | PSP round trip |
| `attempt` | int, default 1 | attempt number for this period |
| `created_at` | `DateTime(timezone=True)`, `server_default=func.now()` | |

`__repr__`: `<Charge sub_3:2026-12 succeeded>`.

## `webhook_event.py`: `WebhookEvent(Base)`, table `webhook_events`

A webhook received from the card platform. The unique `event_id` makes the receiver idempotent.

| Column | Type | Notes |
| --- | --- | --- |
| `id` | int PK | |
| `event_id` | `String(128)`, **unique**, indexed | the sender's event id |
| `event_type` | `String(64)`, indexed | such as `card.closed` |
| `card_id` | `String(64)`, nullable, indexed | the card the event is about |
| `payload` | `JSON`, default `dict` | raw body. Ids and statuses only, never card numbers |
| `received_at` | `DateTime(timezone=True)`, `server_default=func.now()` | |
| `processed_at` | `DateTime(timezone=True)`, nullable | `None` while waiting |

`__repr__`: `<WebhookEvent evt_1 card.closed>`.

## Test support

* `tests/conftest.py`: an **autouse** fixture that imports the models package, runs
  `Base.metadata.create_all(engine)`, yields, then `db_session.remove()` and
  `Base.metadata.drop_all(engine)`.
* `tests/factories/`: one `factory_boy` `SQLAlchemyModelFactory` per model, re-exported from
  `__init__.py` with `__all__`. `Meta.sqlalchemy_session = db_session` and
  `sqlalchemy_session_persistence = "flush"`. Use `Sequence` for unique values
  (`customer{n}@example.com`, `card_{n}`, `tok_alias_{n:08d}`) and `Faker` for names.
  `SubscriptionFactory` uses `SubFactory` for the customer and card, `amount_cents=1999`,
  `currency="USD"`, `interval="month"`, `status="active"`. `PaymentCardFactory` makes a fake
  test-only alias, `last4="4242"`, `bin="424242"`, `exp_year` in the future. **No real card
  number anywhere.**

## Tests (`tests/models/`, `unittest.TestCase`, one file per model)

* Each model: create through the factory, `flush`, read back; check defaults (`status`, `interval`,
  `attempt`, `created_at` filled).
* **Uniqueness** (`assertRaises(IntegrityError)` inside `begin_nested()`): `Customer.email`,
  `PaymentCard.card_id`, `Charge.idempotency_key`, `WebhookEvent.event_id`.
* **No sensitive columns**: for `PaymentCard` and `Charge`, loop with `subTest` over
  `("pan", "number", "card_number", "cvc", "cvv", "cryptogram", "network_token")` and assert none
  is a column name.
* `__repr__` of each model: contains the identifiers named above and, for `PaymentCard`, **not**
  anything but `card_id` and `****` plus the last four; for `Customer`, not the email.
* `TimestampMixin`: `updated_at` changes after an update (give the clock a moment or compare
  `>=`).
* Relationships: `subscription.payment_method`, `charge.subscription`.
* A model-import test: importing the models package registers all five tables (`customers`,
  `payment_methods`, `subscriptions`, `charges`, `webhook_events`) on `Base.metadata`.
