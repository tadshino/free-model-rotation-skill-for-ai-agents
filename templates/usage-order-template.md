# Free Model Usage Order (template)

The single source of truth for which free model each job calls. Pin every
route explicitly — never use a gateway's "auto" mode for real work.

## Usage order

| Role / job | 1st choice | 2nd choice | 3rd choice | Notes |
|---|---|---|---|---|
| <research> | <provider/model> | <provider/model> | <provider/model> | |
| <writing / planning> | | | | |
| <verification> | | | | |
| <operations / cron> | | | | |
| <coding assistant> | | | | |

## Candidate pool (on the benchmark, not yet promoted)

| Model | Provider / route | Found via | Bench since | Status |
|---|---|---|---|---|
| | | | | |

## Weekly benchmark

- Fixed micro-tasks (objective checks only, ≤512 output tokens each):
  1. <amount extraction from a sample sentence>
  2. <arithmetic word problem>
  3. <JSON-only summarization>
- Cadence: once a week, every candidate route, results appended to the
  benchmark history file (pass counts, median latency, error count).

## Swap rules

1. Fails all tasks 2 weeks in a row, or pass rate clearly drops → demote.
2. Discontinued (404 / gone / provider announcement) → remove immediately.
3. Production logs dominated by one route's errors → provisional demotion.
4. New model path: catalog check → one smoke call → 2 weeks on the bench →
   promotion. Never straight to primary.

## Swap log

| Date | Change | Reason (bench run / log evidence) |
|---|---|---|
| | | |

## Monthly survey log

| Date | New / changed / discontinued | Primary source | Action |
|---|---|---|---|
| | | | |
