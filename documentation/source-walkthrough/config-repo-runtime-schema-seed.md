# Walkthrough: Repo Base Mixins

Files:

- `config/repo_base_modules/runtime.py`
- `config/repo_base_modules/schema.py`
- `config/repo_base_modules/seed_defaults.py`

## `runtime.py` walkthrough

- maintains one-time init lock (`_init_lock`) and flag (`_initialized`).
- provides raw and initialized read/write helpers:
  - `_run_raw`, `_exec_raw`
  - `_run`, `_exec`
  - `_read_tx`, `_write_tx`
- initialization path:
  - `_create_constraints()`
  - `_seed_defaults_if_empty()`

## `schema.py` walkthrough

- contains constraint statements for all major authz node families.
- executes each statement with `IF NOT EXISTS`.

## `seed_defaults.py` walkthrough

- `_seed_defaults_if_empty()`
  - if roles already exist: only run legacy optional-property backfill.
  - else seed defaults for roles, path rules, features, UI, limits, workflow/agent rules, MCP global.
  - run backfill at end.

- `_backfill_legacy_optional_properties()`
  - materializes missing optional fields with `coalesce(properties(n)["field"], default)`.
  - avoids planner warnings and normalizes legacy records.

## Why this triad is critical

- runtime mixin ensures initialization happens once safely.
- schema mixin defines integrity guarantees.
- seed/backfill mixin ensures stable startup behavior for both fresh and legacy databases.
