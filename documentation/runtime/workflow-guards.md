# Workflow and Agent Guards

## Guard Helpers (`runtime/workflow_guard.py`)

Two explicit fail-closed guard functions:

- `require_workflow_node_access(policy_engine, context, node_id)`
- `require_automation_agent_access(policy_engine, context, agent_id)`

Behavior:

- Evaluate policy through `PolicyEngine`.
- Emit structured decision audit event.
- Raise `HTTPException(403)` with standard authz deny payload on deny.

## Wrapper Strategy (`runtime/workflow_wrapper.py`)

The wrapper layer allows workflow-level policy enforcement without deeply coupling authz code to node implementations.

Provided types:

- `WorkflowNodeGuard` protocol
- `NoopWorkflowNodeGuard`
- `OpaWorkflowNodeGuard`

`OpaWorkflowNodeGuard.wrap(...)` behavior:

- For selected `guarded_nodes`, runs workflow node access check before invoking runnable.
- If node denied (`403`), logs `workflow_step_skipped_by_policy` and returns unchanged state.
- Annotates state with `authz_skipped_workflow_steps`.
- Re-raises non-403 HTTP errors.

This gives policy-aware orchestration while allowing a non-fatal skip path when desired by workflow strategy.

## Design Rationale

- Guard functions keep policy enforcement explicit and reusable.
- Wrapper pattern keeps workflow nodes decoupled from authz internals.
- Skip-on-deny behavior is isolated in wrapper layer, not hidden in policy engine.
