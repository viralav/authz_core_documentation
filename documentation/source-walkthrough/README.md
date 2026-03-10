# Source Walkthrough Pack

This folder is a second-pass deep dive that explains key source files in a "read with intent" format.

Each walkthrough includes:

- file purpose
- dependency map
- top-to-bottom reading order
- function/method explanation blocks
- extension and caution notes

## Recommended Walkthrough Order

1. `integration-bootstrap.md`
2. `domain-context.md`
3. `policy-engine.md`
4. `runtime-middleware.md`
5. `runtime-rate-limiter.md`
6. `runtime-workflow-guard-and-wrapper.md`
7. `data-builder.md`
8. `data-reconciler.md`
9. `config-route-common.md`
10. `config-repo-runtime-schema-seed.md`
11. `config-graph-edges.md`
12. `rego-rbac.md`
13. `rego-api.md`
14. `rego-capabilities.md`
15. `rego-workflow-agents-rate.md`
16. `user-routes.md`
17. `audit-logger.md`

## How to Study Fast

- First pass: read only "purpose + flow" for each file.
- Second pass: trace one request end-to-end with middleware + policy + route.
- Third pass: pick one policy package and trace all data fields used from `data.phoenix.config`.
