# Walkthrough: `runtime/workflow_guard.py` and `runtime/workflow_wrapper.py`

## Why these files exist

- `workflow_guard.py`: strict guard helpers that raise on deny.
- `workflow_wrapper.py`: wrapper strategy around runnables, including skip-on-deny behavior.

## `workflow_guard.py` walkthrough

- `require_workflow_node_access(...)`
  - query workflow decision from policy engine
  - log decision event
  - raise `403` on deny

- `require_automation_agent_access(...)`
  - same pattern for automation agent decisions

## `workflow_wrapper.py` walkthrough

- `WorkflowNodeGuard` protocol defines expected `wrap(...)`.
- `NoopWorkflowNodeGuard` returns runnable unchanged.
- `OpaWorkflowNodeGuard`:
  - applies guard only for configured nodes (if filter set)
  - in wrapped runnable:
    - calls `require_workflow_node_access`
    - catches `403`:
      - logs `workflow_step_skipped_by_policy`
      - annotates state with `authz_skipped_workflow_steps`
      - returns state unchanged
    - non-403 errors are re-raised
    - on allow: invokes wrapped runnable

## Design value

- strict guard behavior and skip behavior are both explicit.
- policy checks can be injected without polluting node implementation logic.
