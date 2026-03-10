# Endpoint Catalog

## User

- `GET /api/user/capabilities`

## Admin Authorization Config

Base: `/api/admin/authorization`

- Summary/version/init:
  - `GET /summary`
  - `GET /version`
  - `POST /initialize`
- Roles:
  - `GET /roles`
  - `GET /roles/{role_id}`
  - `POST /roles`
  - `PATCH /roles/{role_id}`
  - `DELETE /roles/{role_id}`
- Features:
  - `GET /features`
  - `POST /features`
  - `PUT /features/{feature_id}`
  - `DELETE /features/{feature_id}`
- UI visibility:
  - `GET /ui-visibility`
  - `POST /ui-visibility`
  - `PUT /ui-visibility/{ui_id}`
  - `DELETE /ui-visibility/{ui_id}`
- Usage limits:
  - `GET /limits/{role_id}`
  - `PUT /limits/{role_id}`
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
- Import/export:
  - `GET /export/opa`
  - `GET /export/download`
  - `POST /import`
- Agents:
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
- MCP:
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

## Admin Ops

Base: `/api/admin/authorization/ops`

- `GET /sync/status`
- `POST /sync/reconcile`
