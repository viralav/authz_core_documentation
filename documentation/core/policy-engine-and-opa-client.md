# Policy Engine and OPA Client

## OPA Client (`policy/opa_client.py`)

`OPAClient` is a thin async wrapper over OPA Data API:

- Base URL configurable (for containerized setups commonly `http://opa:8181`).
- Query method posts to `/v1/data/{package}` with payload `{"input": ...}`.
- Returns `result` object on success.
- Returns `None` when client is disabled.
- Raises wrapped exception on transport/query failure.

## Package Constants (`policy/packages.py`)

Central policy query targets:

- `phoenix/api/api_decision`
- `phoenix/capabilities/user_capabilities`
- `phoenix/workflow_nodes/node_decision`
- `phoenix/automation_agents/agent_decision`
- `phoenix/rate_limits/rate_limit_decision`

## Policy Engine (`policy/engine.py`)

`PolicyEngine` maps raw OPA `result` payloads into typed runtime outputs.

Methods:

- `check_api_access(context) -> AuthzDecision`
- `get_user_capabilities(context) -> dict`
- `check_workflow_node_access(context, node_id) -> AuthzDecision`
- `check_automation_agent_access(context, agent_id) -> AuthzDecision`
- `check_rate_limit(context) -> dict`

Conservative behavior:

- Missing/empty OPA result returns deny-style defaults.
- Rate-limit defaults return zeroed limits/usage and denied outcome.
- Effective roles fall back to context roles when not provided by OPA.

## Design Notes

- Engine stays domain-focused; it does not know route internals.
- Enforcement semantics live in middleware/guards, not inside the engine.
- Engine output shapes are intentionally stable so downstream modules can remain simple.
