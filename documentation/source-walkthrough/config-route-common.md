# Walkthrough: `config/route_modules/common.py`

## Why this file exists

Shared route helper for service creation and config sync.

## Read in this order

1. `get_config_service()`
2. `_sync_config_internal(service)`
3. `sync_config(service)`

## Function intent

- `get_config_service()`
  - returns `AuthzConfigService(AuthzConfigRepository())`.

- `_sync_config_internal(service)`
  - builds OPA config doc from service data.
  - performs strict `sync_or_raise(...)`.
  - optionally triggers non-blocking `sync_graph_edges(...)`.

- `sync_config(service)`
  - alias wrapper to `_sync_config_internal(...)`.

## Why this matters

All write routes use this helper, so this is the primary "persist then sync" path.
