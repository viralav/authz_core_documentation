# Walkthrough: `rego/api.rego`

## Why this file exists

Produces API access decision from path rules and RBAC level.

## Read in this order

1. defaults
2. config aliases (`public_paths`, `path_rules`)
3. allow rules
4. reason rules
5. decision object

## Rule reading guide

- first allow path: exact match in public path list.
- second allow path: prefix rule hit + role level threshold.
- reason set to either public or path-rule grant.
- exports decision object consumed by `PolicyEngine`.

## Extension notes

- keep path policy values in config data (not hardcoded in rego).
- if method-aware authorization is needed, add method fields into config and conditions here.
