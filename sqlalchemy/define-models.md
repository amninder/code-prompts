# Defining SQLAlchemy models

Define models with the SQLAlchemy 2.0 typed style: `Mapped[...]` annotations plus `mapped_column(...)`. Never use the legacy `Column(...)` style. Adapt `myapp` to the project's package name.

## Package layout

```text
myapp/models/
  __init__.py        # imports every model and lists it in __all__
  config/            # Base, engine and session (see "SQLAlchemy database config")
  mixins.py          # shared column mixins, such as TimestampMixin
  customer.py        # one model per file, named after the model
  subscription.py
  vault/             # a subpackage groups related models; it has its own __init__.py
    __init__.py
    record.py
```

- One model class per file. The file name is the snake_case model name.
- `models/__init__.py` imports every model and lists it in `__all__`. This is what registers all tables on `Base.metadata`, so tests and migrations must import `myapp.models`.
- Models import `Base` from `.config` (or `..config` inside a subpackage).
- Module docstring: `"""The ``Customer`` model."""`.

## Timestamp mixin (`mixins.py`)

```python
"""Column mixins shared by several models."""

from datetime import datetime

from sqlalchemy import DateTime, func
from sqlalchemy.orm import Mapped, mapped_column


class TimestampMixin:
    """Adds ``created_at`` and ``updated_at`` columns that the database fills in.

    Attributes:
        created_at: When the row was created.
        updated_at: When the row was last changed.
    """

    created_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), server_default=func.now())
    updated_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True), server_default=func.now(), onupdate=func.now()
    )
```

## A model

```python
"""The ``Customer`` model."""

from sqlalchemy import String
from sqlalchemy.orm import Mapped, mapped_column

from .config import Base
from .mixins import TimestampMixin


class Customer(TimestampMixin, Base):
    """A customer.

    Attributes:
        id: Database primary key.
        email: Contact email. Unique.
        name: Display name.

    Also has ``created_at`` and ``updated_at`` from
    :class:`~myapp.models.mixins.TimestampMixin`.
    """

    __tablename__ = "customers"

    id: Mapped[int] = mapped_column(primary_key=True)
    email: Mapped[str] = mapped_column(String(255), unique=True, index=True)
    name: Mapped[str] = mapped_column(String(255))

    def __repr__(self) -> str:
        """Return a short representation that shows only the id."""
        return f"<Customer {self.id}>"
```

## Rules

- Mixins go first in the base list: `class Customer(TimestampMixin, Base)`.
- `__tablename__` is the plural snake_case name, such as `customers`.
- `id: Mapped[int] = mapped_column(primary_key=True)` is the default primary key. Use a natural key, such as a random string alias, only when the design needs it.
- Nullability comes from the annotation. `Mapped[str]` is NOT NULL, and `Mapped[str | None]` is nullable. Do not pass `nullable=` unless it must override this.
- Always give strings an explicit length: `String(255)`. Keep the length in a named constant when several models share it, such as `MAX_TENANT_ID_LENGTH` in a `constants/` module.
- Plain `Mapped[int]`, `Mapped[bool]` and `Mapped[datetime]` need no `mapped_column` unless you add options.
- Column types:
  - `DateTime(timezone=True)` for timestamps, filled with `server_default=func.now()`.
  - `Date` for calendar dates.
  - `SmallInteger` for small numbers such as a month.
  - `LargeBinary` for bytes.
  - `JSON` for structured payloads, typed as `Mapped[dict[str, Any]]`.
- Money is stored as an integer in minor units (`amount_cents`) plus a 3-letter currency. Never use floats for money.
- Status and type columns are short strings with `default="..."` and `index=True`. Use an `Enum` class in `constants/` for the allowed values and store `.value`, and list the allowed values in the docstring.
- Add `index=True` to foreign keys and to columns used in filters. Add `unique=True` on columns that must be unique, such as an email or an idempotency key.
- Foreign keys: `Mapped[int] = mapped_column(ForeignKey("customers.id"), index=True)`. For an optional parent, use `Mapped[int | None]`.
- Relationships are declared next to the foreign key: `customer: Mapped[Customer] = relationship()`, and `Mapped[Customer | None]` when optional. Import the related model class directly and avoid string references.
- Composite constraints and indexes go in `__table_args__`, and each is given a name:

```python
__table_args__ = (
    UniqueConstraint("tenant_id", "fingerprint", name="uq_vault_records_tenant_fingerprint"),
    Index("ix_vault_records_tenant_key_version", "tenant_id", "key_version"),
)
```

- Tables that only record events have `created_at` and no `updated_at`. Do not use `TimestampMixin` for them. Declare `created_at` directly.
- Every model has a `__repr__` that returns a short, safe string. It shows ids, keys and statuses only, never sensitive or personal data.
- Every model has a Google-style class docstring with an `Attributes:` section that lists every column and relationship. Add a `Also has ...` line when columns come from a mixin.

## Append-only tables

For an audit log, refuse changes at the ORM level with event listeners, and define a small exception for it:

```python
from sqlalchemy import event


class AppendOnlyError(Exception):
    """Raised when code tries to change or delete an audit entry."""


@event.listens_for(AuditEntry, "before_update")
@event.listens_for(AuditEntry, "before_delete")
def _refuse_change(mapper, connection, target) -> None:
    """Stop an audit entry from being updated or deleted through the ORM.

    Args:
        mapper: The mapper for ``AuditEntry`` (unused).
        connection: The database connection (unused).
        target: The entry being changed.

    Raises:
        AppendOnlyError: Always.
    """
    raise AppendOnlyError("audit entries are append-only")
```

## Sensitive data

- Do not add columns for data the system must not hold, such as raw card numbers, passwords or secrets. Store a reference, hash, alias or ciphertext instead.
- Add a cross-table test that walks `Base.metadata.sorted_tables` and fails if any column name is on a forbidden list:

```python
FORBIDDEN = {"password", "card_number", "cvc", "secret"}


class NoSensitiveColumnsTests(unittest.TestCase):
    """No table has a column that could hold sensitive data."""

    def test_no_forbidden_columns(self):
        """Every table is free of forbidden column names."""
        for table in Base.metadata.sorted_tables:
            with self.subTest(table=table.name):
                self.assertEqual({c.name for c in table.columns} & FORBIDDEN, set())
```

## Pydantic schemas next to the models

- Put API schemas in `myapp/schemas/`, one file per model. They are separate from the ORM models.
- A shared parent enables building schemas from ORM objects:

```python
class BaseSchema(BaseModel):
    """Parent of every Pydantic schema."""

    model_config = ConfigDict(from_attributes=True)
```

- `XCreate` holds the input fields, with `extra="forbid"` and `Field(...)` constraints. `XRead(XCreate)` adds `id` and the timestamps. Convert with `XRead.model_validate(obj)`.

## Tests for models

- Test each model in `tests/models/test_<model>.py`. Create rows with factories (see "Using factory_boy").
- Check that a created row can be read back.
- Check each unique constraint: creating a duplicate must raise `sqlalchemy.exc.IntegrityError`.
- Check defaults, such as the initial `status`.
- Check the model's append-only or other special behaviour.
