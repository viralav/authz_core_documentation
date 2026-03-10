# Authz Core Framework Documentation

This documentation set explains the full OPA-based authorization framework implemented under `app/authz_core/`.

It is organized as a framework handbook, not just a code comment dump:

- `architecture/`: system-level architecture and end-to-end request/config lifecycles.
- `core/`: domain contracts, OPA integration, and dependency injection seams.
- `runtime/`: middleware, workflow guards, rate-limit/session runtime behavior.
- `config/`: admin control plane, repository/service mixins, Neo4j schema/defaults.
- `policy/`: Rego package design and decision semantics.
- `reads-writes/`: explicit read and write paths through route -> service -> repository -> OPA.
- `operations/`: reconciliation, sync behavior, observability, and troubleshooting.
- `appendices/`: endpoint catalog and file map for fast navigation.
- `source-walkthrough/`: file-by-file guided reading notes for key implementation files.
- `reference/`: module/file/class/method reference with existence rationale.

## Reading Sequence (Recommended)

1. `architecture/overview.md`
2. `architecture/request-and-sync-lifecycles.md`
3. `core/domain-and-contracts.md`
4. `core/policy-engine-and-opa-client.md`
5. `runtime/http-middleware.md`
6. `policy/rego-overview.md`
7. `config/control-plane-overview.md`
8. `reads-writes/write-paths.md`
9. `operations/reconciliation-and-sync.md`
10. `appendices/file-map.md`
11. `source-walkthrough/README.md`
12. `reference/README.md`

## Scope and Principles Captured

- Deny-by-default and fail-closed behavior.
- OPA Data API as decision source fed by Neo4j-backed config.
- Separation between control plane (config authoring/sync) and runtime enforcement.
- Frontend contract preservation for user capabilities and admin config APIs.
- Admin impersonation handling with actor/effective role separation.
- Runtime workflow-step authorization behavior (deny can be transformed into skip by wrapper strategy).
