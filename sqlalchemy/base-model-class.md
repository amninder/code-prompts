# Creating the `Model` base class

Create the declarative base class that every model inherits from. It depends only on SQLAlchemy, so it works with any framework (web frameworks, CLIs, background workers) or none. It uses SQLAlchemy 2.0 `DeclarativeBase` only (no `DeclarativeMeta`, no metaclass mixins). Adapt `myapp` to the project's package name.

The base class provides:

1. **Automatic `__tablename__`**: the `CamelCase` class name becomes `snake_case`, unless the model sets one.
2. **Inheritance-aware tables**: single-table inheritance (no primary key in the subclass) reuses the parent table, and joined-table inheritance (a primary key in the subclass) creates a new table.
3. **Per-bind metadata**: a model with `__bind_key__ = "audit"` is registered on its own `MetaData`, so tables for several databases stay apart.
4. **A safe `__repr__`**: shows the primary key, or `transient` / `pending` for objects that have none yet.
5. **A thread-local session**: `db_session` is a `scoped_session`, so each thread gets its own `Session` and threads never share one. It is defined in `base.py`.
6. **Bind-key routing**: the `Session` subclass picks the engine from the `bind_key` of the table being queried, so models with `__bind_key__ = "audit"` use the `audit` engine and everything else uses the default engine.

Do not add a `Model.query` class property. It uses the legacy query interface. Use `db_session.execute(select(...))`.

## Files

```text
myapp/models/config/
  __init__.py     # re-exports Base, Model, db_session, configure_engines, ...
  metadata.py     # naming convention and one MetaData per bind key
  model.py        # Model, NameMixin, BindMixin, should_set_tablename, camel_to_snake_case
  base.py         # Base, the engines registry, Session and the thread-local db_session
```

If the project already has a `config/` package with `Base` (see "SQLAlchemy database config"), replace its `Base` with the one below and keep the engine and session code as it is.

## `metadata.py`

```python
"""One ``MetaData`` per bind key, all sharing a naming convention."""

import sqlalchemy as sa

NAMING_CONVENTION = {
    "ix": "ix_%(column_0_label)s",
    "uq": "uq_%(table_name)s_%(column_0_name)s",
    "ck": "ck_%(table_name)s_%(constraint_name)s",
    "fk": "fk_%(table_name)s_%(column_0_name)s_%(referred_table_name)s",
    "pk": "pk_%(table_name)s",
}

_metadata_by_bind_key: dict[str | None, sa.MetaData] = {}


def get_metadata(bind_key: str | None = None) -> sa.MetaData:
    """Return the ``MetaData`` for a bind key, creating it on first use.

    The bind key is stored in ``metadata.info["bind_key"]`` so a session or a
    migration tool can pick the right engine for a table.

    Args:
        bind_key: Name of the database. ``None`` is the default database.

    Returns:
        The shared ``MetaData`` object for that bind key.
    """
    if bind_key not in _metadata_by_bind_key:
        metadata = sa.MetaData(naming_convention=NAMING_CONVENTION)
        metadata.info["bind_key"] = bind_key
        _metadata_by_bind_key[bind_key] = metadata

    return _metadata_by_bind_key[bind_key]


def bind_keys() -> list[str | None]:
    """Return every bind key that has metadata, with the default (``None``) first."""
    get_metadata(None)
    return sorted(_metadata_by_bind_key, key=lambda key: (key is not None, key or ""))
```

## `model.py`

