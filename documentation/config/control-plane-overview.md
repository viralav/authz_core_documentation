# Config Control Plane Overview

The config control plane manages mutable authorization configuration and keeps OPA updated.

## Core Components

- `config/routes.py`: mounts all admin config route groups.
- `config/route_modules/*`: domain-scoped route handlers.
- `config/service.py` -> `AuthzConfigService`: service facade over read/write mixins.
- `config/repository.py` -> `AuthzConfigRepository`: repository facade over read/write mixins.
- `data/builder.py`: creates OPA config document from service reads.
- `data/sync.py`: pushes document to OPA (`/v1/data/phoenix/config`).
- `data/reconciler.py`: startup + periodic synchronization orchestrator.

## Route Groups

- Read: summary/version/roles/features/ui/limits.
- Write core: roles/features/ui/limits initialize/update/delete.
- Group and overrides: mappings and per-user access overrides.
- Import/export: config import and OPA export.
- Agents: registration, access, workflow steps.
- MCP: server registry/access/global policy.
- Ops: sync status and manual reconcile trigger.

## Control Plane Sequence

```mermaid
sequenceDiagram
    participant Admin as Admin Client
    participant Route as Config Route Module
    participant Service as AuthzConfigService
    participant Repo as AuthzConfigRepository
    participant Builder as build_opa_config_document
    participant Sync as sync_or_raise
    participant OPA

    Admin->>Route: write request
    Route->>Service: validate + orchestrate
    Service->>Repo: persist change in Neo4j
    Route->>Builder: rebuild full config doc
    Builder-->>Route: config_doc
    Route->>Sync: strict push to OPA
    Sync->>OPA: PUT phoenix/config
    Route-->>Admin: success/error
```

## Guarantees

- Admin writes are followed by OPA sync attempts via route sync helpers.
- Sync path is fail-closed for strict operations.
- Graph edge projections can run non-blocking after config sync.
