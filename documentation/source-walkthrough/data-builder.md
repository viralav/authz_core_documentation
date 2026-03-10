# Walkthrough: `data/builder.py`

## Why this file exists

Builds one canonical OPA document from many config slices.

## Read in this order

1. `_index_by_id(...)`
2. `build_opa_config_document(...)` from top to return block

## Build stages inside `build_opa_config_document(...)`

1. load core slices:
   - roles/default role
   - public paths and API rules
   - features + UI visibility
   - usage defaults + per-role usage
   - workflow and automation rules
2. load role-resolution slices:
   - group mappings
   - overrides
3. load agents:
   - registrations
   - per-agent access
   - per-agent workflow steps
4. load MCP:
   - server registrations
   - per-server access
   - global config
5. compose final nested document under:
   - `policy`, `roles`, `api`, `features`, `ui_visibility`, `usage_limits`,
     `workflow_nodes`, `automation_agents`, `group_mappings`, `overrides`, `agents`, `mcp`

## Caution

- field naming here is contract-critical for all Rego packages.
- document shape drift is one of the highest-risk failure modes.
