## Context

See `proposal.md` for motivation. Responses request models already remove unsupported advisory fields in their normal serializer, but the production failure demonstrates that the invariant needs to be enforced at the final subscription-egress boundary as well. The same logical request can be serialized for direct HTTP, upstream WebSocket, a durable bridge session, or a retry.

## Goals / Non-Goals

**Goals:**

- Make deprecated retention stripping an invariant immediately before subscription egress.
- Keep cache affinity intact by preserving `prompt_cache_key`.
- Cover both HTTP and WebSocket wire payloads with regression tests.

**Non-Goals:**

- Translating the deprecated field into `prompt_cache_options` for the ChatGPT subscription backend.
- Changing public OpenAI model-source behavior or prompt-cache pricing.

## Decisions

### Enforce a focused final-egress sanitizer

Use one small payload sanitizer for subscription egress and call it on the final mutable payload immediately before HTTP JSON serialization or WebSocket `response.create` serialization. This defense-in-depth placement covers fields retained or reintroduced by request reconstruction without changing the public OpenAI-compatible model-source contract.

Alternative: rely only on `ResponsesRequest.to_payload()`. Rejected because the observed production request still reached upstream with the field and final wire payloads can be reconstructed after initial model serialization.

### Drop rather than translate

Remove `prompt_cache_retention` and preserve `prompt_cache_key`. The subscription backend already provides automatic caching, while forwarding or translating unsupported cache controls would claim behavior the proxy cannot guarantee.

Alternative: translate to `prompt_cache_options.ttl`. Rejected because subscription-upstream support is not established and the proxy already strips explicit cache controls for that backend.

### Retry once without explicit cache affinity after the exact rejection

Preserve `prompt_cache_key` on the normal attempt. If GPT-5.6 nevertheless returns HTTP 400 `invalid_parameter` specifically naming `prompt_cache_retention`, retry once without `prompt_cache_key`. The validation failure occurs before generation, so this retry cannot duplicate generated output. This limits the cache-affinity loss to requests where upstream has already rejected the keyed attempt and avoids disabling automatic cache affinity globally.

Alternative: remove `prompt_cache_key` from every GPT-5.6 request. Rejected because the field is supported and recommended; the observed failure is intermittent and should not penalize healthy requests.

## Risks / Trade-offs

- [Risk] A future subscription backend could support the field. → Mitigation: this guard is scoped to subscription egress; OpenAI-compatible model sources keep their own forwarding contract.
- [Risk] One serializer path could omit the final guard. → Mitigation: test both HTTP and WebSocket wire payload construction and reuse the same sanitizer.
- [Risk] A broad 400 retry could duplicate or mask unrelated failures. → Mitigation: require the exact status, code, parameter, model family, and presence of `prompt_cache_key`, then retry at most once.

## Migration Plan

Deploy the code-only change and restart the proxy. Roll back by reverting the sanitizer calls; no stored data or schema migration is involved.
