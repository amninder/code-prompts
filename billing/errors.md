# Prompt: `<pkg>/billing/errors.py`

Read `README.md` in this prompt set first.

Create `<pkg>/billing/errors.py`: the exceptions the billing code raises **on purpose**. No
imports. Module docstring: "Errors raised by the billing code." Every class has a docstring.

## Classes

```text
BillingError(Exception)          base class for everything below
├── PspTimeout                   the PSP did not answer in time. Unknown whether the card was charged.
├── PspUnavailable               the PSP could not be reached, or answered 5xx. May not have charged.
├── PspRejected                  the PSP refused the request itself (a 4xx that is not a decline).
│                                The message holds only the status code.
├── SoftDeclined                 a decline that may succeed on a later try
└── SignatureError               a webhook signature was missing, malformed, stale or wrong
```

* `SoftDeclined.__init__(self, result: object)` calls `super().__init__("soft decline")` and keeps
  the PSP's answer as `self.result`. It is typed `object` so this file does not import the charge
  service (that would be a circular import). The docstring says the value is a `PspResult`.
* `SignatureError.__init__(self, code: str)` calls `super().__init__(code)` and keeps
  `self.code`. The code is one of the fixed strings `missing`, `malformed`, `stale`, `mismatch`.
  Document them under `Attributes:`.

## Rules

* **Messages never repeat request data.** They are fixed words or a status code, because an
  exception message ends up in logs, and logs must never hold a card number or a CVC.
* The first three classes carry no extra state. `PspTimeout` and `PspUnavailable` are the two
  "unknown outcome" errors that the charge service retries with the same key. `PspRejected` is
  not retried.

## Tests (`tests/billing/test_errors.py`, `unittest.TestCase`)

* Every class is a subclass of `BillingError`, and `BillingError` is an `Exception`.
* `SoftDeclined(result).result is result` and `str(...) == "soft decline"`.
* `SignatureError("stale").code == "stale"` and `str(...) == "stale"`.
* Use `self.subTest` to loop over the three plain classes.
