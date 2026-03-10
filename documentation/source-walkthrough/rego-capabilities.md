# Walkthrough: `rego/capabilities.rego`

## Why this file exists

Projects frontend-facing capabilities and limits from effective roles and overrides.

## Read in this order

1. base role grants (`feature_enabled`, `ui_enabled`)
2. override grant rules (`feature_overridden_enabled`, `ui_overridden_enabled`)
3. explicit boolean projections (`feature_is_enabled`, `ui_is_visible`)
4. aggregate `features` and `ui` maps
5. limits logic and `user_capabilities` object

## Important semantics

- Override behavior is grant-only and validity-aware.
- Output booleans are explicit true/false for stable frontend contracts.
- Limits use by-role map with defaults fallback.
- Most restrictive limit wins across effective roles.

## Drift prevention note

Keep limits logic aligned with `rego/rate_limits.rego` and runtime enforcement expectations.
