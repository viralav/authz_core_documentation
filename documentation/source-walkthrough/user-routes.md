# Walkthrough: `user/routes.py`

## Why this file exists

Exposes `/api/user/capabilities` with stable frontend contract.

## Read in this order

1. helper `_sorted_roles`
2. helper `_build_user_info`
3. helper `_fallback_capabilities`
4. `get_user_capabilities(...)`

## Key behavior

- reads context and decision from dependencies.
- prefers middleware-provided OPA capabilities payload.
- if capabilities missing:
  - returns conservative fallback with disabled features/UI and zero limits.
- preserves impersonation fields:
  - `actualRoles` from actor roles
  - `isImpersonating`
  - `impersonatedRoles`

## Why this matters

This route is the frontend's central capability gate input; contract stability is critical.
