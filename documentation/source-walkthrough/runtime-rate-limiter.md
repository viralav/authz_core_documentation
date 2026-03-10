# Walkthrough: `runtime/rate_limiter.py`

## Why this file exists

Applies runtime projected-usage checks against policy-provided limits.

## Read in this order

1. protocol contracts (`RateLimitStoreLike`, `RateLimitWritableStoreLike`)
2. helper functions (`_as_non_negative_int`, `_is_exceeded`)
3. `require_rate_limit_allowance(...)`
4. `record_rate_limit_consumption(...)`

## `require_rate_limit_allowance(...)` explained

- queries policy engine for rate-limit decision.
- if policy says not allowed -> immediate `429`.
- reads current daily usage + active sessions from store.
- normalizes limits and usage fields.
- computes projected usage.
- for each limit category, checks exceedance:
  - daily requests
  - KG calls
  - retrieval passes
  - concurrent sessions
- on exceedance -> `429`.
- on success -> returns enriched decision with `limits`, `usage`, `projected_usage`.

## `record_rate_limit_consumption(...)` explained

- increments usage counters in backing store.
- used post-response on successful requests.

## Caution

- this file enforces, it does not decide role limits (policy does).
- keep key names aligned across policy output, middleware usage delta, and store fields.