```python
"""Behaviour shared by every model: naming, bind keys and ``__repr__``."""

from __future__ import annotations

import re
import typing as t

import sqlalchemy as sa
import sqlalchemy.orm as sa_orm

from .metadata import get_metadata


class Model:
    """Mixin that gives every model a readable ``__repr__``."""

    def __repr__(self) -> str:
        """Return ``<ClassName pk>``, or mark the object as transient or pending."""
        state = sa.inspect(self)
        assert state is not None

        if state.transient:
            pk = f"(transient {id(self)})"
        elif state.pending:
            pk = f"(pending {id(self)})"
        else:
            pk = ", ".join(map(str, state.identity))

        return f"<{type(self).__name__} {pk}>"


class BindMixin:
    """Set a model's ``metadata`` from its ``__bind_key__``.

    A model without ``__bind_key__`` keeps the metadata of its parent. A model that
    sets ``metadata`` or ``__table__`` itself is left alone. The metadata is only set
    on the child when it differs from the parent's.
    """

    metadata: sa.MetaData

    @classmethod
    def __init_subclass__(cls: type[BindMixin], **kwargs: t.Any) -> None:
        if not ("metadata" in cls.__dict__ or "__table__" in cls.__dict__) and hasattr(
            cls, "__bind_key__"
        ):
            metadata = get_metadata(getattr(cls, "__bind_key__", None))

            if metadata is not getattr(cls, "metadata", None):
                cls.metadata = metadata

        super().__init_subclass__(**kwargs)


class NameMixin:
    """Set ``__tablename__`` from the class name, and detect table inheritance.

    A name is set for non-abstract models that do not define ``__tablename__``. A
    model with no primary key gets no table of its own (single-table inheritance).
    """

    metadata: sa.MetaData
    __tablename__: str
    __table__: sa.Table

    @classmethod
    def __init_subclass__(cls: type[NameMixin], **kwargs: t.Any) -> None:
        if should_set_tablename(cls):
            cls.__tablename__ = camel_to_snake_case(cls.__name__)

        super().__init_subclass__(**kwargs)

        # __table_cls__ has run. If it made no table, fall back to the parent table.
        if (
            "__tablename__" not in cls.__dict__
            and "__table__" in cls.__dict__
            and cls.__dict__["__table__"] is None
        ):
            del cls.__table__

    @classmethod
    def __table_cls__(cls, *args: t.Any, **kwargs: t.Any) -> sa.Table | None:
        """Choose the table a model uses. SQLAlchemy calls this during mapper setup.

        Returns ``None`` when the model has no primary key and a parent defines a
        table, which means single-table inheritance.
        """
        schema = kwargs.get("schema")
        key = args[0] if schema is None else f"{schema}.{args[0]}"

        # A table with this name already exists, such as a reflected one: use it.
        if key in cls.metadata.tables:
            return sa.Table(*args, **kwargs)

        # A primary key means a real table, such as joined-table inheritance.
        for arg in args:
            if (isinstance(arg, sa.Column) and arg.primary_key) or isinstance(
                arg, sa.PrimaryKeyConstraint
            ):
                return sa.Table(*args, **kwargs)

        # No parent has a table: build one without a primary key, so SQLAlchemy
        # raises its normal "no primary key" error.
        for base in cls.__mro__[1:-1]:
            if "__table__" in base.__dict__:
                break
        else:
            return sa.Table(*args, **kwargs)

        # Single-table inheritance: use the parent table. __init_subclass__ then
        # deletes the empty __table__.
        if "__tablename__" in cls.__dict__:
            del cls.__tablename__

        return None


def should_set_tablename(cls: type) -> bool:
    """Decide whether ``__tablename__`` should be generated for a model.

    - Abstract models, and ``Base`` itself, never get one.
    - A ``declared_attr`` ``__tablename__`` is used as it is.
    - A name set on the class itself, or on an abstract class or mixin, is kept for
      the class itself and ignored for its subclasses, which get a generated name.
    - Otherwise a name is generated.

    ``__table_cls__`` later removes the name again when the model turns out to use
    single-table inheritance.
    """
    if (
        cls.__dict__.get("__abstract__", False)
        or not issubclass(cls, sa_orm.DeclarativeBase)
        or any(base is sa_orm.DeclarativeBase for base in cls.__bases__)
    ):
        return False

    for base in cls.__mro__:
        if "__tablename__" not in base.__dict__:
            continue

        if isinstance(base.__dict__["__tablename__"], sa_orm.declared_attr):
            return False

        return not (
            base is cls
            or base.__dict__.get("__abstract__", False)
            or not issubclass(base, sa_orm.DeclarativeBase)
        )

    return True


def camel_to_snake_case(name: str) -> str:
    """Convert a ``CamelCase`` name to ``snake_case``."""
    name = re.sub(r"((?<=[a-z0-9])[A-Z]|(?!^)[A-Z](?=[a-z]))", r"_\1", name)
    return name.lower().lstrip("_")
```

## `base.py`

