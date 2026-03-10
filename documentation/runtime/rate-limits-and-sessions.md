# Rate Limits and Sessions

## Split of Responsibility

- **Policy (`rego/rate_limits.rego`)**: resolves applicable limits by effective role.
- **Runtime (`runtime/rate_limiter.py`)**: compares projected usage with limits and enforces `429`.
- **Storage (`runtime/rate_limit_store.py`)**: persists daily usage and active session state.
- **Session service (`runtime/session_tracker.py`)**: lifecycle wrapper around store session operations.

## Usage Enforcement Flow

1. `require_rate_limit_allowance(...)` asks policy engine for limit decision.
2. Runtime loads current usage and active session count from store.
3. Runtime computes projected usage (`current + request delta`).
4. Runtime checks each enabled limit:
   - daily requests
   - KG calls
   - retrieval passes
   - concurrent sessions
5. On violation, raises `HTTPException(429)` with standard authz payload.

Convention:
- Limit `<= 0` is treated as disabled/unset by runtime check helper.

## Storage Model

`RateLimitStore` (Neo4j-backed) manages:

- `AuthzDailyUsage` (partitioned by `user_id::YYYY-MM-DD`)
- `AuthzActiveSession` (keyed by `user_id::session_id`)

Operations include:

- `get_daily_usage`
- `increment_daily_usage`
- `touch_session`
- `close_session`
- `count_active_sessions`
- `is_session_active`

## Middleware Hooks

- Opens/touches session before limit checks when `session_id` is present.
- Closes newly-opened session if rate-limit check fails.
- Closes session on logout paths (`/.auth/logout`, `/logout`).
- Records usage only on successful responses (`status_code < 400`).
