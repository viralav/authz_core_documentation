# Integration and Dependencies

## Bootstrap Integration (`integration/bootstrap.py`)

`mount_authz(app, opa_url, enabled, reconcile_interval_seconds)` wires:

- `AuthzMiddleware`
- User and admin routers (`user.routes`, `config.routes`, `config.ops_routes`)
- Startup strict reconcile hook
- Shutdown reconciler stop hook

This is the primary seam between the main app and `authz_core`.

## Dependency Providers (`integration/dependencies.py`)

Runtime DI helpers expose middleware state and helper services:

- `get_authz_context(request)`
- `get_authz_decision(request)`
- `get_authorized_state(...)`
- `get_rate_limit_store()`
- `get_session_tracker(store)`

If middleware state is missing, dependencies return `500` because route execution depends on this state.

## Identity Helpers (`identity/keys.py`)

Identity utility functions:

- `build_canonical_identity(claims)`:
  - validates required identity claims (`oid`, `tid`)
  - preserves privacy-aware persisted user id derivation
- `resolve_session_id(claims)`:
  - requires a concrete session id (`sid`) and fails closed when absent

## User Route Integration (`user/routes.py`)

`/api/user/capabilities` is contract-preserving and:

- reads context + decision from dependencies
- prefers middleware-attached OPA capabilities
- emits conservative fallback when OPA capabilities are unavailable
- surfaces impersonation metadata (`actualRoles`, `isImpersonating`, `impersonatedRoles`)
