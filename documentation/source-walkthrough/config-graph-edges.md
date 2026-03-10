# Walkthrough: `config/graph_edges.py`

## Why this file exists

Maintains derived graph relationships for observability/analytics without changing policy source of truth.

## Read in this order

1. projection query list (`_EDGE_PROJECTION_QUERIES`)
2. fingerprint helpers
3. projection state read/write helpers
4. `sync_graph_edges(...)`

## Main mechanics

- Builds deterministic fingerprint of full config doc (`sha256` over canonical JSON).
- Reads last projection state from `AuthzProjectionState`.
- Skips projection when fingerprint unchanged (with optional interval gating).
- If projection runs:
  - executes all projection queries (delete old rels, rebuild from node props)
  - writes new projection state and timestamp.

## Projection families covered

- feature/UI role edges
- group mapping and override edges
- role-to-rule capability projections
- agent and MCP access/step relationships
- user-to-override derivation via `override.user_ids`

## Caution

- This layer is non-authoritative for decisions; Rego reads config document.
- Keep projection queries idempotent and safe for repeated execution.
