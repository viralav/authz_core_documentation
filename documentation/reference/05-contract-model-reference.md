# Contract Model Reference

This section explains why each contract class exists and where it is used.

## Aggregator

- `config/contracts.py`
  - re-export module that creates a stable import surface for route/service layers.

## Summary contracts (`summary_models.py`)

- `PolicyVersion`
  - exists to return policy version metadata to admin UI.
- `ConfigSummary`
  - exists to provide compact config health/summary response.

## Role contracts (`role_models.py`)

- `RoleDefinition`
  - persisted role view contract for read responses.
- `RoleRequest`
  - create/patch role request payload contract.

## Feature contracts (`feature_models.py`)

- `FeatureConfig`
  - persisted feature policy contract.
- `FeatureConfigRequest`
  - create/update feature payload contract.

## UI contracts (`ui_models.py`)

- `UIVisibilityConfig`
  - persisted UI visibility policy contract.
- `UIVisibilityRequest`
  - create/update UI visibility payload contract.

## Limits contracts (`limits_models.py`)

- `UsageLimitConfig`
  - persisted role limit view contract.
- `UpdateUsageLimitsRequest`
  - partial update payload for limits.

## Group/Override contracts (`mapping_override_models.py`)

- `GroupMapping`
  - persisted group-to-role mapping view.
- `AccessOverride`
  - persisted user override view.
- `GroupMappingRequest`
  - create/update mapping payload.
- `AccessOverrideRequest`
  - create/update override payload.

## Agent contracts (`agent_models.py`)

- `AgentRegistration`
  - persisted agent registry entry.
- `AgentAccessConfig`
  - per-agent role access policy.
- `WorkflowStepConfig`
  - workflow step role policy record.
- `RegisterAgentRequest`
  - agent create payload.
- `UpdateAgentRequest`
  - agent update payload.
- `UpdateAgentAccessRequest`
  - per-agent access update payload.
- `UpdateWorkflowStepRequest`
  - step-level policy update payload.
- `AgentSummary`
  - compact admin summary payload for agent domain.

## MCP contracts (`mcp_models.py`)

- `MCPServerRegistration`
  - persisted MCP server registry record.
- `MCPAccessConfig`
  - per-server role access policy.
- `MCPGlobalConfig`
  - global MCP policy defaults/limits.
- `RegisterMCPServerRequest`
- `UpdateMCPServerRequest`
- `UpdateMCPAccessRequest`
- `UpdateMCPGlobalConfigRequest`
- `MCPSummary`

Existence:
- strongly typed MCP admin surfaces with separate scope (server/access/global/summary).

## Import/Export contracts (`import_export_models.py`)

- `ConfigImportRequest`
  - import payload contract (config + merge mode + dry run).
- `ConfigurationImportResult`
  - import result contract with status and applied details.

## User capability contracts (`domain/contracts.py`)

- `UserInfo`
- `FeatureAccess`
- `UIVisibility`
- `UsageLimits`
- `RepositoryAccess`
- `UserCapabilitiesResponse`
- `AuthorizationErrorResponse`

Existence:
- preserve frontend compatibility and runtime deny payload consistency.
