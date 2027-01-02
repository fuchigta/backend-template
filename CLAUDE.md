# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A FastAPI task-management REST API (CRUD on `/tasks`), maintained as a template for backend development. `openapi.yaml` is the API contract.

## Commands

**Setup and server:**
```bash
uv sync --dev                            # Install dependencies including dev tools
uv run python main.py                    # Development server on port 8000
uv run uvicorn src.api.main:app --reload # Same, with hot reload
```

**Testing:**
```bash
uv run pytest                           # All tests
uv run pytest tests/test_api.py -v      # One file
uv run pytest -k "test_create_task"     # One test by name
uv run pytest tests/test_properties.py  # Hypothesis property-based tests for TaskDatabase/models (64 examples each)
uv run python schema_test.py            # Schemathesis contract test against openapi.yaml (must report no issues)
```

**Code quality:**
```bash
uv run ruff check .                     # Lint (--fix to auto-fix)
uv run ruff format --check .            # Format check (CI runs this)
uv run mypy src/                        # Type checking
uv run lizard src/ --CCN 8 --length 50 --arguments 5  # Complexity thresholds used by CI
cccc src                                # Cognitive/cyclomatic complexity gate (cccc v1.8.6 binary, thresholds in cccc.toml)
npx --yes jscpd@5.4.3 --no-tips --no-colors .  # Duplicate-code gate (settings in .jscpd.json, rationale in .github/workflows/jscpd.yml)
uv run crosshair check src.api.database.TaskDatabase.get_task --extra_plugin crosshair_plugin.py  # CrossHair contract check (targets and budgets in .github/workflows/crosshair.yml, decision in docs/adr/0002-adopt-crosshair-contract-checks.md)
uv run detect-secrets scan --baseline .secrets.baseline .  # Secret detection
uv run pip-audit                        # Known vulnerabilities in dependencies
```

**Mutation testing (cosmic-ray, config in cosmic-ray.toml, decision in docs/adr/0001-use-cosmic-ray-for-mutation-testing.md):**
```bash
mkdir -p .cache                                                          # Session DB lives in .cache/ (git-ignored)
uv run cosmic-ray init cosmic-ray.toml .cache/cosmic-ray.sqlite --force  # Generate mutants for src/
uv run cr-filter-pragma .cache/cosmic-ray.sqlite                          # Skip lines marked `# pragma: no mutate` (equivalent mutants)
uv run cr-filter-git --config cosmic-ray.toml .cache/cosmic-ray.sqlite   # Diff only: skip mutants outside lines changed from origin/master (omit for a full run)
uv run cosmic-ray exec cosmic-ray.toml .cache/cosmic-ray.sqlite          # Run mutants (full run: about 4 minutes)
uv run cr-report .cache/cosmic-ray.sqlite --surviving-only --show-diff   # Show surviving mutants
uv run cr-rate --fail-over 0.001 .cache/cosmic-ray.sqlite                # Exit 1 if any mutant survived
```

**Pre-commit hooks** (`.pre-commit-config.yaml`: ruff, ruff-format, mypy, pytest, lizard, schema test, detect-secrets, pip-audit, basic file checks):
```bash
uv run pre-commit install           # One-time setup
uv run pre-commit run --all-files   # Run all hooks manually
```

**Commit and diff checks** ([spotter](https://github.com/fuchigta/spotter), settings in `.spotter.yml`: commit subjects, unwanted files, Markdown links, loosened spotter settings, conflict markers, deleted tests, stale comments). It is a standalone binary, not a uv dependency: download the release named in `required_version` from GitHub Releases, verify it against the attached `.sha256`, and put it on `PATH`.
```bash
spotter hooks install                     # One-time setup: commit-msg and pre-push hooks, alongside the pre-commit hook
spotter check --range origin/master..HEAD # Same checks as CI for the commits on this branch
```

CI (`.github/workflows/ci.yml`) runs ruff check, ruff format --check, mypy, lizard with the thresholds above, cccc, detect-secrets, pytest, `schema_test.py`, pip-audit and diff-based cosmic-ray. CrossHair, jscpd and spotter run in their own workflows. Before committing, run the test suite, `schema_test.py`, ruff and mypy at least, and the mutation commands when `src/` changed.

## How to work here

- Schema first: for any API change, update `openapi.yaml` before the implementation. `schema_test.py` checks the implementation against it.
- TDD: write a failing test first (red), make it pass with minimal code (green), then refactor with the tests green.
- Keep functions within CCN 8, 50 lines and 5 parameters. When over, extract functions or introduce a parameter object rather than raising the threshold.
- Do not bypass pre-commit hooks with `git commit --no-verify`, and do not disable or loosen a check to make it pass; fix the root cause. If you cannot, stop and describe the problem.
- Do not leave TODO comments in committed code.

## Ambiguous requirements

When a requirement can reasonably be implemented in more than one way, do not pick one silently. Present the options with their pros, cons and impact, ask which to take, and record the chosen option and its rationale. This applies especially to field validation (required vs optional, format constraints), error status codes and response formats, backward compatibility, performance targets, authentication/authorization, persistence, logging, and rate limiting.

## Tool problems

When an established library or tool misbehaves, do not replace it with a custom implementation. First check the configuration, version compatibility, documentation and issue trackers, then look for an alternative established tool. Build something custom only when no existing solution fits and the maintenance cost is accepted. Precedent: contract testing moved from dredd, which failed to parse the OpenAPI schema, to schemathesis (`schema_test.py`) rather than to a hand-written test script.

## Implementation details not obvious from the code

- The database in `src/api/database.py` is an in-memory global singleton (`db`). This is a template placeholder: a production deployment is expected to replace it with a persistent store. Tests reset it per test by clearing `db._tasks` and setting `db._next_id = 1` (see the `client` fixture in `tests/test_api.py`).
- `src/api/main.py` converts FastAPI's request validation errors (422) to 400 with `{"message": "Invalid input"}`, because `openapi.yaml` specifies 400 `InvalidInput` for invalid requests and does not define 422. Other HTTP exceptions keep their status code but use the same `{"message": ...}` error format.