`base.py` defines the declarative `Base`, the engine registry, the `Session` subclass and the one thread-local `db_session` that the whole application uses.

```python
"""The declarative base class, the engines and the thread-local session."""

from __future__ import annotations

import typing as t
from collections.abc import Mapping

import sqlalchemy as sa
import sqlalchemy.exc as sa_exc
import sqlalchemy.orm as sa_orm

from .metadata import get_metadata
from .model import BindMixin, Model, NameMixin


class Base(BindMixin, NameMixin, Model, sa_orm.DeclarativeBase):
    """Parent of every model. Defines the default ``metadata``."""

    metadata = get_metadata(None)


# One engine per bind key. ``None`` is the default database.
engines: dict[str | None, sa.engine.Engine] = {}


def configure_engines(urls: Mapping[str | None, str], **engine_options: t.Any) -> None:
    """Create one engine per bind key and store them in ``engines``.

    Call this once at start-up, before the first query. Engines that were created
    earlier are disposed and replaced.

    Args:
        urls: Database URL for each bind key, such as ``{None: "...", "audit": "..."}``.
        **engine_options: Passed to ``sqlalchemy.create_engine`` for every engine.
    """
    for engine in engines.values():
        engine.dispose()

    engines.clear()

    for key, url in urls.items():
        engines[key] = sa.create_engine(url, **engine_options)


class Session(sa_orm.Session):
    """A ``Session`` that picks its engine from the bind key of the table queried.

    The bind key comes from ``table.metadata.info["bind_key"]``, which
    ``get_metadata`` sets. With no bind key, the default engine (``None``) is used.
    """

    def get_bind(
        self,
        mapper: t.Any | None = None,
        clause: t.Any | None = None,
        bind: sa.engine.Engine | sa.engine.Connection | None = None,
        **kwargs: t.Any,
    ) -> sa.engine.Engine | sa.engine.Connection:
        """Return the engine for the model or table being queried.

        Args:
            mapper: A mapped class or mapper.
            clause: A table or a statement that has one.
            bind: An engine or connection that was given explicitly. It wins.

        Raises:
            sqlalchemy.exc.UnboundExecutionError: The table's bind key has no engine.
        """
        if bind is not None:
            return bind

        if mapper is not None:
            try:
                mapper = sa.inspect(mapper)
            except sa_exc.NoInspectionAvailable as error:
                if isinstance(mapper, type):
                    raise sa_orm.exc.UnmappedClassError(mapper) from error

                raise

            # local_table, not persist_selectable, so joined inheritance finds the
            # child table's own metadata.
            engine = _clause_to_engine(mapper.local_table)

            if engine is not None:
                return engine

        if clause is not None:
            engine = _clause_to_engine(clause)

            if engine is not None:
                return engine

        if None in engines:
            return engines[None]

        return super().get_bind(mapper=mapper, clause=clause, bind=bind, **kwargs)


def _clause_to_engine(clause: sa.ClauseElement | None) -> sa.engine.Engine | None:
    """Return the engine for a table's bind key, or ``None`` if it has no bind key."""
    table = None

    if isinstance(clause, sa.Table):
        table = clause
    elif isinstance(clause, sa.UpdateBase) and isinstance(clause.table, sa.Table):
        table = clause.table

    if table is not None and "bind_key" in table.metadata.info:
        key = table.metadata.info["bind_key"]

        if key not in engines:
            raise sa_exc.UnboundExecutionError(
                f"Bind key {key!r} has no engine. Call configure_engines() first."
            )

        return engines[key]

    return None


# Thread-local: with no ``scopefunc``, ``scoped_session`` keeps one Session per thread
# in a ``threading.local``. Calling ``db_session()`` twice in one thread returns the
# same Session, and a second thread gets its own.
db_session: sa_orm.scoped_session[Session] = sa_orm.scoped_session(
    sa_orm.sessionmaker(class_=Session)
)
```

