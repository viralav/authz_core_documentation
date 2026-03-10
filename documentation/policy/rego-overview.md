# Rego Overview

Policy files live in `authz_core/rego/` and evaluate against `data.phoenix.config`.

## Package Dependency Graph

```mermaid
flowchart TD
    CFG[data.phoenix.config]
    RBAC[phoenix.rbac]
    API[phoenix.api]
    CAP[phoenix.capabilities]
    WF[phoenix.workflow_nodes]
    AG[phoenix.automation_agents]
    RL[phoenix.rate_limits]

    CFG --> RBAC
    CFG --> API
    CFG --> CAP
    CFG --> WF
    CFG --> AG
    CFG --> RL

    RBAC --> API
    RBAC --> CAP
    RBAC --> WF
    RBAC --> AG
    RBAC --> RL
```

## Decision Outputs

- `phoenix/api/api_decision`
- `phoenix/capabilities/user_capabilities`
- `phoenix/workflow_nodes/node_decision`
- `phoenix/automation_agents/agent_decision`
- `phoenix/rate_limits/rate_limit_decision`

## Policy Design Rules

- deny-by-default (`default allow := false`) in decision packages.
- mutable values sourced from OPA data doc, not runtime hardcoded constants.
- role resolution centralized in `rbac.rego`.
- typed-safe helpers where necessary (`object.get`, `is_array`, `is_object`) in complex object traversal packages.

## Test Files

The `rego/` folder includes policy tests for critical slices, including:

- RBAC tests
- API agent access tests
- capabilities override tests
- capabilities/rate-limit alignment tests
- workflow and automation access tests
