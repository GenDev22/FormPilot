# Architecture — review proposal

Status R. Diagrams and sequences: [diagram pack](diagrams/README.md). All services below are planned, not present.

## Preferred A: cloud vault + explicitly paired local companion
Static Next.js export on Pages, Chrome MV3, FastAPI domain API on Render for synthetic previews, Supabase Auth/Postgres/RLS/private Storage. A local user-run companion performs parser, local embedding and inference with explicitly local Ollama; companion obtains narrowly authorized user data only for user-triggered jobs and writes candidates through the same authenticated API. It is not inbound-accessible from Render, and Render must never connect to `localhost` assuming it reaches the user's device. No exposed Ollama port, no tunnel or reverse tunnel. Pairing uses short-lived, one-use device authorization, authenticated encrypted transport and scope/expiry/revocation; protocol/security and Windows packaging need a prototype. No companion → manual facts and deterministic exact mapping only; document extraction/model proposals unavailable. Source documents/facts in hosted vault are already cloud hosted even when AI is local. No promise of end-to-end encryption or zero knowledge. For fully local users choose B.

Upload can go to hosted private storage as consented; companion retrieves only selected document using short-lived, user-scoped authorization, processes locally then sends derived candidate/chunks/vectors to hosted vault (also personal data). Explicitly disclose this before upload/processing. Synthetic preview may use sandboxed server parsing only if separately reviewed; never default to cloud AI. Remote MCP is a separate HTTP adapter sharing Python domain services, authenticated via an OAuth authorization server; no AI client ever acts as the browser. API uses user JWT + RLS for data queries, except narrowly isolated privileged account lifecycle operations. MCP audience-specific token must not be forwarded to Supabase; use a proven separately scoped backend database identity / token exchange with user context and independent authorization, or defer remote MCP. Avoid service-role bypass as default.

R: text + PostgreSQL full-text initial, vector optional after evaluation; embeddings model/version/dimension recorded and scoped. No paid resource is needed for local mocked CI; hosted preview only after eligibility review.

## Alternatives
| | A proposed | B local-only desktop vault + extension | C hosted API + opt-in cloud AI |
|---|---|---|---|
| Privacy | Hosted storage, local inference; extra data movement | Strongest local boundary, sync/remote MCP complex | Most convenient, all relevant context leaves device |
| Ops | 3 managed components + companion, pairing substantial | Packaging, backups, per-device security and remote connector substantially harder | Simplest runtime, cloud processing/consent and provider quotas constrain scope |
| Reliability | Free preview cold starts, companion offline | Device availability | Provider and Render/Supabase outages |
| Decision | R: best match to vault + local default if pairing is feasible | Prefer if owner requires no hosted personal data | Only if owner approves provider terms; not fallback for private requests |

A wins against B/C on requirements fit, not simplicity; **a synthetic pairing spike is a decision gate**, not a completed implementation. If it fails, default manual-only and revisit ADR; do not disguise a cloud processor as local.

## Deployment/edge constraints
Web must use static-export-compatible APIs; no Next server actions/SSR. CORS explicit trusted origins including exact extension ID; HTTPS; CSP; Chrome extension requests configured fixed API host. Render process restarts; state and jobs cannot rely on local disk/memory. Supabase RLS must apply to actual user-context queries; storage policies separately tested; no SQL superuser/service role in browser. Workers optional only if necessary, never sole authorization. OAuth authorization server choice is unproven; Supabase's beta features must demonstrate custom scopes, RFC 8707 audience and independent DB credentials, revocation and selected client interoperability before Phase 4.

Migration: add new code in distinct directories; do not delete historical history; immutable SQL migrations only after approval, reviewed against a disposable DB. For deployment strategy and recovery see [operations](OPERATIONS.md).
