# Architecture Overview

`authz_core` is a modular authorization framework with a clear split between:

- **Control plane**: authoring/storing authz config and syncing it to OPA.
- **Decision plane**: OPA Rego evaluation over `data.phoenix.config`.
- **Enforcement plane**: middleware/guards that apply decisions at runtime.

## Layer Map

```mermaid
flowchart LR
    FE[Frontend] --> API[FastAPI Routes]
    API --> MW[AuthzMiddleware]
    MW --> PE[PolicyEngine]
    PE --> OPA[OPA Data API + Rego]

    Admin[Admin Authz APIs] --> CFG[AuthzConfigService]
    CFG --> REPO[AuthzConfigRepository]
    REPO --> NEO[(Neo4j Source of Truth)]
    CFG --> BUILDER[build_opa_config_document]
    BUILDER --> SYNC[sync_or_raise]
    SYNC --> OPA

    REC[AuthzReconciler] --> BUILDER
    REC --> SYNC
    REC --> EDGE[sync_graph_edges]
    EDGE --> NEO
```

## Top-Level Module Boundaries

- `integration/`: one bootstrap seam to mount middleware, routers, startup/shutdown hooks.
- `domain/`: context, decision, and API response contracts.
- `policy/`: OPA query client + policy engine adapter.
- `runtime/`: request middleware, workflow/agent guards, rate-limit and session helpers.
- `data/`: build + sync + reconcile of OPA data document.
- `config/`: admin control plane (routes, services, repositories, schema, defaults).
- `rego/`: all policy packages.
- `audit/`: structured authz/rate-limit/system event logging.
- `user/`: frontend-facing capabilities route.

## Core Architectural Decisions

- **Fail-closed startup**: initial reconcile to OPA runs on startup and raises on failure.
- **Config source of truth**: Neo4j nodes are canonical; OPA stores synced snapshot.
- **Policy values are data-driven**: mutable values are in OPA data document, not hardcoded in runtime logic.
- **Deny by default**: decisions default to denied when missing/unavailable.
- **Separation of actor vs effective roles**: supports admin impersonation semantics.
- **Derived graph edges are projections**: useful for observability/analytics, not policy authority.
