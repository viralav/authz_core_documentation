# Rego: Rate Limits (`rate_limits.rego`)

Package: `phoenix.rate_limits`

## Purpose

Provide policy-side limit selection payload. Runtime enforces actual usage comparisons.

## Data Used

- `rbac.effective_roles`
- `cfg.usage_limits.defaults`
- `cfg.usage_limits.by_role`

## Behavior

- `role_limits(role_id)` resolves role-specific limits with default fallback.
- Final `limits` are most restrictive (`min`) across effective roles.
- If no effective roles, fallback to defaults.

Decision output:

- `allow`
- `reason`
- `effective_roles`
- `limits`
- `usage` (default structure; runtime provides real usage values)
- `request_id`

## Runtime Coupling

`runtime/rate_limiter.py` consumes this policy decision and applies projected-usage checks against persisted counters. This split is intentional:

- policy decides *what* limits apply
- runtime decides *whether current/projected usage exceeds those limits*
