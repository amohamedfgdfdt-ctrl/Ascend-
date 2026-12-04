# ASCEND — AI Services (Phases 6–7)

## Rule

No AI API keys ever ship in the frontend, the APK, or this repository. The app talks only to a server endpoint the project controls; the server holds the keys and calls the provider.

## Contract (planned)

```
POST /v1/analyze-program     -> program score across the spec's 7 dimensions
POST /v1/recommend-exercise  -> alternatives given equipment/injury/preference
POST /v1/coach/chat          -> conversational coach (training + nutrition)
```

Requests carry anonymized feature payloads (profile facts, program JSON, logs) — never credentials. Responses are JSON the client renders; the client works offline without these endpoints, degrading to the local rule-based engines built in Phase 6.

## Provider and cost notes

- Choice of provider is deferred to Phase 6. Decision inputs then: Arabic quality, price per 1M tokens, and free-tier limits.
- Expected volume is small (per-user, on-demand calls), so cost is driven by coach chat length; cap with server-side token limits and per-user rate limits from day one.
- The local rule-based analyzer ships regardless, so AI cost is optional spend, not a requirement for the app to function.

## Phase 1 state

No AI calls exist yet. No endpoint, no keys, no client code. This document exists now so the boundary is fixed before Phase 6 starts.
