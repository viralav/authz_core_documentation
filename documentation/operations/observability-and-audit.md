# Observability and Audit

## Audit Logger (`audit/logger.py`)

Structured event helper functions:

- `log_authz_decision_event(...)`
- `log_rate_limit_event(...)`
- `log_authz_system_event(...)`

All events are emitted with prefix `AUTHZ_AUDIT` and JSON payload.

## Event Categories

- `authz_decision`
  - includes decision type (`api`, `workflow`, `agent`), allow flag, reason, roles, request id
- `authz_rate_limit`
  - includes limits/usage/projection when available
- `authz_system`
  - includes lifecycle/failure events (context build failures, impersonation rejections, etc.)

## Logging Safety

- Audit logging is non-blocking by design.
- Emission exceptions are swallowed to avoid affecting request outcomes.

## High-Value Runtime Events

- impersonation activated/rejected/invalid
- context build failed
- authz user graph touch failed
- workflow step skipped by policy
- rate-limit deny and enforcement failures

## Practical Usage

- Track deny spikes by endpoint and role.
- Verify impersonation correctness by comparing `actor_roles` vs effective roles.
- Validate step-skip behavior in workflow runs without crashing pipeline.
