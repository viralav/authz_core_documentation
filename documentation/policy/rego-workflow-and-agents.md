# Rego: Workflow Nodes and Automation Agents

## Workflow Nodes (`workflow_nodes.rego`)

Package: `phoenix.workflow_nodes`

Primary logic:

- Resolve all workflow step configs matching `input.resource.node_id` from:
  - `cfg.agents.workflow_steps`
- Build merged sets:
  - `enabled_for_roles`
  - `disabled_for_roles`
- Allow when:
  - there is at least one matching step
  - no disabled role hit
  - at least one enabled role hit

Fallback logic:

- If no matching step configs, fallback to legacy `cfg.workflow_nodes.rules[node_id]` with min-level check.

Output:

- `node_decision` with `allow`, `reason`, `node_id`, `effective_roles`.

## Automation Agents (`automation_agents.rego`)

Package: `phoenix.automation_agents`

Primary logic:

- Access policy from `cfg.agents.access[agent_id]`.
- Allow when:
  - role intersects enabled set
  - role does not intersect disabled set

Fallback logic:

- If no access record exists, fallback to legacy `cfg.automation_agents.rules[agent_id]` min-level check.

Output:

- `agent_decision` with `allow`, `reason`, `agent_id`, `effective_roles`.

## Runtime Integration

- Node decision enforced by workflow guard/wrapper.
- Agent decision enforced on automation invoke paths.