- The order of the bases of `Base` matters: `BindMixin` and `NameMixin` must come before `DeclarativeBase` so their `__init_subclass__` runs first.
- `db_session` is the only session object. Import it from `myapp.models.config`. Do not create other `Session` or `sessionmaker` objects in application code. Do not pass `scopefunc`, which would replace the thread-local scope.
- The session is not shared between threads. Never hand a `Session` or a loaded model object to another thread. Pass ids and load them again in the other thread.
- Call `db_session.remove()` when a unit of work ends (end of a request, a job or a thread's work). It closes the thread's session and drops it from the registry, so the next use starts clean and connections go back to the pool.
- Use it directly: `db_session.add(obj)`, `db_session.commit()`, `db_session.execute(select(Customer))`. The proxy forwards to the current thread's session.
- Tests call `configure_engines({None: "sqlite://"})`, `Base.metadata.create_all(engines[None])` and `db_session.remove()` in `setUp` and `tearDown`. For an in-memory SQLite database that several threads must see, pass `poolclass=StaticPool` and `connect_args={"check_same_thread": False}`.

`__init__.py` re-exports `Base`, `Model`, `Session`, `db_session`, `engines`, `configure_engines`, `get_metadata` and `bind_keys`. Existing code that imports `Base` from `.config` keeps working.

## Using it

```python
class Customer(Base):               # table "customer"
    id: Mapped[int] = mapped_column(primary_key=True)


class AuditEntry(Base):             # table "audit_entry", on the "audit" metadata
    __bind_key__ = "audit"
    id: Mapped[int] = mapped_column(primary_key=True)


class TimestampedBase(Base):        # abstract: no table
    __abstract__ = True


class Employee(Base):               # single-table parent
    id: Mapped[int] = mapped_column(primary_key=True)
    type: Mapped[str]
    __mapper_args__ = {"polymorphic_on": "type", "polymorphic_identity": "employee"}


class Manager(Employee):            # no primary key: shares the "employee" table
    __mapper_args__ = {"polymorphic_identity": "manager"}
```

- A model may still set `__tablename__` itself, for example the plural names in "Defining SQLAlchemy models". The generated name is only a default. If the project prefers plural names, set `__tablename__` on every model and keep the generated name as the fallback.
- A model may set `metadata` or `__table__` directly to opt out of `__bind_key__`.
- Create tables per database by looping over `bind_keys()` and calling `get_metadata(key).create_all(engines[key])`. Migrations do the same with one `target_metadata` per bind key.

## Tests

Put them in `tests/models/test_base_model.py`, using the project's unittest layout. Define throwaway models inside the tests on a fresh `Base` subclass chain, and use unique class names so the shared metadata does not collide.

- `camel_to_snake_case`: `"CamelCase"` -> `"camel_case"`, `"HTTPServer"` -> `"http_server"`, `"User2FA"` -> `"user2_fa"`, `"_Private"` -> `"private"`.
- A model without `__tablename__` gets the snake_case name.
- A model with its own `__tablename__` keeps it.
- An `__abstract__` model gets no table, and its subclass gets one.
- A `declared_attr` `__tablename__` is respected.
- Joined-table inheritance: a subclass with its own primary key column gets its own table.
- Single-table inheritance: a subclass with no primary key uses the parent table and has no `__tablename__` of its own.
- `__bind_key__` puts the table on `get_metadata("audit")`, not on `Base.metadata`. A model without it stays on the default metadata, and a subclass of an `audit` model stays on `audit`.
- A model that sets `metadata` directly ignores `__bind_key__`.
- Constraint names follow `NAMING_CONVENTION`, for example `uq_customer_email`.
- `__repr__`: `<Customer (transient 1234)>` before `add`, `(pending ...)` after `add` and before `flush`, and `<Customer 1>` after `flush`. A composite key prints as `<Link 1, 2>`.
- `bind_keys()` returns `None` first, then the other keys in sorted order.
- `Session.get_bind`: a query on a default model uses `engines[None]`, a query on an `audit` model uses `engines["audit"]`, an explicit `bind=` wins, and a bind key with no engine raises `UnboundExecutionError`. A joined-inheritance child of an `audit` model also uses `engines["audit"]`.
- `db_session()` returns the same `Session` when called twice in one thread, and a different one in another thread. Start two `threading.Thread`s that each store `db_session()` and compare them.
- Objects added in one thread are not visible as pending in another thread's session.
- After `db_session.remove()`, `db_session()` returns a new `Session`.
- `configure_engines` called twice replaces the engines and disposes the old ones.
