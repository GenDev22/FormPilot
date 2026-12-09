# REST API design

R draft only; machine-readable contract [openapi.yaml](openapi.yaml). Version `/api/v1`; HTTPS; bearer auth; server validates signature, issuer, audience, expiry, revocation, request identity; never accept `owner_id` from caller. Browser auth and MCP auth are distinct resource audiences. O: concrete token acquisition/session and transport for extension to be proven in Phase 1. Every endpoint authorizes by owner and operation, validates sizes, and redacts logging. Synthetic-only until approved.

Contract in OpenAPI captures the core endpoint shapes as a design draft. Detailed lifecycle, retrieval, pagination, OAuth, upload completion, export download and failure semantics still require review before their implementation issues start.

| Domain | Proposed operations | Phase |
|---|---|---|
| health | GET `/health`, GET `/ready`: no secret details; readiness dependency failures 503 | 1 |
| auth | Supabase hosted sign-in/sign-out; account deletion below | 1 |
| profile | GET/POST `/facts`; POST `/facts/{id}/verify`, resolve conflict | 2 |
| documents | POST `/documents` upload intent; GET status; DELETE document; evidence query | 2 |
| forms | POST `/form-sessions`; POST `/{id}/proposals`; POST `/{id}/fields/{fieldId}/approval`; GET session | 3 |
| connections | list, revoke, scope consent | 4 |
| privacy | export create/download, delete account, provider consent grant/revoke | 2/4 |

Common error envelope `{error:{code,message,request_id}}`; 400 invalid, 401 auth, 403 policy/scope, 404 absent/other owner (avoid enumeration), 409 conflict/stale, 413 size, 422 schema, 429 quota + Retry-After, 503 provider/offline. Cursor pagination `limit` 1–100 and opaque cursor, stable ordering. Mutating POSTs use `Idempotency-Key` scoped to user+route+body hash, TTL 24h; duplicate with changed body 409. Retries bounded, never replay a fill; approval targets fingerprint + version, and extension enforces per-field gesture. Rate caps are configurable and enforced per-user/global before external calls, 429 no fallback. Document APIs require separate ownership validation on signed URLs, TTL ≤60s proposal; ephemeral links never logged. See [MCP](MCP_CONNECTOR.md) for scope binding.

Phase 0 contract validation: `python3 -m json.tool docs/openapi.yaml >/dev/null` checks JSON syntax; `npx --yes @redocly/cli@1.34.5 lint docs/openapi.yaml` performs OpenAPI validation (requires npm registry). The JSON file is also valid YAML. The core endpoint schemas are drafts; upload completion, export download, evidence search and other omitted endpoints must be specified before those capabilities are implemented.
