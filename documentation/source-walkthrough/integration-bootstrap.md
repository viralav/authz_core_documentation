# Walkthrough: `integration/bootstrap.py`

## Why this file exists

This is the single integration seam that mounts authz into FastAPI.

## Read in this order

1. imports (what pieces are wired)
2. `mount_authz(...)` signature (config knobs)
3. policy engine creation
4. middleware + router mounting
5. startup hook
6. shutdown hook

## Line-by-line intent blocks

- **Engine wiring**
  - `PolicyEngine(OPAClient(...))` creates decision adapter.
- **Middleware registration**
  - `app.add_middleware(AuthzMiddleware, policy_engine=...)`.
- **Router registration**
  - mounts user route + admin config route + ops route.
- **Reconciler state**
  - stores reconciler and interval flags under `app.state`.
- **Startup hook**
  - if authz enabled:
    - strict one-time reconcile (`fail_closed=True`)
    - start periodic loop.
- **Shutdown hook**
  - stop periodic reconcile task.

## Extension points

- Add more authz-related routers here only if they are module-owned.
- Keep this file thin; do not add business policy logic here.
