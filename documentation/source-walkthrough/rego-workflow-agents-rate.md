# Walkthrough: `workflow_nodes.rego`, `automation_agents.rego`, `rate_limits.rego`

## Workflow Nodes (`workflow_nodes.rego`)

Read order:

1. defaults and aliases
2. `matching_steps`
3. enabled/disabled role set derivation
4. primary decision path
5. legacy fallback path
6. `node_decision` output

Key point:
- prefers modern `cfg.agents.workflow_steps`; falls back to legacy node rules when no step config exists.

## Automation Agents (`automation_agents.rego`)

Read order:

1. defaults and aliases
2. access record lookup (`cfg.agents.access[agent_id]`)
3. enabled/disabled role checks
4. primary decision path
5. legacy fallback path
6. `agent_decision` output

Key point:
- same "new config first, legacy fallback second" strategy.

## Rate Limits (`rate_limits.rego`)

Read order:

1. defaults
2. effective roles list
3. `role_limits(role_id)` helper
4. limits aggregation
5. decision object

Key point:
- policy provides selected limits; runtime performs projected-usage enforcement.
