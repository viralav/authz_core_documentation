# Method Reference: Routes, Data, Identity, Audit

## Route modules and why methods exist

## `config/route_modules/common.py`

- `get_config_service()`
  - central service dependency constructor for route DI.
- `_sync_config_internal(service)`
  - strict "rebuild + push to OPA" helper and optional graph projection.
- `sync_config(service)`
  - public alias wrapper.

## `config/routes.py`

- `_sync_config(service)`
  - backward-compatible sync alias wrapper used by legacy imports.

## `config/ops_routes.py`

- `_get_reconciler(request)`
  - obtains reconciler from app state; raises `503` when unavailable.
- `get_sync_status(request)`
  - returns enable flag, OPA URL, interval, and reconciler status payload.
- `trigger_manual_reconcile(request)`
  - invokes one-shot reconcile and returns status.

## `config/route_modules/read_routes.py`

- `get_summary(service)`
- `get_version(service)`
- `get_roles(service)`
- `get_role(role_id, service)`
- `get_features(service)`
- `get_ui_visibility(service)`
- `get_limits(role_id, service)`

Existence:
- read-only admin API contract surface.

## `config/route_modules/write_core_routes.py`

- `initialize_config(service)`
- `create_role(request, service)`
- `update_role(role_id, request, service)`
- `delete_role(role_id, service)`
- `create_feature(request, service)`
- `update_feature(feature_id, request, service)`
- `delete_feature(feature_id, service)`
- `create_ui(request, service)`
- `update_ui(ui_id, request, service)`
- `delete_ui(ui_id, service)`
- `update_limits(role_id, request, service)`

Existence:
- core admin mutation surface with sync-after-write behavior.

## `config/route_modules/group_override_routes.py`

- `get_group_mappings(service)`
- `create_group_mapping(request, service)`
- `update_group_mapping(mapping_id, request, service)`
- `delete_group_mapping(mapping_id, service)`
- `get_overrides(service)`
- `get_user_overrides(user_id, service)`
- `create_override(request, service)`
- `update_override(override_id, request, service)`
- `delete_override(override_id, service)`

Existence:
- group and user override policy administration.

## `config/route_modules/agents_routes.py`

- `get_agents(include_inactive, service)`
- `get_agent_summary(service)`
- `get_agent(agent_id, service)`
- `register_agent(request, service)`
- `update_agent(agent_id, request, service)`
- `delete_agent(agent_id, service)`
- `get_agent_access(agent_id, service)`
- `update_agent_access(agent_id, request, service)`
- `get_workflow_steps(agent_id, service)`
- `update_workflow_step(agent_id, step_id, request, service)`
- `initialize_agents(service)`

Existence:
- automation agent registry and access control management.

## `config/route_modules/mcp_routes.py`

- `get_mcp_servers(include_inactive, service)`
- `get_mcp_summary(service)`
- `get_mcp_server(server_id, service)`
- `register_mcp_server(request, service)`
- `update_mcp_server(server_id, request, service)`
- `delete_mcp_server(server_id, service)`
- `get_mcp_access(server_id, service)`
- `update_mcp_access(server_id, request, service)`
- `get_mcp_global(service)`
- `update_mcp_global(request, service)`

Existence:
- MCP registry and policy administration.

## `config/route_modules/import_export_routes.py`

- `export_for_opa(service)`
- `export_download(service)`
- `import_config(request, service)`

Existence:
- config portability and migration.

## Data modules

## `data/builder.py`

- `_index_by_id(items, key)`
  - utility for deterministic map shaping.
- `build_opa_config_document(config_service)`
  - composes full `data.phoenix.config` document.

## `data/sync.py`

Class:
- `OPAConfigSyncError`
  - strict sync failure signal.

Methods:
- `sync_to_opa(opa_url, config_doc, timeout_seconds)`
  - tolerant boolean-return push.
- `sync_or_raise(opa_url, config_doc, timeout_seconds)`
  - strict fail-closed push; raises on failure.

## `data/reconciler.py`

- `_now_iso()`
- Class `AuthzReconciler` methods:
  - `__init__(build_fn, sync_fn)`
  - `reconcile_once(opa_url, reason, fail_closed)`
  - `start(opa_url, interval_seconds)`
  - `stop()`
  - `get_status()`

Existence:
- consistent startup and periodic OPA synchronization lifecycle.

## Identity module

## `identity/keys.py`

- `_safe_str(value)`
- `_hash_value(value, salt)`
- `build_canonical_identity(claims)`
- `resolve_session_id(claims)`

Existence:
- canonical identity/session derivation and claim validation boundaries.

## User module

## `user/routes.py`

- `_sorted_roles(values)`
- `_build_user_info(context, effective_roles)`
- `_fallback_capabilities(context, effective_roles)`
- `get_user_capabilities(request, context, decision)`

Existence:
- strict frontend capability contract generation from middleware/policy state.

## Audit module

## `audit/logger.py`

- `_now_iso()`
- `_to_sorted_list(values)`
- `_emit(payload)`
- `log_authz_decision_event(...)`
- `log_rate_limit_event(...)`
- `log_authz_system_event(...)`

Existence:
- centralized structured logging for runtime observability and governance.
