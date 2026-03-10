# Request and Sync Lifecycles

## Runtime Request Authorization Lifecycle

```mermaid
sequenceDiagram
    participant Client
    participant App as FastAPI
    participant MW as AuthzMiddleware
    participant PE as PolicyEngine
    participant OPA
    participant Store as RateLimitStore/SessionTracker
    participant Route

    Client->>App: HTTP request + bearer auth
    App->>MW: request (with request.state.user_data)
    MW->>MW: AuthzContext.from_request_state(...)
    MW->>MW: touch_user_graph(user_id) (fail-closed)
    MW->>PE: check_api_access(context)
    PE->>OPA: query phoenix/api/api_decision
    OPA-->>PE: allow/deny + reason + effective_roles
    PE-->>MW: AuthzDecision

    alt denied
      MW-->>Client: 403 {detail,error,request_id}
    else allowed
      MW->>PE: check_rate_limit(context)
      PE->>OPA: query phoenix/rate_limits/rate_limit_decision
      MW->>Store: load usage + active sessions
      alt exceeds limits
        MW-->>Client: 429 authorization_denied
      else allowed
        MW->>PE: get_user_capabilities(context)
        PE->>OPA: query phoenix/capabilities/user_capabilities
        MW->>Route: call_next(request)
        Route-->>MW: response
        MW->>Store: record usage deltas (best effort)
        MW-->>Client: response
      end
    end
```

## Startup + Periodic Reconciliation Lifecycle

```mermaid
sequenceDiagram
    participant Boot as mount_authz startup hook
    participant Rec as AuthzReconciler
    participant Svc as AuthzConfigService
    participant Build as build_opa_config_document
    participant OPA as OPA Data API
    participant Edge as sync_graph_edges

    Boot->>Rec: reconcile_once(reason=startup, fail_closed=true)
    Rec->>Svc: create service + repository
    Rec->>Build: build document from config slices
    Rec->>OPA: PUT /v1/data/phoenix/config
    Rec->>Edge: optional non-blocking projection sync
    Note over Boot: startup fails if OPA sync fails

    loop every interval_seconds
      Rec->>Build: rebuild config snapshot
      Rec->>OPA: sync (best effort for periodic)
      Rec->>Edge: optional projection sync
    end
```

## Workflow and Agent Guard Lifecycle

- Workflow nodes use `require_workflow_node_access(...)` from `runtime/workflow_guard.py`.
- Wrapper strategy in `runtime/workflow_wrapper.py` can convert workflow-node `403` into a **non-fatal skip** with structured audit logging (`workflow_step_skipped_by_policy`).
- Automation agent invocations use `require_automation_agent_access(...)` to enforce agent decision.

## Important Runtime Invariants

- Missing context/decision in dependencies is treated as server error (`500`) because middleware state is required.
- If OPA decision payload is missing, policy engine returns deny-style conservative defaults.
- Session open/close and usage increments are runtime-backed; policy returns limits, runtime validates projected usage.
