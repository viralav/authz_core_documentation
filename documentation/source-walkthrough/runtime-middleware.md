# Walkthrough: `runtime/middleware.py`

## Why this file exists

This is the runtime enforcement pipeline for HTTP requests.

## Read in this order

1. helpers (`_as_non_negative_int`, `_extract_session_id`, impersonation parsers)
2. constructor (`__init__`)
3. `dispatch(...)` in full sequence

## Dispatch sequence map

```mermaid
flowchart TD
    A[request enters middleware] --> B{OPTIONS?}
    B -- yes --> Z[pass through]
    B -- no --> C{user_data exists?}
    C -- no --> Z
    C -- yes --> D[parse + validate impersonation]
    D --> E[build AuthzContext]
    E --> F[touch_user_graph fail-closed]
    F --> G[check_api_access]
    G --> H{allowed?}
    H -- no --> R403[return 403]
    H -- yes --> I[session open/touch]
    I --> J[require_rate_limit_allowance]
    J --> K{allowed?}
    K -- no --> R429[return 429]
    K -- yes --> L[get_user_capabilities]
    L --> M[call downstream handler]
    M --> N{response < 400?}
    N -- yes --> O[record usage increments]
    N -- no --> P[skip increment]
    O --> Q[optional logout session close]
    P --> Q
    Q --> S[return response]
```

## What to pay attention to

- Impersonation role validation against configured roles.
- actor role vs effective role handling.
- fail-closed user graph touch.
- deny payload shape consistency.
- best-effort behavior for non-critical updates (edge sync and usage write failures).

## Safe extension points

- add new request-scoped telemetry fields
- add additional system audit events
- add new usage counters via `request.state.authz_rate_limit_usage`

Do not add route-specific authorization logic here.
