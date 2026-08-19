## Why

Native Codex requests for GPT-5.6 can intermittently reach the subscription upstream with the deprecated `prompt_cache_retention` field and fail with `400 invalid_parameter`. The proxy must apply its existing compatibility stripping consistently across HTTP, bridge, retry, and WebSocket-backed request paths.

## What Changes

- Remove `prompt_cache_retention` from every subscription-upstream Responses payload before egress.
- Preserve `prompt_cache_key` so automatic prompt-cache affinity continues to work.
- Add regression coverage for the externally failing native Codex request path and reconstructed/retried payloads.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `responses-api-compat`: Require deprecated prompt-cache retention controls to be removed consistently from native Codex subscription requests before every upstream attempt.

## Impact

Affected areas are Responses request serialization and subscription proxy egress for `/backend-api/codex/responses`, including bridge, retry, and WebSocket-backed flows. No database schema or public response contract changes.
