# Neo4j Schema, Defaults, and Backfill

## Constraint Initialization (`repo_base_modules/schema.py`)

Startup initialization creates constraints with `IF NOT EXISTS` for:

- roles, features, ui visibility, api rules, public paths
- usage limits, workflow/automation rules
- group mappings and overrides
- agents, agent access, workflow steps
- MCP servers/access/global
- usage/session runtime nodes (`AuthzDailyUsage`, `AuthzActiveSession`)
- `AuthzUser`

Repeated "already exists" notifications are informational, not functional failures.

## Default Seeding (`repo_base_modules/seed_defaults.py`)

When no roles exist, default seed writes:

- role set (`Phoenix.Admin`, `Phoenix.Engineer`, `Phoenix.Product`, `Phoenix.Viewer`)
- public paths
- API prefix rules
- default usage limit node
- feature flags and UI visibility role mappings
- default workflow and automation rules
- MCP global defaults

## Legacy Optional Property Backfill

`_backfill_legacy_optional_properties()` normalizes optional properties across node types using:

- `properties(n)["field"]`
- `coalesce(..., default)`

This avoids `UnknownPropertyKeyWarning` from direct property probes and ensures legacy nodes have explicit fields.

Covered domains:

- group mappings and overrides
- agent and workflow-step config
- MCP server/access/global config
- usage counters

## User Graph Runtime Nodes

`AuthzUser` and user-edge projections are maintained to support:

- canonical user anchor for overrides
- runtime observability of effective roles and override links
- decoupled analytics/inspection without changing policy source semantics
