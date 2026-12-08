# Feature Flag Engine — Demo

A feature flag SDK, rebuilt from scratch with synthetic data. Code declares
flags with types; the store controls their state and rules; the server
evaluates and the client gets an evaluated snapshot. It never throws — a
missing flag or a stale cache falls back to the code default.

This is a personal demo project. It captures the pattern — typed registry,
rule evaluation, percentage rollout, audit log — without any client code,
client data, or proprietary material.

## The problem

Shipping a feature to everyone at once is a bet. Shipping it behind a flag
is a dial: roll it out to 10% of users, to one team, inside a time window,
and roll it back in seconds if it breaks. The flag system has to be boring
and safe, because it runs on every request: it must never throw, never
leak rules to the client, and never lose the record of who changed what.

## How it works

```
Code declares flags (typed registry):
  'checkout.new-flow'  boolean, default False
  'pricing.variant'    variant control/a/b, default 'control'
  'search.config'      JSON, default {max_results: 20}

Store controls state and rules (per flag):
  - attribute rules  (e.g. plan == 'beta')
  - time windows     (UTC only, e.g. launch week)
  - percentage rollout (stable hash of targeting key + flag)
  - rule priority    (first matching rule wins)

Evaluation (server-side):
  context = {targeting_key, attributes}
  -> first matching rule decides, else the default
  -> result includes {value, reason, rule_id} so anyone can answer
     "why did this user get true?"
  -> missing key -> default + warn; stale cache -> default; never throw
```

- **Code declares, store controls.** Typed keys in code, runtime control
  without a redeploy. Boot sync is additive-only: missing declared flags
  are upserted, never deleted or overwritten.
- **Rules never leave the server.** The client gets an evaluated snapshot,
  not the rules.
- **Audit log.** Every mutation is recorded: who changed what, when.
- **Cache with TTL poll.** Evaluations read an in-memory cache refreshed
  every 15 seconds; a stale cache serves the default, not an error.

## Worked example: rollout buckets

A percentage rollout puts each user in a stable bucket, 0–99, computed
from `sha256(targeting_key + ":" + flag_key)`. The rule matches when the
bucket is below the rollout percent — so the same user always gets the
same answer, and raising the percent only adds users, never removes one.

Setup — a 50% rollout of the new checkout flow:

```python
from src.flags import FlagDef, Rule, MemoryStore, Client

registry = {'checkout.new-flow': FlagDef(key='checkout.new-flow',
                                         kind='boolean', default=False)}
store = MemoryStore()
store.set_rules('checkout.new-flow',
    [Rule(rule_id='rollout-50', value=True, rollout_percent=50)],
    actor='release-manager')
client = Client(registry, store)
```

Buckets for `checkout.new-flow` (from `src.flags.bucket`):

| user | bucket | 50% rollout | why |
| --- | --- | --- | --- |
| user-006 | 40 | **in** — `True` (`rule_match`, `rollout-50`) | 40 < 50 |
| user-008 | 41 | **in** — `True` | 41 < 50 |
| user-010 | 33 | **in** — `True` | 33 < 50 |
| user-001 | 85 | out — `False` (`default`) | 85 ≥ 50 |
| user-003 | 54 | out — `False` (`default`) | 54 ≥ 50, just over the line |

Across 20 users (`user-001` … `user-020`), 8 land in the rollout at 50%
(user-006, user-008, user-010, user-014, user-015, user-016, user-019,
user-020) and 12 stay on the default — close to half, as expected from a
hash, not exact, because buckets are pseudo-random.

Three properties worth knowing:

- **Stable.** Evaluating the same user twice returns the same value —
  there is no randomness anywhere in the path, only the hash.
- **Per flag.** A bucket belongs to one (user, flag) pair: user-006 is
  bucket 40 for `checkout.new-flow` but bucket 53 for
  `pricing.variant`, so the same user can be in one rollout and out of
  another.
- **Monotonic.** Raising the rollout from 50% to 75% keeps the 8 users
  already in and adds the 5 whose buckets fall in 50–74 (user-003 at 54,
  user-004 at 64, user-007 at 73, user-011 at 72, user-012 at 69) — 13
  in total. Nobody who had the new flow loses it when you widen the
  rollout.

## Run it

```bash
python -m src.run_demo
```

Pure standard library, no dependencies. It defines three flags, evaluates
them for several users, and shows the audit log and the fallbacks.

Run the checks:

```bash
python -m unittest discover -s tests -v
```

## What this proves

- **Stable rollout.** The same user always lands in the same bucket —
  the hash is over targeting key + flag name, not random.
- **Priority works.** The first matching rule wins; a beta-user rule beats
  a 50% rollout rule for the same flag.
- **Time windows are UTC-only.** No timezone math in the evaluator.
- **Never throws.** A missing flag returns the default with a warning;
  a broken rule is skipped, not fatal.
- **Audit trail.** Every flag change is logged with who and when.

## Layout

- `src/flags.py` — registry, store, evaluation engine, client, audit log.
- `src/run_demo.py` — the demo walkthrough.
- `docs/design.md` — the full design: decisions, evaluation, stores,
  packaging.
- `tests/` — checks for rollout stability, priority, windows, fallbacks,
  and audit.

## What production adds

Drizzle/Postgres and Redis stores, a React provider with hooks, a Next.js
snapshot endpoint, and an admin API for flag CRUD. None of those are
claimed here — the demo is the evaluation engine and the safety rules,
local only.
