# 1. Use cosmic-ray for mutation testing

## Status

Accepted.

Recorded on 2026-11-29, after the decision was made and implemented in
PR #7 (tool choice, diff-only runs on pull requests, equivalent mutant
handling) and PR #8 (ratchet for the full run on master).

## Context

Line and branch coverage do not show whether the tests notice a real
logic bug, such as a flipped condition or an off-by-one boundary. We
wanted mutation testing on `src/` as a quality gate in CI.

The first candidate was mutmut:

- The latest mutmut (3.x) does not work with this repository. It rejects
  module names that start with `src.`, and the tests and the entry point
  import the app as `src.api.*`. Changing that import layout was out of
  scope.
- The older mutmut 2.x line works, but it has had no release since
  2024-08 and depends on a package that already emits warnings on Python
  3.12, so it is a future breakage risk.

cosmic-ray 8.9.0 works with the `src.` layout, is actively maintained,
and can skip mutants outside the lines changed in git.

Some mutants are equivalent: they change the code but not its behaviour,
so no test can kill them. cosmic-ray's exclusion pragma
(`cr-filter-pragma`) works per line, not per mutant. A pragma on a line
skips every mutant on that line, including the ones that the tests kill
today and that would catch a real regression.

## Decision

- Use cosmic-ray (8.9.0 at the time) for mutation testing of `src/`.
  mutmut is not used.
- Pull requests run only the mutants on changed lines, and any survivor
  fails the job.
- Pushes to master run every mutant. The job fails when more mutants
  survive than a fixed limit (`MAX_SURVIVING_MUTANTS`, 9 at the time).
  The limit is a ratchet: it is lowered when a known survivor goes away,
  and never raised to let a new survivor through.
- Equivalent mutants:
  - The pragma is used only on lines where every mutant is equivalent.
    That was 3 lines in `src/api/models.py`.
  - The 9 equivalent mutants in `src/api/main.py` share their lines with
    mutants that the tests kill, so they get no pragma. They are kept as
    known survivors, and the ratchet limit accepts exactly them. PR #7
    lists each one and why it is equivalent.

## Consequences

- The mutation score went from 73.3% before the tests added for
  surviving mutants (PR #7) to 92.0% (PR #8). The remaining survivors
  are the 9 known equivalent mutants in `main.py`.
- Pull request runs stay short because only changed lines are mutated.
  The full run on master takes about 4 minutes.
- A pull request that touches a line with a known survivor fails the
  diff-only check even when behaviour does not change. PR #14 hit this
  after a reformat and accepted the red check instead of adding a
  pragma.
- The limit of 9 has to be kept in step with the list of known survivors
  by hand.
- Survivors that exposed an open spec question (task ID numbering) led
  to a spec decision first: PR #8 added the numbering rules to
  `openapi.yaml` and then pinned them with tests.
