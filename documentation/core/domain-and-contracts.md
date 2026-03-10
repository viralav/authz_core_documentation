# Domain and Contracts

## Domain Models

## `domain/context.py` - `AuthzContext`

Responsibility:
- Canonicalize request identity + request metadata into one policy input object.

Key fields:
- `user_id`, `user_email`, `user_name`
- `roles` (effective roles, can be impersonated roles)
- `actor_roles` (actual roles from identity)
- `is_impersonating`
- `groups`, `repositories`
- `path`, `method`

Key behavior:
- `from_request_state(...)` derives canonical identity via `services.user_service.get_user_info`.
- Supports impersonation overlays while preserving original actor roles.
- `to_opa_input()` emits the stable OPA input shape:
  - `subject`
  - `request`
  - `resource`

## `domain/decision.py` - `AuthzDecision`

Responsibility:
- Normalize decision payload from policy layer into route/middleware-friendly object.

Fields:
- `allowed`
- `reason`
- `effective_roles`
- `allowed_repositories`
- `request_id`

Helper:
- `to_error_payload()` -> `{detail, error: "authorization_denied", request_id}`.

## Frontend-Facing Contracts (`domain/contracts.py`)

- `UserCapabilitiesResponse`:
  - `user`
  - `features`
  - `ui`
  - `limits`
  - `repositories`
  - `policyVersion`
  - impersonation metadata (`isImpersonating`, `impersonatedRoles`)

- `AuthorizationErrorResponse`:
  - `detail`
  - `error`
  - `request_id`

These are the final contract boundary for `/api/user/capabilities` and deny payload parity.

## Config API Contracts (`config/contracts.py` and `config/contract_models/*`)

The admin control plane contracts are composed from focused model files:

- `role_models.py`
- `feature_models.py`
- `ui_models.py`
- `limits_models.py`
- `mapping_override_models.py`
- `agent_models.py`
- `mcp_models.py`
- `import_export_models.py`
- `summary_models.py`

This split keeps contract evolution scoped to one domain at a time.
