# Caller identity: caller.py

Create `caller.py` for a card vault service: a small immutable value object that says who is making a vault call. See `README.md` in this prompt set for shared conventions and the shared constants. Follow this project's conventions for layout, naming, docstrings and tests. Place it in the vault package, for example `vault/caller.py`.

## Dependency

`VaultRole` from the vault constants module (`README.md`, "Shared constants"): a `StrEnum` with `TENANT = "tenant"` and `PROXY = "proxy"`. Create the constants first if they don't exist.

## 1. The module

Module docstring: explain that a `Caller` carries a `VaultRole`, that the role decides what the call may do, and that callers are built by name (`Caller.proxy()`, `Caller.tenant("acme")`), never parsed from a string, so a typo cannot grant access.

```python
@dataclass(frozen=True)
class Caller:
    role: VaultRole
    identity: str
```

Attributes: `role` (what this caller may do) and `identity` (a name for the audit log, for example `gateway` or `acme`).

Members:

- `@classmethod tenant(cls, tenant_id: str) -> "Caller"`: the caller for a tenant's own code, which may not read card numbers. Returns `cls(VaultRole.TENANT, tenant_id)`.
- `@classmethod proxy(cls, identity: str = "gateway") -> "Caller"`: the trusted proxy, the only role that may detokenize. Returns `cls(VaultRole.PROXY, identity)`.
- `@property label -> str`: audit log text, `f"{self.role.value}:{self.identity}"`, for example `proxy:gateway`.

Requirements:

- Frozen dataclass, so a caller cannot be changed after it is built.
- No parsing helpers and no `from_string`. That is the point of the design.
- Google-style, Sphinx-friendly docstrings on the module, class, both classmethods and the property. Full type hints.

## 2. Tests

Write `unittest.TestCase` tests using assert methods:

- `Caller.tenant("acme")` has role `TENANT`, identity `"acme"`, and label `"tenant:acme"`.
- `Caller.proxy()` has role `PROXY`, identity `"gateway"`, and label `"proxy:gateway"`. `Caller.proxy("edge-2").label == "proxy:edge-2"`.
- Assigning to a field raises `dataclasses.FrozenInstanceError`.
- Two callers with the same role and identity are equal.

## Done when

- The module and tests exist and follow the project's lint and format config.
- The test suite passes, and you've run it to confirm.
- Summarize the files you created.
