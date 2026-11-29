# 2. Adopt CrossHair contract checks for the task domain logic

## Status

Accepted.

Recorded on 2026-11-29, after the decision was made and implemented in
PR #14.

## Context

We wanted to try formal verification on this template. CrossHair checks
contracts with symbolic execution (Z3 SMT solver), and the contracts are
written as PEP 316 docstrings, so they need no runtime change. The pure
task-domain logic in `src/api/models.py` and `src/api/database.py` was
a small enough target for a first trial.

The trial showed these limits:

- Exit code 0 does not prove the contracts. It means CrossHair found no
  counterexample within its budget. Some deliberate breaks were caught
  only after the budgets were raised.
- CrossHair cannot build the pydantic models from symbolic values by
  itself. Without help, every path ends as UNKNOWN and `crosshair check`
  still exits 0, so it passes silently while checking nothing.
- The checked properties overlap a lot with the Hypothesis
  property-based tests in `tests/test_properties.py`, which the
  contracts were seeded from.

## Decision

- Adopt CrossHair, which started as a trial, and keep it.
- Write the contracts as PEP 316 docstrings on the task-domain functions
  and on `TaskDatabase` (class invariants).
- Run `crosshair check` in CI as a gate on pull requests and on pushes
  to master.
- Always run it with our plugin, `crosshair_plugin.py`, which builds
  symbolic pydantic model instances. The checks are meaningful only with
  the plugin.
- Leave `create_task` out. It builds a `Task` through pydantic
  validation, which rejects symbolic values. Reconsider this when we
  introduce CrossHair's `register_patch` for that construction.

## Consequences

- A passing CrossHair job means "no counterexample within the budget",
  not "proved". Changes to the targets or budgets have to keep catching
  real breaks, not just keep the job green.
- If the plugin is dropped or stops working, the job keeps passing
  without checking anything. Anyone changing the plugin or the pydantic
  models has to make sure a deliberate break is still caught.
- The main value over the Hypothesis tests is that contracts can state
  spec boundaries. CrossHair found that `serialize_datetime` raises
  `OverflowError` for `datetime.max` with a negative UTC offset, because
  the UTC value does not exist. Stored timestamps never reach this
  boundary, and the contract now declares it (`raises: OverflowError`).
- Task ID numbering is covered only through the `TaskDatabase`
  invariants and `delete_task`, not through creation, because
  `create_task` is out of scope.
- The crosshair job takes about 2.5 minutes in CI.
