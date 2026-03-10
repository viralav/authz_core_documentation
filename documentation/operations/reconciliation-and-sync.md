# Reconciliation and Sync Operations

## Main Components

- `data/builder.py`: composes full OPA config doc.
- `data/sync.py`: pushes config doc to OPA.
- `data/reconciler.py`: orchestration for one-shot and periodic sync.
- `config/route_modules/common.py`: route-level sync helper.
- `config/ops_routes.py`: operational status + manual reconcile endpoints.

## Startup Behavior

- Startup hook in `integration/bootstrap.py` calls:
  - `reconcile_once(reason="startup", fail_closed=True)`
- Any startup sync failure is propagated and blocks app startup.

## Periodic Behavior

- Reconciler background loop starts when interval > 0.
- Loop calls `reconcile_once(reason="periodic_reconcile", fail_closed=False)`.
- Failures are logged and tracked in reconciler status, but do not crash running app.

## Status Fields (`AuthzReconciler.get_status()`)

- `running`
- `last_success_at`
- `last_failure_at`
- `last_error`
- `last_reason`

## Ops Endpoints

Under `/api/admin/authorization/ops`:

- `GET /sync/status` -> current reconcile status + config.
- `POST /sync/reconcile` -> manual reconcile trigger.

## OPA Snapshot Location

Config snapshot is written to:
- `PUT /v1/data/phoenix/config` on OPA.

So OPA stores the current synced document under `data.phoenix.config`.
