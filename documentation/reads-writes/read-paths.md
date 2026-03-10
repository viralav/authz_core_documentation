# Read Paths

This document tracks read-heavy paths from API to persistence/policy.

## User Capability Read Path

```mermaid
flowchart LR
    Req[GET /api/user/capabilities] --> Dep[Dependencies: context + decision]
    Dep --> State[request.state.authz_capabilities]
    State --> Route[user/routes.py]
    Route --> Resp[UserCapabilitiesResponse]
```

Notes:
- Route prefers middleware-provided OPA capabilities.
- Fallback response is conservative deny-like flags/limits.

## Admin Read Path

```mermaid
flowchart LR
    AdminReq[GET /api/admin/authorization/*] --> Route[route_modules/read_*.py]
    Route --> Service[AuthzConfigService read mixins]
    Service --> Repo[AuthzConfigRepository read mixins]
    Repo --> Neo[(Neo4j)]
```

Examples:
- roles, features, ui visibility, usage limits
- group mappings and overrides
- agent and MCP read surfaces

## Policy Read Path (Decision Queries)

```mermaid
flowchart LR
    Middleware --> Engine[PolicyEngine]
    Engine --> OPAQuery[OPA Data Query]
    OPAQuery --> Rego[rego packages]
    Rego --> Data[data.phoenix.config]
```

Runtime reads (for limits):
- usage counters and active sessions from `RateLimitStore`.
