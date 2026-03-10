# Walkthrough: `policy/engine.py`

## Why this file exists

Central adapter from OPA query responses into typed runtime decisions.

## Read in this order

1. package constants imports
2. `check_api_access`
3. `get_user_capabilities`
4. workflow and agent checks
5. rate-limit check

## Method explanation

- `check_api_access(context)`
  - queries `phoenix/api/api_decision`
  - if no result, returns denied `AuthzDecision` with safe defaults
  - otherwise maps allow/reason/effective roles/request id.

- `get_user_capabilities(context)`
  - queries capabilities package and returns dict or `{}`.

- `check_workflow_node_access(context, node_id)`
  - adds `resource.node_id` into payload before query
  - returns `AuthzDecision`.

- `check_automation_agent_access(context, agent_id)`
  - adds `resource.agent_id` into payload
  - returns `AuthzDecision`.

- `check_rate_limit(context)`
  - queries rate-limit package
  - normalizes output with default limits/usage and allow flag.

## Caution

- This file should not know HTTP status codes; it returns decision data.
- Enforce behavior in middleware/guard layers only.
