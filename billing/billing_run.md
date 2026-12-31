# Prompt: `<pkg>/billing/billing_run.py`

Read `README.md` in this prompt set first. `charge_service.py` must already exist.

Create `<pkg>/billing/billing_run.py`: **the billing run. Find the subscriptions that are due and
charge each one once.** Several workers may run at the same time.

The module docstring explains:

* Each worker claims a batch with `SELECT ... FOR UPDATE SKIP LOCKED`. Rows another worker already
  holds are skipped, not waited for, so two workers never take the same subscription. The claim
  lasts until the batch is committed, and the rows are moved to the next period before that, so a
  committed row is no longer due.
* `SKIP LOCKED` is a PostgreSQL feature. SQLite ignores it, which is fine for one worker and
  useless for proving two workers cooperate, so that test needs a real PostgreSQL.
* If a worker dies mid-batch the transaction rolls back and the next run picks the rows up again.
  A card the PSP already charged is not charged twice, because the retry carries the same
  idempotency key and the PSP answers with its first result.

## Imports

`dataclasses.dataclass`, `datetime.date`, `sqlalchemy.select`, `sqlalchemy.orm.Session`,
constants `DEFAULT_BATCH_SIZE`, `ChargeStatus`, `SubscriptionStatus`, the `Subscription` model, and
`from .charge_service import ChargeResult, ChargeService`.

## `BillingSummary` (dataclass, all ints default 0)

`claimed`, `succeeded`, `declined`, `pending`, `failed`, `duplicates`, `recovered`. Document each
under `Attributes:`.

`add(result: ChargeResult) -> None`: `claimed += 1`; if `result.duplicate`, `duplicates += 1`;
then count by status: `SUCCEEDED` to `succeeded`, `DECLINED` to `declined`, `FAILED` to `failed`,
anything else (that is `PENDING`) to `pending`. A duplicate is counted both as a duplicate and by
its stored status.

## `select_due(session, today, limit=DEFAULT_BATCH_SIZE, after_id=0) -> list[Subscription]`

```python
select(Subscription)
  .where(status == ACTIVE, next_billing_date <= today, id > after_id)
  .order_by(Subscription.id)
  .limit(limit)
  .with_for_update(skip_locked=True)
```

Return `list(session.scalars(query))`. Only `active` subscriptions are due: paused, cancelled and
`past_due` ones are never selected. `after_id` is a **keyset cursor**: a worker walks forward
past rows it could not settle instead of being handed them again forever.

## `run_worker(session, service, today, batch_size=DEFAULT_BATCH_SIZE) -> BillingSummary`

1. `summary = BillingSummary()`.
2. `summary.recovered = len(service.recover_pending(session))`, then `session.commit()`. Charges
   left with an unknown outcome are settled before new work starts.
3. `last_id = 0`; loop `while batch := select_due(session, today, batch_size, last_id)`:
   `last_id = batch[-1].id`; for each subscription `summary.add(service.charge(session,
   subscription))`; then **`session.commit()`**, which also releases that batch's locks.
4. Final `session.commit()` and return the summary.

Each worker owns its **own** session. The run is a "no-op on re-run": the first run moves every
charged subscription's date forward, so a second run claims nothing.

## Tests (`tests/billing/test_billing_run.py`)

SQLite, mock PSP, fixed `today`:

* Five due, one future, one paused: `select_due` returns exactly the five, lowest id first.
* `limit` and `after_id` (`subTest`): batch sizes, the cursor skips earlier ids.
* `run_worker` with `batch_size=2` over five due: `claimed=5, succeeded=5`, five PSP charges,
  every `next_billing_date` moved on.
* **A second run claims 0** and makes no PSP call.
* A mix (script the mock: approve, soft decline until exhausted, hard decline, approve):
  the counts match, the hard decline's subscription is `past_due` and is not selected again.
* A pending charge from an earlier run is recovered first: `recovered == 1`.
* A subscription whose period was already charged is counted as a duplicate and does not reach the
  PSP.
* `BillingSummary.add` for each status (`subTest`).

PostgreSQL tests (`@pytest.mark.postgres`, shared `postgres:16-alpine` testcontainer started once
per session, skipped when Docker is not available; drive the sync service through
`AsyncSession.run_sync` or plain threads with one session each):

* While one session holds `select_due`'s rows, another session's `select_due` returns **other**
  rows (SKIP LOCKED).
* Two workers running concurrently over 30 due subscriptions charge each one **exactly once**:
  30 charge rows, 30 PSP charges, `claimed` adds up to 30.
* 20 concurrent identical `charge` calls for one subscription give one charge row.
