# Troubleshooting Guide

## OPA Sync Fails on Startup

Symptoms:
- app fails during startup with OPA sync error.

Checks:
- OPA reachable from app container (`opa` host in container network, not `localhost`).
- policy bundles mounted to OPA correctly.
- Rego compiles without unsafe/type errors.
- `Config.OPA_URL` points to correct environment target.

## Decisions Missing or Unexpected Denies

Checks:
- confirm `data.phoenix.config` exists in OPA and has expected slices.
- confirm middleware sets `request.state.authz_context` and `authz_decision`.
- confirm `rbac.effective_roles` expected from direct/group/override sources.

## Neo4j Property Warnings

If `UnknownPropertyKeyWarning` appears:

- ensure read queries use `properties(n)["field"]` + `coalesce` patterns for optional fields.
- ensure startup backfill (`_backfill_legacy_optional_properties`) has run.

## Workflow Step Causes App Errors

Expected behavior with wrapper strategy:

- deny in guarded node should be logged and step skipped when wrapper is used.
- verify workflow uses `OpaWorkflowNodeGuard` wrapper, not only direct guard helper.

## Rate-Limit Drift

Checks:
- compare `capabilities.rego` limits logic with `rate_limits.rego` logic.
- ensure both use by-role + defaults fallback and "most restrictive wins" behavior.
- confirm runtime store returns counters with expected keys.

## Admin Impersonation Not Reflecting Expected Access

Checks:
- requester has admin role in actor roles.
- requested roles are valid configured role IDs.
- context includes `is_impersonating=true` and effective roles overwritten.
- frontend reads capabilities from backend response and not stale local mocks.
