# Prompt: the Pydantic schemas for billing

Read `README.md` in this prompt set first, and build the models from `model.md` before this. The
schemas describe what the API accepts and returns for those models.

Create Pydantic v2 schemas in `<pkg>/schemas/`, one file per model, plus `base.py` and an
`__init__.py`. If the project already has some, reuse them.

## The core rule

**Schemas that accept input use `extra="forbid"`.** Then a request that carries a `card_number`,
`cvc`, `pan` or any other field nobody planned for **fails validation** instead of being quietly
ignored. This is a security feature: the API refuses card numbers by construction. Every input
schema states this in its docstring.

## `base.py`: `BaseSchema`

```python
class BaseSchema(BaseModel):
    model_config = ConfigDict(from_attributes=True)
```

`from_attributes=True` (the Pydantic v2 name for `orm_mode`) lets `Schema.model_validate(orm_obj)`
build a schema from a SQLAlchemy object. Every schema inherits from it.

## Pattern for every model

Each model gets a `<Model>Create` (input) and a `<Model>Read(<Model>Create)` (output) that adds the
database-filled fields (`id`, timestamps). Both set
`model_config = ConfigDict(from_attributes=True, extra="forbid")`; `Read` inherits it. Every field
is documented under `Attributes:`.

## `customer.py`

* `CustomerCreate`: `email: str` (a valid email; use `pydantic.EmailStr` if `email-validator` is
  installed, else a simple pattern), `name: str = Field(min_length=1, max_length=255)`.
* `CustomerRead(CustomerCreate)`: adds `id`, `created_at`, `updated_at`.

## `payment_card.py`

* `PaymentCardCreate`, the input after the browser's secure card form:
  * `customer_id: int | None = None`
  * `card_id: str = Field(min_length=1, max_length=64)`
  * `pan_alias: str | None = Field(default=None, max_length=128)`
  * `last4: str = Field(pattern=r"^\d{4}$")`
  * `bin: str | None = Field(default=None, pattern=r"^\d{6,8}$")`
  * `exp_month: int = Field(ge=1, le=12)`
  * `exp_year: int = Field(ge=2000, le=2100)`
  * `brand: str | None = Field(default=None, max_length=32)`
  * `card_type: str | None = Field(default=None, max_length=16)`
* `PaymentCardRead(PaymentCardCreate)`: adds `id`, `created_at`, `updated_at`.

There is no field for a number or a CVC, so sending one is a validation error.

## `subscription.py`

* `SubscriptionStatus = Literal["active", "paused", "cancelled", "past_due"]`, with a docstring
  (a string literal under it). `past_due` is what a hard decline sets.
* `SubscriptionCreate`: `customer_id: int`, `payment_method_id: int`,
  `sku: str = Field(min_length=1, max_length=64)`, `amount_cents: int = Field(gt=0)`,
  `currency: str = Field(pattern=r"^[A-Z]{3}$")`, `interval: str = Field(default="month",
  max_length=16)`, `status: SubscriptionStatus = "active"`, `next_billing_date: date`.
* `SubscriptionRead(SubscriptionCreate)`: adds `id`, `created_at`, `updated_at`.

## `charge.py`

* `ChargeStatus = Literal["pending", "succeeded", "declined", "failed"]` and
  `CredentialType = Literal["network_token", "pan_alias"]`, each with a docstring. (They mirror the
  enums in the constants module. If a name clashes on import, import the constants one under an
  alias.) The docstring on `CredentialType` says the credential itself is never stored.
* `ChargeCreate`: `subscription_id: int`,
  `idempotency_key: str = Field(min_length=1, max_length=128)`,
  `amount_cents: int = Field(gt=0)`, `currency: str = Field(pattern=r"^[A-Z]{3}$")`,
  `status: ChargeStatus = "pending"`, `psp: str | None = Field(default=None, max_length=16)`,
  `credential_type: CredentialType | None = None`,
  `decline_code: str | None = Field(default=None, max_length=32)`,
  `latency_ms: int | None = Field(default=None, ge=0)`,
  `attempt: int = Field(default=1, ge=1)`. The docstring gives the key format
  `sub_{subscription_id}:{YYYY-MM}`.
* `ChargeRead(ChargeCreate)`: adds `id` and `created_at`.

## `webhook_event.py`

* `WebhookEventCreate`: `event_id: str = Field(min_length=1, max_length=128)`,
  `event_type: str = Field(min_length=1, max_length=64)`,
  `card_id: str | None = Field(default=None, max_length=64)`,
  `payload: dict[str, Any] = Field(default_factory=dict)`. The docstring says events carry ids and
  statuses, never card numbers.
* `WebhookEventRead(WebhookEventCreate)`: adds `id`, `received_at`,
  `processed_at: datetime | None = None`.

## `__init__.py`

Re-export every schema and list them in `__all__`.

## Tests (`tests/schemas/`, `unittest.TestCase`, one file per schema module)

* **Round trip from the ORM**: build each model with its factory, `flush`, then
  `XRead.model_validate(obj)` and compare the fields (`assertEqual`).
* **Extra fields are refused**: for each `*Create`, loop with `subTest` over
  `("card_number", "pan", "cvc", "cvv", "password", "surprise")`, add it to a valid payload and
  `assertRaises(ValidationError)`. Assert the error text does **not** repeat the value that was
  sent (use a well-known test number such as `4111111111111111` as the value).
* **Boundaries** (`subTest` tables): `exp_month` 0 / 1 / 12 / 13; `exp_year` 1999 / 2000 / 2100 /
  2101; `last4` `"123"`, `"12345"`, `"12a4"`; `bin` of 5, 6, 8 and 9 digits; `currency` `"usd"`,
  `"US"`, `"USD"`; `amount_cents` 0, -1, 1; `attempt` 0 and 1; `latency_ms` -1 and 0;
  `idempotency_key` empty and 129 characters; `status` outside the `Literal`.
* **Defaults**: `SubscriptionCreate` gives `interval="month"` and `status="active"`;
  `ChargeCreate` gives `status="pending"` and `attempt=1`; `WebhookEventCreate.payload` is a fresh
  dict each time (two instances do not share one).
* `SubscriptionStatus` accepts `past_due`.
* `Read` schemas require the database-filled fields: a missing `id` fails.
