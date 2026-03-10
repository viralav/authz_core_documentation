# Config Routes: Read and Write Surfaces

Base prefix: `/api/admin/authorization`

## Read Routes (`route_modules/read_routes.py`)

- `GET /summary`
- `GET /version`
- `GET /roles`
- `GET /roles/{role_id}`
- `GET /features`
- `GET /ui-visibility`
- `GET /limits/{role_id}`

## Core Write Routes (`route_modules/write_core_routes.py`)

- `POST /initialize`
- `POST /roles`
- `PATCH /roles/{role_id}`
- `DELETE /roles/{role_id}`
- `POST /features`
- `PUT /features/{feature_id}`
- `DELETE /features/{feature_id}`
- `POST /ui-visibility`
- `PUT /ui-visibility/{ui_id}`
- `DELETE /ui-visibility/{ui_id}`
- `PUT /limits/{role_id}`

## Group/Override Routes (`route_modules/group_override_routes.py`)

- Group mappings:
  - `GET /group-mappings`
  - `POST /group-mappings`
  - `PUT /group-mappings/{mapping_id}`
  - `DELETE /group-mappings/{mapping_id}`
- Overrides:
  - `GET /overrides`
  - `GET /overrides/user/{user_id}`
  - `POST /overrides`
  - `PUT /overrides/{override_id}`
  - `DELETE /overrides/{override_id}`

## Import/Export Routes (`route_modules/import_export_routes.py`)

- `GET /export/opa`
- `GET /export/download`
- `POST /import`

## Agents Routes (`route_modules/agents_routes.py`)

- `GET /agents`
- `GET /agents/summary`
- `GET /agents/{agent_id}`
- `POST /agents`
- `PATCH /agents/{agent_id}`
- `DELETE /agents/{agent_id}`
- `GET /agents/{agent_id}/access`
- `PUT /agents/{agent_id}/access`
- `GET /agents/{agent_id}/steps`
- `PUT /agents/{agent_id}/steps/{step_id}`
- `POST /agents/initialize`

## MCP Routes (`route_modules/mcp_routes.py`)

- `GET /mcp-servers`
- `GET /mcp-servers/summary`
- `GET /mcp-servers/{server_id}`
- `POST /mcp-servers`
- `PATCH /mcp-servers/{server_id}`
- `DELETE /mcp-servers/{server_id}`
- `GET /mcp-servers/{server_id}/access`
- `PUT /mcp-servers/{server_id}/access`
- `GET /mcp-global`
- `PUT /mcp-global`

## Ops Routes (`config/ops_routes.py`, prefix `/api/admin/authorization/ops`)

- `GET /sync/status`
- `POST /sync/reconcile`

## Error Mapping Patterns

Route handlers map service/repository exceptions into HTTP contracts:

- `KeyError` -> `404`
- validation/value errors -> `400`
- sync/reconcile failures -> `502` or propagated fail-closed behavior
