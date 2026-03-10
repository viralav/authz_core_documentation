# Walkthrough: `audit/logger.py`

## Why this file exists

Centralized structured authz logging with no runtime coupling risk.

## Read in this order

1. `_now_iso`, `_to_sorted_list`
2. `_emit(payload)`
3. `log_authz_decision_event`
4. `log_rate_limit_event`
5. `log_authz_system_event`

## Logging model

- Every function builds a dictionary payload.
- `_emit` writes one JSON line with prefix `AUTHZ_AUDIT`.
- exceptions in logging are swallowed intentionally.

## Event categories

- decision events (`authz_decision`)
- rate-limit events (`authz_rate_limit`)
- system events (`authz_system`)

## Operational use

- quickly filter by `event_name`, `decision_type`, `allowed`, `path`, or `user_id`.
- correlate with request ids when provided by policy/runtime.
