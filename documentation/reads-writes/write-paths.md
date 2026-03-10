# Write Paths

This document tracks write/update flows from API to persistence and OPA sync.

## Admin Config Write Path

```mermaid
flowchart LR
    Req[POST/PUT/PATCH/DELETE admin config] --> Route[route_modules/write_*.py]
    Route --> Service[AuthzConfigService write mixins]
    Service --> Repo[AuthzConfigRepository write mixins]
    Repo --> Neo[(Neo4j)]
    Route --> Build[build_opa_config_document]
    Build --> Sync[sync_or_raise]
    Sync --> OPA[(OPA data.phoenix.config)]
```

Most write routes call `sync_config(service)` after persistence.

## Reconcile Write Path

- startup hook triggers strict reconcile (`fail_closed=true`)
- periodic loop triggers best-effort reconcile
- both rebuild full config document and push to OPA

## Runtime Write Path (non-admin)

- `touch_user_graph(user_id)` in middleware (hard requirement)
- `sync_user_runtime_edges(...)` (non-blocking projection update)
- usage/session updates in `RateLimitStore` during/after request handling

## Graph Projection Write Path

`sync_graph_edges(...)` writes derived relationships into Neo4j:

- role/feature/UI relationships
- group/override/user projections
- agent/MCP relationship projections

Projection is gated by config fingerprint and optional minimum interval.
