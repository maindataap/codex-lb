## ADDED Requirements

### Requirement: Subscription Responses egress removes deprecated prompt cache retention
Before every subscription-upstream Responses attempt, the proxy MUST remove the top-level `prompt_cache_retention` field while preserving `prompt_cache_key`. This requirement applies to native Codex HTTP requests, WebSocket `response.create` messages, bridge forwarding, and retries reconstructed from an earlier request.

#### Scenario: Native GPT-5.6 request includes deprecated retention
- **WHEN** a native Codex client sends a GPT-5.6 Responses request containing `prompt_cache_retention`
- **THEN** the proxy forwards the request without `prompt_cache_retention`
- **AND** the upstream request preserves any client-provided `prompt_cache_key`

#### Scenario: Retried or bridge-reconstructed request includes deprecated retention
- **WHEN** the proxy reconstructs or retries a subscription Responses request whose source payload contained `prompt_cache_retention`
- **THEN** every upstream attempt omits `prompt_cache_retention`

#### Scenario: Upstream misattributes cache-key state to deprecated retention
- **WHEN** a GPT-5.6 subscription Responses attempt containing `prompt_cache_key` is rejected with HTTP 400 `invalid_parameter` specifically for `prompt_cache_retention`
- **THEN** the proxy retries the same request once without `prompt_cache_key`
- **AND** the proxy MUST NOT apply this retry to any other upstream error
- **AND** the compatibility retry MUST NOT repeat if the retry is also rejected
