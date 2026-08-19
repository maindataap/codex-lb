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

## Risks / Trade-offs

- [Risk] A future subscription backend could support the field. → Mitigation: this guard is scoped to subscription egress; OpenAI-compatible model sources keep their own forwarding contract.
- [Risk] One serializer path could omit the final guard. → Mitigation: test both HTTP and WebSocket wire payload construction and reuse the same sanitizer.

## Migration Plan

Deploy the code-only change and restart the proxy. Roll back by reverting the sanitizer calls; no stored data or schema migration is involved.
