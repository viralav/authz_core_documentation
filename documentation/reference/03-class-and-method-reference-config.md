# Class and Method Reference: Config Control Plane

This section documents config-layer classes and method existence.

## Composition Facades

## `config/repository_base.py`

Class:
- `AuthzRepositoryBase`
  - exists to compose base runtime/schema/seeding mixins.

## `config/repository_read.py`

Class:
- `AuthzConfigReadRepository`
  - exists to compose all read mixins over base repository.

## `config/repository_write.py`

Class:
- `AuthzConfigWriteRepository`
  - exists to compose write mixins over read repository.

## `config/repository.py`

Class:
- `AuthzConfigRepository`
  - final repository facade; stable dependency target for services.

## `config/service_read.py`

Class:
- `AuthzConfigReadService`
  - exists to compose read orchestration mixins.

## `config/service_write.py`

Class:
- `AuthzConfigWriteService`
  - exists to compose write orchestration mixins and inherit read service.

## `config/service.py`

Class:
- `AuthzConfigService`
  - final service facade; stable dependency target for routes and builders.

## Base repo mixins

## `config/repo_base_modules/runtime.py` - `RepoRuntimeMixin`

Why it exists:
- central Neo4j transactional runtime and one-time init control.

Methods:
- `__init__()`: init lock/flag.
- `_now_iso()`: timestamp helper.
- `_run_raw(...)`: raw read query.
- `_exec_raw(...)`: raw write query.
- `_run(...)`: initialized read wrapper.
- `_exec(...)`: initialized write wrapper.
- `_ensure_initialized()`: one-time constraints + defaults.
- `_read_tx(...)`: execute read tx callback.
- `_write_tx(...)`: execute write tx callback.

## `config/repo_base_modules/schema.py` - `RepoSchemaMixin`

Method:
- `_create_constraints()`
  - exists to enforce graph integrity via unique constraints.

## `config/repo_base_modules/seed_defaults.py` - `RepoSeedDefaultsMixin`

Methods:
- `_backfill_legacy_optional_properties()`
  - exists to normalize optional fields on legacy nodes and avoid property warnings.
- `_seed_defaults_if_empty()`
  - exists to bootstrap required default authz records.

## Read repository mixins

## `read_core.py` - `ReadCoreMixin`

Methods:
- `initialize_defaults()`
- `set_default_role(role_id)`
- `get_roles()`
- `get_default_role()`
- `get_public_paths()`
- `get_path_rules()`
- `get_features()`
- `get_ui_visibility()`
- `get_usage_limits_defaults()`
- `get_usage_limits_for_role(role_id)`
- `get_usage_limits_by_role()`
- `get_workflow_node_rules()`
- `get_automation_agent_rules()`

Existence:
- core control-plane reads for OPA document assembly and admin views.

## `read_group_override.py` - `ReadGroupOverrideMixin`

Methods:
- `get_group_mappings()`
- `get_overrides()`
- `get_user_overrides(user_id)`

Existence:
- role-derivation inputs and user-level override lookup surfaces.

## `read_agents.py` - `ReadAgentsMixin`

Methods:
- `list_agents(include_inactive)`
- `get_agent(agent_id)`
- `get_agent_summary()`
- `get_agent_access(agent_id)`
- `get_workflow_steps(agent_id)`

Existence:
- automation agent registry and workflow-step access reads.

## `read_mcp.py` - `ReadMCPMixin`

Methods:
- `list_mcp_servers(include_inactive)`
- `get_mcp_server(server_id)`
- `get_mcp_summary()`
- `get_mcp_access(server_id)`
- `get_mcp_global()`

Existence:
- MCP server and policy admin read surfaces.

## Write repository mixins

## `write_core.py` - `WriteCoreMixin`

Methods:
- `create_role(...)`
- `update_role(...)`
- `delete_role(...)`
- `create_feature(...)`
- `update_feature(...)`
- `delete_feature(...)`
- `create_ui_visibility(...)`
- `update_ui_visibility(...)`
- `delete_ui_visibility(...)`
- `update_usage_limits_defaults(...)`
- `update_usage_limits_for_role(...)`

Existence:
- mutate core authz entities and limits.

## `write_group_override.py` - `WriteGroupOverrideMixin`

Methods:
- `create_group_mapping(...)`
- `update_group_mapping(...)`
- `delete_group_mapping(...)`
- `create_override(...)`
- `update_override(...)`
- `delete_override(...)`

Existence:
- mutate group-derived and user-derived role/feature/ui override policies.

## `write_user_graph.py` - `WriteUserGraphMixin`

Methods:
- `upsert_authz_user(user_id)`
- `sync_user_effective_roles(user_id, role_ids)`
- `sync_user_override_edges(user_id)`

