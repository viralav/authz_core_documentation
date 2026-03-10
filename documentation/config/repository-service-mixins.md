# Repository and Service Mixins

The config domain uses composition-heavy mixin layering to keep files small and responsibilities separated.

## Repository Composition

`AuthzConfigRepository` -> `AuthzConfigWriteRepository` -> `AuthzConfigReadRepository` -> `AuthzRepositoryBase`

### Read mixins (`config/repo_modules/`)

- `read_core.py`
- `read_group_override.py`
- `read_agents.py`
- `read_mcp.py`

### Write mixins

- `write_core.py`
- `write_group_override.py`
- `write_user_graph.py`
- `write_agents.py`
- `write_mcp.py`

### Base mixins (`config/repo_base_modules/`)

- `runtime.py` (driver + tx helpers + one-time init lock)
- `schema.py` (constraints)
- `seed_defaults.py` (default records + legacy optional property backfill)

## Service Composition

`AuthzConfigService` -> `AuthzConfigWriteService` -> `AuthzConfigReadService`

### Read service mixins (`config/service_modules/`)

- `read_core.py`
- `read_group_override.py`
- `read_catalog.py`

### Write service mixins

- `write_core.py`
- `write_group_override.py`
- `write_user_graph.py`
- `write_agents_mcp.py`
- `write_import_export.py`
- helpers in `import_export_helpers.py` and `import_export_apply.py`

## Why This Structure Works

- Keeps each file scoped to one domain slice.
- Allows explicit route-to-service surface without giant service classes.
- Minimizes circular import pressure by keeping aggregation files mostly declarative.
- Makes read and write responsibilities auditable independently.
