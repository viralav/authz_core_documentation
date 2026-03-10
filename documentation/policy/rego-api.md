# Rego: API Authorization (`api.rego`)

Package: `phoenix.api`

## Purpose

Authorize HTTP path access using:

- public path allow list
- prefix-based path rules with minimum role-level threshold

## Config Data Used

- `cfg.api.public_paths`
- `cfg.api.path_rules` (each with `prefix`, `min_level`)

## Rule Logic

- `allow` when path is in public paths.
- `allow` when any path rule prefix matches and `rbac.min_role_level <= rule.min_level`.
- otherwise deny.

Reason values:

- `"Public endpoint"` for public path grant
- `"Access granted by path rule"` for rule-driven grant
- default deny reason otherwise

Output object:

- `allow`
- `reason`
- `effective_roles`
- `allowed_repositories` (pass-through from input resource repositories)

## Notes

- Uses prefix matching (`startswith`) by design.
- Path and threshold values come from config sync document, not from Python constants.
