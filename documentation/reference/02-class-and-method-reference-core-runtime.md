# Class and Method Reference: Core + Runtime

This section explains each class/method existence for core runtime modules.

## `domain/context.py`

## Class: `AuthzContext`

Why it exists:
- Standardize request identity and request metadata before policy evaluation.

Methods:
- `from_request_state(...)`
  - exists to derive a canonical context from auth middleware state and optionally overlay validated impersonation roles.
- `to_opa_input()`
  - exists to convert context into OPA input schema with stable keys (`subject`, `request`, `resource`).

## `domain/decision.py`

## Class: `AuthzDecision`

Why it exists:
- Carry normalized policy outcomes through middleware/routes without leaking raw OPA shape everywhere.

Methods:
- `to_error_payload()`
  - exists to preserve deny response contract consistency (`detail`, `error`, `request_id`).

## `policy/opa_client.py`

## Class: `OPAClient`

Why it exists:
- Encapsulate async HTTP calls to OPA Data API with enable flag and timeout.

Methods:
- `__init__(opa_url, enabled, timeout)`
  - sets transport and behavior flags.
- `query(package, payload)`
  - executes OPA data query (`/v1/data/{package}`).
- `aclose()`
  - cleanly closes async HTTP client resources.

## `policy/engine.py`

## Class: `PolicyEngine`

Why it exists:
- Translate raw OPA results into typed decisions and defensive defaults.

Methods:
- `__init__(opa_client)`
  - binds client dependency.
- `check_api_access(context)`
  - evaluates path-level access and returns `AuthzDecision`.
- `get_user_capabilities(context)`
  - returns capability map for frontend contract response.
- `check_workflow_node_access(context, node_id)`
  - evaluates workflow node authorization.
- `check_automation_agent_access(context, agent_id)`
  - evaluates automation agent authorization.
- `check_rate_limit(context)`
  - returns normalized allow/reason/limits/usage payload for runtime enforcement.

## `runtime/middleware.py`

Top-level helpers:
- `_as_non_negative_int(value, default)`
  - safe integer parsing for usage counters.
- `_extract_session_id(request, user_data)`
  - normalizes session id extraction from header/query/user data.
- `_parse_impersonate_roles(raw_roles)`
  - parses comma-separated role query param.
- `_validate_impersonation_roles(service, requested_roles)`
  - validates requested impersonation role IDs against configured role catalog.

## Class: `AuthzMiddleware`

Why it exists:
- Central HTTP authorization and rate-limit enforcement pipeline.

Methods:
- `__init__(app, policy_engine, rate_limit_store, session_tracker)`
  - wires dependencies and safe defaults.
- `dispatch(request, call_next)`
  - complete request enforcement lifecycle:
    - build context
    - enforce API decision
    - enforce limits
    - attach context/decision/capabilities
    - update usage/session state
    - emit structured audit events.

## `runtime/workflow_guard.py`

Methods:
- `require_workflow_node_access(...)`
  - fail-closed workflow guard helper; raises `403` on deny.
- `require_automation_agent_access(...)`
  - fail-closed automation guard helper; raises `403` on deny.

Why they exist:
- keep resource guards explicit and reusable outside middleware.

## `runtime/workflow_wrapper.py`

## Class: `WorkflowNodeGuard` (Protocol)

Why it exists:
- declare standard guard-wrapper interface for workflow runnables.

Method:
- `wrap(node_id, runnable)`

## Class: `NoopWorkflowNodeGuard`

Why it exists:
- allow strategy-based no-enforcement mode without branching at call sites.

Method:
- `wrap(node_id, runnable)` returns runnable unchanged.

## Class: `OpaWorkflowNodeGuard`

Why it exists:
- apply OPA workflow-node authorization via wrapper pattern.

Methods:
- `__init__(policy_engine, context, guarded_nodes)`
  - binds dependencies and optional node filter.
- `wrap(node_id, runnable)`
  - wraps runnable with pre-check; on deny may convert to skip behavior with audit logging.

## `runtime/rate_limiter.py`

## Protocol: `RateLimitStoreLike`

Why it exists:
- define minimal store read contract required for rate-limit prechecks.

Methods:
- `get_daily_usage(user_id, day_key)`
- `count_active_sessions(user_id)`

## Protocol: `RateLimitWritableStoreLike`

Why it exists:
- extend read contract with writeback API.

Method:
- `increment_daily_usage(...)`

Top-level helpers:
- `_as_non_negative_int(value, default)`
- `_is_exceeded(limit, projected)`

Top-level flow methods:
- `require_rate_limit_allowance(...)`
  - computes projected usage and raises `429` on violations.
- `record_rate_limit_consumption(...)`
  - persists accepted usage increments.

## `runtime/rate_limit_store.py`

## Class: `RateLimitStore(AuthzRepositoryBase)`

Why it exists:
- persist and query runtime usage/session counters in Neo4j.

Methods:
- `_today_key()`: day partition key generator.
- `_now_iso()`: timestamp helper.
- `get_daily_usage(...)`: load usage counters.
- `increment_daily_usage(...)`: increment usage counters.
- `touch_session(...)`: mark/open active session.
- `close_session(...)`: close session.
- `count_active_sessions(...)`: active session count.
- `is_session_active(...)`: active flag lookup.

## `runtime/session_tracker.py`

## Class: `SessionTracker`

Why it exists:
- small session lifecycle service over store methods.

Methods:
- `__init__(store)`
- `is_active(user_id, session_id)`
- `open_or_touch(user_id, session_id)`
- `close(user_id, session_id)`
