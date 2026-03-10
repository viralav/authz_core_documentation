# Rego File Reference and Future Work

This section documents each policy file's existence and practical extension roadmap.

## Rego files

- `rego/rbac.rego`
  - existence: canonical effective role computation (`direct + group + override + default fallback`).
  - consumed by: all decision packages.

- `rego/api.rego`
  - existence: path-level API authorization decision.
  - consumed by: middleware API check.

- `rego/capabilities.rego`
  - existence: frontend capability projection (`features`, `ui`, `limits`, `policyVersion`).
  - consumed by: `/api/user/capabilities`.

- `rego/workflow_nodes.rego`
  - existence: workflow-node access decision (new step config + legacy fallback).
  - consumed by: workflow guards/wrappers.

- `rego/automation_agents.rego`
  - existence: automation-agent invoke decision (new access config + legacy fallback).
  - consumed by: agent invocation guards.

- `rego/rate_limits.rego`
  - existence: role-based limits selection payload.
  - consumed by: runtime projected-usage enforcement.

## Policy test files

- `rego/rbac_s2_test.rego`
- `rego/s3_downstream_enforcement_test.rego`
- `rego/api_agents_access_test.rego`
- `rego/capabilities_overrides_test.rego`
- `rego/capabilities_rate_limit_alignment_test.rego`
- `rego/workflow_nodes_access_test.rego`
- `rego/automation_agent_access_test.rego`

Existence:
- protect against regressions in critical policy semantics and package compatibility.

## Future Work (recommended)

## 1) Policy governance
- add policy changelog metadata under config versioning.
- enforce CI checks for package output schema stability.

## 2) Method-aware API rules
- extend `api.path_rules` with HTTP method lists where needed.
- keep backward-compatible defaults for existing prefix-only semantics.

## 3) Stronger explainability
- add optional decision trace metadata payload for admin debugging endpoints.
- keep user-facing error payload unchanged.

## 4) Reconciliation hardening
- add metrics counters for startup sync latency/failure classes.
- optionally add retry strategy before startup fail-close in controlled environments.

## 5) Rate-limit evolution
- extend runtime usage model for per-feature/per-agent counters.
- preserve current role-limit selection model unless contract explicitly changes.

## 6) Documentation quality automation
- generate symbol reference docs from AST in CI for drift detection.
- compare generated signature inventory against this manual reference set.
