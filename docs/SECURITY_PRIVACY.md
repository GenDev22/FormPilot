# Security and privacy threat model

R: no production or legal claims. Product owner must approve data classification, recipients, consent, location, retention, deletion, beta and release. Free previews use synthetic information only. Threat surfaces: malicious form/document text, hostile site, other tenant, compromised extension/dependency, malicious MCP client, stolen token, provider outage/abuse and privileged operator. Trust boundaries: browser page↔extension, extension↔API, user device↔companion↔API, API↔Supabase, API↔opt-in AI, MCP client↔authorization server↔resource server.

| Threat | Required mitigation | Evidence gate |
|---|---|---|
| Cross-user DB, vectors, storage or FK links | ownership in schema/FKs + RLS, scoped storage, user-context access, no bypass for ordinary requests | negative A/B/anon + privileged operation tests |
| Malicious label/document | untrusted content, no model tool authority, minimized input, closed schema, validate source and type, abstain | injection & citation gold tests |
| Deceptive site or changed DOM | extension UI origin display; per-field explicit gesture, fingerprint tied to tab/document/form/label/type/options/session; recheck visibility/classification | dynamic DOM, site switch, malicious labels tests |
| Stolen/incorrect-audience token | PKCE, TLS, aud/iss/signature/expiry/scope/revocation, short expiry, no passthrough | OAuth adversarial suite |
| Unsafe file/parser | MIME + magic, size/pages/decompression/time/CPU bounds, sandbox no network/least privilege; no macros, external entities or arbitrary code; OCR off | malicious/zip-bomb/timeout tests |
| Logs, errors, telemetry | no raw values, prompts, pages, secrets, signed URLs; sanitization, metadata minimization | captured-log assertions |
| Provider fallback | policy decision before dispatch; disallow unapproved providers and personal data for unpaid Gemini | router failure/429 tests |
| Lost data/deletion | verified export/restore; tombstone, retries, reconciliation, backup expiry disclosure | synthetic recovery and deletion drill |

## Classification and recipients
Public/synthetic; personal profile and documents; sensitive/consequential (manual-only); secrets (never ingest). A sensitive item may be hidden inside a label/option or document; naive regex is insufficient. Reject/omit ambiguous metadata. Hosting is processing: Pages serves app, Render receives authorized API payloads during hosted operations, Supabase hosts identities/facts/documents/vectors; local companion runs user device, local Ollama only; opted-in Groq sees minimum authorized payload, OpenRouter additionally routes to an identified upstream; Gemini unpaid synthetic/public only. MCP clients and their AI provider see returned data per scopes, potentially store/train according to their own terms—disclose at connection. No cloud AI or services were contacted with personal data in this stage.

## Retention and incident process
Proposed (not approved): form content volatile or delete ≤24h; minimal security metadata ≤30 days; account content until user deletion; deletion target 7 days with immediate access denial, failed jobs visible/retried, backup deletion per separately approved schedule. Do not promise provider erasure or ZDR without contract verification. Free Supabase has no managed automatic backups; if operator makes encrypted backups, document location, expiry, keys, restore-time deletion tombstone replay, and test deletion from backup or report residual retention. Export manifest includes facts, provenance, documents, versions, consents; excludes tokens/secrets and other users. One user download expires, encryption and recovery ownership decided before actual use.

Incident R: on-call operator contains, revokes, preserves sanitized evidence, assesses scope and notifies owner; owner obtains legal advice about notification obligations, deadlines and affected users, records timeline in restricted issue, fixes and independently reviews. No claim that existing controls are implemented.
