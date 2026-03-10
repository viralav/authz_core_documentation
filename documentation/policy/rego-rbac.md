# Rego: RBAC (`rbac.rego`)

Package: `phoenix.rbac`

## Purpose

Produce a canonical `effective_roles` set used by all other policy packages.

## Inputs Used

- `input.subject.roles`
- `input.subject.groups`
- `input.subject.id`

## Config Data Used

- `cfg.roles.definitions`
- `cfg.roles.default_role`
- `cfg.group_mappings`
- `cfg.overrides`

## Role Derivation Sources

1. **Direct roles**: subject roles that exist in configured role definitions.
2. **Group-derived roles**:
   - subject group matches mapping `azure_groups`
   - mapping points to valid `role_id`
   - optional validity window passes (`valid_from`, `valid_until`)
3. **Override-derived roles**:
   - override `target_type == "role"`
   - subject id appears in `override.user_ids`
   - `is_active == true`
   - override validity window passes

`effective_roles = direct ∪ group ∪ override`.

Fallback:
- if union is empty, fallback to `{cfg.roles.default_role}`.

## Additional Exports

- `has_role(role_id)`
- `min_role_level`
- validity helper predicates used by other packages:
  - `starts_after_valid_from(obj)`
  - `ends_before_valid_until(obj)`

## Why It Matters

All downstream decisions depend on `effective_roles`; any drift here cascades into API/capability/agent/workflow/rate-limit behavior.
