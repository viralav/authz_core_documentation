# HTTP Middleware

`runtime/middleware.py` is the main runtime enforcement unit.

## Responsibility

- Build context from authenticated request state.
- Validate/activate impersonation roles (admin-only).
- Enforce API decision.
- Enforce rate limits.
- Attach decision artifacts to request state.
- Record usage/session updates.
- Log structured authz/rate-limit/system events.

## Decision Pipeline

1. Skip preflight (`OPTIONS`).
2. If no `request.state.user_data`, pass through.
3. Parse and validate `impersonate_roles`.
4. Build `AuthzContext`.
5. Enforce hard requirement: `touch_user_graph(user_id)` (fail-closed).
6. Evaluate API decision (`check_api_access`).
7. Return `403` on deny.
8. Evaluate rate limit (`require_rate_limit_allowance`).
9. Return `429` on deny/exceedance.
10. Load capabilities from OPA.
11. Call downstream route.
12. On success, persist usage increments.

## Request State Artifacts

Middleware writes:

- `request.state.authz_context`
- `request.state.authz_decision`
- `request.state.authz_rate_limit_decision`
- `request.state.authz_capabilities`

Routes/dependencies should consume these, not recompute authz logic.

## Impersonation Semantics

- Non-admin impersonation requests are rejected and logged.
- Invalid requested roles are ignored and logged.
- Valid admin impersonation overlays effective roles.
- Actor roles remain preserved in context for auditability.

## Failure Behavior

- Context derivation failure -> `500`
- User graph touch failure -> `500` fail-closed
- API deny -> `403` authorization payload
- Rate-limit deny -> `429` authorization payload
- Post-response accounting failure -> non-fatal (best effort)
