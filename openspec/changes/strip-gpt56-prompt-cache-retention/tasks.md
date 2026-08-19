## 1. Subscription Egress Guard

- [x] 1.1 Add a focused sanitizer that removes `prompt_cache_retention` from final subscription-upstream payloads while preserving `prompt_cache_key`.
- [x] 1.2 Apply the sanitizer immediately before HTTP and WebSocket Responses payload serialization, including bridge/retry reconstruction paths.

## 2. Regression Verification

- [x] 2.1 Add tests proving native GPT-5.6 HTTP and WebSocket wire payloads omit `prompt_cache_retention` and retain `prompt_cache_key`.
- [x] 2.2 Run focused tests, lint/type checks for touched files, and strict OpenSpec validation.
- [x] 2.3 Restart the local v1.23.0 service and verify health plus absence of the invalid-parameter error on new requests.
- [x] 2.4 Enforce the invariant at routed HTTP client dispatch and the initial HTTP-bridge serializer, add an exact-boundary regression test, then repeat live task verification.
- [x] 2.5 Guard the final HTTP-bridge frame send, including response envelopes and camelCase retention aliases, then verify a live tool-call continuation.
- [x] 2.6 Add a one-shot GPT-5.6 fallback that removes `prompt_cache_key` only after the exact upstream retention rejection, with regression coverage and live verification.
