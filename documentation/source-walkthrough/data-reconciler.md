# Walkthrough: `data/reconciler.py`

## Why this file exists

Coordinates one-shot and periodic OPA synchronization.

## Read in this order

1. `_now_iso()`
2. `AuthzReconciler.__init__`
3. `reconcile_once(...)`
4. `start(...)`
5. `stop(...)`
6. `get_status()`

## `reconcile_once(...)` explained

- lock to avoid overlapping reconcile writes.
- instantiate repository + service.
- build config document.
- sync to OPA via injected sync function.
- optionally run `sync_graph_edges(...)` if enabled.
- on success: update success status.
- on failure:
  - record failure status and error text
  - re-raise only when `fail_closed=True`.

## `start(...)` explained

- no-op if interval <= 0.
- no-op if already running.
- creates periodic loop task:
  - reconcile with `fail_closed=False`
  - sleep on interval unless stop event set.

## `stop(...)` explained

- sets stop flag, cancels running task, handles cancellation cleanly.

## Operational meaning

- startup uses fail-closed reconcile.
- periodic loop provides eventual consistency without taking app down on transient failures.
