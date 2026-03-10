# Walkthrough: `domain/context.py`

## Why this file exists

Transforms request identity + request metadata into one normalized policy input object.

## Read in this order

1. model fields on `AuthzContext`
2. `from_request_state(...)`
3. `to_opa_input()`

## Key field semantics

- `roles`: effective roles used for policy checks (can be impersonated roles).
- `actor_roles`: original user roles from auth claims.
- `is_impersonating`: explicit mode flag.
- `groups`: raw group memberships for mapping-based role grants.
- `repositories`: resource scope passed to policy.

## `from_request_state(...)` explained

- collects groups/roles/repositories from `user_data`.
- derives canonical persisted identity via `get_user_info(...)`.
- validates that persisted user id is present.
- if impersonation is active and approved:
  - overlays `roles` with impersonated role set.
  - keeps `actor_roles` untouched.
- returns normalized model with uppercase method.

## `to_opa_input()` explained

Builds stable OPA input object:

- `subject`: id/email/name/roles/actor_roles/is_impersonating/groups
- `request`: path/method
- `resource`: repositories

## Caution

- Any identity logic drift here affects every policy decision.
- Keep this file free of policy decisions; it should only normalize context.