Existence:
- maintain `AuthzUser` anchor and runtime projection edges.

## `write_agents.py` - `WriteAgentsMixin`

Methods:
- `create_agent(payload)`
- `update_agent(agent_id, payload)`
- `delete_agent(agent_id)`
- `upsert_agent_access(agent_id, payload)`
- `upsert_workflow_step(agent_id, step_id, payload)`

Existence:
- mutate agent registry/access/workflow-step policy.

## `write_mcp.py` - `WriteMCPMixin`

Methods:
- `initialize_agents_mcp()`
- `create_mcp_server(payload)`
- `update_mcp_server(server_id, payload)`
- `delete_mcp_server(server_id)`
- `upsert_mcp_access(server_id, payload)`
- `update_mcp_global(payload)`

Existence:
- mutate MCP registry and global MCP policy.

## Service read mixins

## `read_core.py` - `ServiceReadCoreMixin`

Methods:
- `__init__(repository)`
- `_now_iso()`
- `get_roles()`
- `get_default_role()`
- `get_public_paths()`
- `get_path_rules()`
- `get_features()`
- `get_ui_visibility()`
- `get_usage_limits_defaults()`
- `get_usage_limits_for_role(role_id)`
- `get_usage_limits_by_role()`
- `initialize_config()`
- `get_workflow_node_rules()`
- `get_automation_agent_rules()`

Existence:
- route-facing core read orchestration and config initialization passthrough.

## `read_catalog.py` - `ServiceReadCatalogMixin`

Methods:
- `list_roles()`
- `get_role(role_id)`
- `list_features()`
- `list_ui_visibility()`
- `get_usage_limits(role_id)`
- `get_policy_version()`
- `get_config_summary()`

Existence:
- admin UI catalog response formatting and summary/version utilities.

## `read_group_override.py` - `ServiceReadGroupOverrideMixin`

Methods:
- `list_group_mappings()`
- `list_overrides()`
- `list_user_overrides(user_id)`

Existence:
- route-level read convenience around mapping/override repositories.

## Service write mixins

## `write_core.py` - `ServiceWriteCoreMixin`

Methods:
- `create_role_min(payload)`
- `update_role_min(role_id, payload)`
- `delete_role_min(role_id)`
- `create_feature_min(payload)`
- `update_feature_min(feature_id, payload)`
- `delete_feature_min(feature_id)`
- `create_ui_min(payload)`
- `update_ui_min(ui_id, payload)`
- `delete_ui_min(ui_id)`
- `update_limits_min(role_id, payload)`

Existence:
- route-safe write API with validation and shape normalization.

## `write_group_override.py` - `ServiceWriteGroupOverrideMixin`

Top-level helper:
- `_normalize_and_validate_override_user_ids(raw_user_ids)`
  - exists to enforce canonical user-id requirements for override writes.

Methods:
- `create_group_mapping_min(payload)`
- `update_group_mapping_min(mapping_id, payload)`
- `delete_group_mapping_min(mapping_id)`
- `create_override_min(payload)`
- `update_override_min(override_id, payload)`
- `delete_override_min(override_id)`

Existence:
- group/override write orchestration with guardrails and id normalization.

## `write_user_graph.py` - `ServiceWriteUserGraphMixin`

Methods:
- `touch_user_graph(user_id)`
- `sync_user_runtime_edges(user_id, effective_roles)`

Existence:
- service-level runtime graph lifecycle API used by middleware.

## `write_agents_mcp.py` - `ServiceWriteAgentsMCPMixin`

Methods:
- `list_agents_min(include_inactive)`
- `get_agent_min(agent_id)`
- `get_agent_summary_min()`
- `register_agent_min(payload)`
- `update_agent_min(agent_id, payload)`
- `delete_agent_min(agent_id)`
- `get_agent_access_min(agent_id)`
- `update_agent_access_min(agent_id, payload)`
- `get_workflow_steps_min(agent_id)`
- `update_workflow_step_min(agent_id, step_id, payload)`
- `list_mcp_servers_min(include_inactive)`
- `get_mcp_server_min(server_id)`
- `get_mcp_summary_min()`
- `register_mcp_server_min(payload)`
- `update_mcp_server_min(server_id, payload)`
- `delete_mcp_server_min(server_id)`
- `get_mcp_access_min(server_id)`
- `update_mcp_access_min(server_id, payload)`
- `get_mcp_global_min()`
- `update_mcp_global_min(payload)`
- `initialize_agents_mcp_min()`

Existence:
- unifies agent+MCP read/write admin operations in one route-facing service mixin.

## `write_import_export.py` - `ServiceWriteImportExportMixin`

Methods:
- `export_for_opa_min()`
- `import_config_min(config, merge_mode, dry_run)`

Existence:
- import/export orchestration boundary for config lifecycle management.
