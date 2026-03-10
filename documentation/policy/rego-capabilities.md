# Rego: Capabilities (`capabilities.rego`)

Package: `phoenix.capabilities`

## Purpose

Project frontend capability payload:

- feature flags
- UI visibility flags
- usage limits
- policy version

## Data Sources

- `cfg.features`
- `cfg.ui_visibility`
- `cfg.overrides` (grant-only overrides for `feature` and `ui`)
- `cfg.usage_limits.defaults`
- `cfg.usage_limits.by_role`
- `rbac.effective_roles`

## Feature and UI Projection

- Base role grants:
  - feature enabled if any effective role in `enabled_for_roles`
  - UI visible if any effective role in `enabled_for_roles`
- Per-user override grants:
  - active + valid + subject in `user_ids`
  - target type matches `feature` or `ui`
- Explicit boolean rules ensure stable true/false output keys.

## Limits Projection

Policy computes role-based limits using:

- `role_limits(role_id)` -> role-specific entry in `by_role`, fallback to defaults.
- Most restrictive wins across effective roles (`min(...)` per limit field).
- If no effective roles, use defaults.

## Output

`user_capabilities`:

- `features`
- `ui`
- `limits`
- `policyVersion`

This output is consumed by `/api/user/capabilities` route response mapping.
