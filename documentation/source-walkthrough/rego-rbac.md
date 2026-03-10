# Walkthrough: `rego/rbac.rego`

## Why this file exists

Defines effective role resolution logic that all other policies depend on.

## Read in this order

1. defaults and config alias
2. `direct_roles`
3. `group_roles`
4. `override_roles`
5. effective union and fallback
6. helpers (`has_role`, `min_role_level`, validity windows)

## Important semantics

- effective roles are union of:
  - valid direct roles
  - valid group-mapped roles
  - active valid role overrides for subject id
- fallback to configured default role when union is empty.
- lower level number means stronger privilege.

## Extension notes

- New role derivation sources should be added here, not in downstream packages.
- Keep validity checks centralized to avoid drift.
