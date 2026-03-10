# File Map

This map focuses on implementation files under `authz_core`.

## Top-Level Domains

- `audit/`
- `config/`
- `data/`
- `domain/`
- `identity/`
- `integration/`
- `policy/`
- `rego/`
- `runtime/`
- `user/`
- `tests/`

## Config Submodules

### Core composition files

- `config/repository_base.py`
- `config/repository_read.py`
- `config/repository_write.py`
- `config/repository.py`
- `config/service_read.py`
- `config/service_write.py`
- `config/service.py`
- `config/routes.py`
- `config/ops_routes.py`

### Base repo mixins

- `config/repo_base_modules/runtime.py`
- `config/repo_base_modules/schema.py`
- `config/repo_base_modules/seed_defaults.py`

### Repo mixins

- `config/repo_modules/read_core.py`
- `config/repo_modules/read_group_override.py`
- `config/repo_modules/read_agents.py`
- `config/repo_modules/read_mcp.py`
- `config/repo_modules/write_core.py`
- `config/repo_modules/write_group_override.py`
- `config/repo_modules/write_user_graph.py`
- `config/repo_modules/write_agents.py`
- `config/repo_modules/write_mcp.py`

### Service mixins

- `config/service_modules/read_core.py`
- `config/service_modules/read_group_override.py`
- `config/service_modules/read_catalog.py`
- `config/service_modules/write_core.py`
- `config/service_modules/write_group_override.py`
- `config/service_modules/write_user_graph.py`
- `config/service_modules/write_agents_mcp.py`
- `config/service_modules/write_import_export.py`
- `config/service_modules/import_export_helpers.py`
- `config/service_modules/import_export_apply.py`

### Route modules

- `config/route_modules/read_routes.py`
- `config/route_modules/write_core_routes.py`
- `config/route_modules/group_override_routes.py`
- `config/route_modules/import_export_routes.py`
- `config/route_modules/agents_routes.py`
- `config/route_modules/mcp_routes.py`
- `config/route_modules/common.py`

### Contract models

- `config/contract_models/role_models.py`
- `config/contract_models/feature_models.py`
- `config/contract_models/ui_models.py`
- `config/contract_models/limits_models.py`
- `config/contract_models/mapping_override_models.py`
- `config/contract_models/agent_models.py`
- `config/contract_models/mcp_models.py`
- `config/contract_models/import_export_models.py`
- `config/contract_models/summary_models.py`

## Policy and Runtime

- `policy/opa_client.py`
- `policy/engine.py`
- `policy/packages.py`
- `runtime/middleware.py`
- `runtime/workflow_guard.py`
- `runtime/workflow_wrapper.py`
- `runtime/rate_limiter.py`
- `runtime/rate_limit_store.py`
- `runtime/session_tracker.py`

## Control Plane Sync

- `data/builder.py`
- `data/sync.py`
- `data/reconciler.py`
- `config/graph_edges.py`

## Rego Packages

- `rego/rbac.rego`
- `rego/api.rego`
- `rego/capabilities.rego`
- `rego/workflow_nodes.rego`
- `rego/automation_agents.rego`
- `rego/rate_limits.rego`
