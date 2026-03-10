# Module Map and Existence Rationale

This reference documents the implementation modules (excluding tests) and explains why each exists.

## Top-level package files

- `authz_core/__init__.py`
  - package marker; keeps import root stable.

## `integration/`

- `integration/__init__.py`
  - package marker.
- `integration/bootstrap.py`
  - module entrypoint for mounting authz into FastAPI.
- `integration/dependencies.py`
  - request-time dependency accessors for context/decision/store/session.

## `domain/`

- `domain/__init__.py`
  - package marker.
- `domain/context.py`
  - canonical request authz context model and OPA input serializer.
- `domain/decision.py`
  - normalized decision object and deny payload serializer.
- `domain/contracts.py`
  - frontend-facing contract models for capabilities and authz error payload.

## `policy/`

- `policy/__init__.py`
  - package marker.
- `policy/packages.py`
  - single source for OPA package query names.
- `policy/opa_client.py`
  - async OPA Data API client wrapper.
- `policy/engine.py`
  - typed policy evaluation adapter layer.

## `runtime/`

- `runtime/__init__.py`
  - package marker.
- `runtime/middleware.py`
  - HTTP enforcement pipeline.
- `runtime/workflow_guard.py`
  - strict node/agent guard helpers (raise on deny).
- `runtime/workflow_wrapper.py`
  - wrapper strategy for guarded workflow node execution (including skip mode).
- `runtime/rate_limiter.py`
  - projected usage enforcement + writeback API.
- `runtime/rate_limit_store.py`
  - Neo4j-backed usage/session persistence adapter.
- `runtime/session_tracker.py`
  - session lifecycle convenience service.

## `identity/`

- `identity/__init__.py`
  - package marker.
- `identity/keys.py`
  - canonical identity/session key derivation helpers.

## `user/`

- `user/__init__.py`
  - package marker.
- `user/routes.py`
  - `/api/user/capabilities` route and fallback behavior.

## `audit/`

- `audit/__init__.py`
  - package marker.
- `audit/logger.py`
  - structured authz/rate-limit/system event logging helpers.

## `data/`

- `data/__init__.py`
  - package marker.
- `data/builder.py`
  - OPA config document assembler.
- `data/sync.py`
  - strict/tolerant OPA write helpers.
- `data/reconciler.py`
  - startup + periodic sync orchestration.

## `config/` orchestration files

- `config/__init__.py`
  - package marker.
- `config/contracts.py`
  - aggregate export surface for all config contract models.
- `config/repository_base.py`
  - base repository composition of runtime/schema/default-seed concerns.
- `config/repository_read.py`
  - read-side repository composition.
- `config/repository_write.py`
  - write-side repository composition.
- `config/repository.py`
  - final repository facade.
- `config/service_read.py`
  - read-side service composition.
- `config/service_write.py`
  - write-side service composition.
- `config/service.py`
  - final service facade.
- `config/routes.py`
  - main admin config route mount and sync alias.
- `config/ops_routes.py`
  - operational sync status/manual reconcile routes.
- `config/graph_edges.py`
  - derived edge projection orchestration with fingerprint gating.

## `config/contract_models/`

- `__init__.py`: exports contract types.
- `summary_models.py`: `PolicyVersion`, `ConfigSummary`.
- `role_models.py`: role create/update/read contracts.
- `feature_models.py`: feature create/update/read contracts.
- `ui_models.py`: UI visibility contracts.
- `limits_models.py`: usage limits contracts.
- `mapping_override_models.py`: group mapping + override contracts.
- `agent_models.py`: agent registration/access/workflow step contracts.
- `mcp_models.py`: MCP server/access/global contracts.
- `import_export_models.py`: import/export request/result contracts.

## `config/repo_base_modules/`

- `__init__.py`: package marker.
- `runtime.py`: tx helpers + init lifecycle.
- `schema.py`: Neo4j constraints.
- `seed_defaults.py`: default seed + legacy optional-property backfill.

## `config/repo_modules/`

- `__init__.py`: exports mixins only (avoids circular imports).
- `read_core.py`
- `read_group_override.py`
- `read_agents.py`
- `read_mcp.py`
- `write_core.py`
- `write_group_override.py`
- `write_user_graph.py`
- `write_agents.py`
- `write_mcp.py`

Each file exists to isolate one persistence concern and keep Cypher/domain drift localized.

## `config/service_modules/`

- `__init__.py`: exports mixins only.
- `read_core.py`
- `read_catalog.py`
- `read_group_override.py`
- `write_core.py`
- `write_group_override.py`
- `write_user_graph.py`
- `write_agents_mcp.py`
- `write_import_export.py`
- `import_export_helpers.py`
- `import_export_apply.py`

Each file exists to keep orchestration readable and enforce small-surface responsibilities.
