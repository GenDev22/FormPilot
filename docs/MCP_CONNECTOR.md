# MCP connector proposal

Status R; no server or client compatibility has been tested. [MCP 2026-07-28](https://modelcontextprotocol.io/docs/2026-07-28/learn/versioning) is current per official documentation; [transport](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http) uses POST, stateless requests, version/metadata headers and mandatory `server/discover`. For older [2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/basic/transports) clients, handshake/session/GET semantics differ; use an SDK that proves supported versions, and test each. Do not advertise universal compatibility.

## OAuth and trust boundaries
1. HTTPS `/mcp` responds 401 with protected-resource metadata (RFC 9728); client discovers authorization-server metadata (RFC 8414).
2. Client identity via CIMD when supported, pre-registration or DCR compatibility when needed; exact redirects; user authenticates and sees client, scopes, data categories and destination, then grants/denies. Authorization code + PKCE S256, state; RFC 8707 `resource` echoed in authorization and token requests. Issuer validation per RFC 9207.
3. Server validates signature/issuer/expiry/audience=canonical MCP resource, client, scope and revocation on **every** call; cross-user checks remain in domain/database. Never pass MCP access tokens to Supabase or cloud AI. No token in URL/log. Separate server-to-database credential/context must be tested for isolation, never just trust caller-supplied ID. Deny if token introspection/revocation store unavailable.
4. User revokes from Connected apps; deny future calls immediately (application-side grant check in addition to token expiry); disconnect client. Strong CSP/CSRF, origin validation and redirect restrictions; authorization code never appears in app logs. Stdio local developer mode is a separate transport; credentials via environment, no public listener.

V: Supabase OAuth server is [beta](https://supabase.com/docs/guides/auth/oauth-server/getting-started); [standard OAuth scopes do not restrict DB access](https://supabase.com/docs/guides/auth/oauth-server/token-security). O: can it issue the four custom scopes and audience-bound tokens, honor resource indicator, and revoke immediately while still obtaining independent DB access? Block remote MCP until an isolated synthetic spike proves every property; choose another audited authorization server if not. Do not implement bespoke crypto/OAuth to paper over missing features.

## Tools
Inputs and outputs are JSON, `additionalProperties: false`, lengths enforced; cursor limit 1–100, no uncontrolled content. All results include `status`, opaque IDs and bounded source refs, or structured error. Per-user policy/consent, RLS and prompt-injection defenses apply; output shared with client may be retained/processed by that client's provider.

| Tool | Required scope | Input schema (all objects closed) | Output / constraints |
|---|---|---|---|
| `formpilot_get_profile_summary` | `profile:read` | `{}` | `{facts:[{id,key,value,source}]}` minimal explicitly permitted verified, non-conflicted facts |
| `formpilot_search_verified_facts` | `facts:search` | `{category?: string[≤80], key?: string[≤120], limit?: integer[1..100], cursor?: string[≤512]}` | `{facts:[...],next_cursor?:string}` verified, owner-only |
| `formpilot_search_evidence` | `evidence:search` | `{query:string[1..500],limit?:integer[1..20]}` | `{sources:[{id,document_id,excerpt,location}]}` bounded excerpts; no bulk export |
| `formpilot_draft_answers` | `forms:draft`; add `facts:search` or `evidence:search` for each source used | `{fields:[{id:string,label:string,type:string,required:boolean}]}` ≤20 fields and bounded strings | `{draft_id,proposals:[{field_id,status,value?,sources?,reason?}]}` invalid, unsafe, unsupported, missing or conflict → manual/abstain. Client-supplied metadata untrusted |
| `formpilot_get_draft` | `forms:draft` | `{draft_id:uuid}` | `{draft_id,proposals:[...]}` only owned, unexpired draft |

Resources/prompts: none initially. No browser inspect/fill, submit, file export, approval, payments or writes to user facts. Draft creation may persist ephemeral session state; it is not a write to user facts or an external form. Tool errors use MCP structured error and sanitized `code` (unauthenticated 401, insufficient scope 403, unknown object 404-equivalent tool error, unavailable 503); don't expose raw exceptions or other users.

## Compatibility and setup (unverified)
| Client | Official path and known eligibility | Test status |
|---|---|---|
| [OpenAI API](https://developers.openai.com/api/docs/guides/tools-connectors-mcp) | Remote MCP server URL/auth in API request; client-owned credentials, policy and pricing separate | Not tested |
| [ChatGPT](https://developers.openai.com/api/docs/guides/custom-mcp-server) | Web Plugins → Add custom MCP server → URL → OAuth; workspace/plan/region policy applies; [auth](https://developers.openai.com/plugins/build/auth) supports CIMD/DCR/pre-registered clients | Not tested; O exact plans |
| [Claude](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities) | Customize → Connectors → Add → Custom → Web, HTTPS OAuth; free one custom connector, org owner enablement | Not tested; public endpoint needed |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | configure MCP in settings; Google says free individual and AI Pro/Ultra CLI access ended June 18 2026; eligible enterprise/legacy paid API keys vary | Not tested; do not claim free CLI eligibility |
| [Gemini Apps](https://support.google.com/gemini/answer/17209137) | web Settings → Connected Apps → custom URL; age 18+, US, personal account, History on, English; desktop setup, web/mobile use | Not tested; unavailable for out-of-region users under stated eligibility |
| Generic | `/mcp` HTTPS with spec-compatible OAuth; local stdio developer path | Not tested |

Setup above is a future guide, not a live endpoint. Never require users to share secrets in chat. Test synthetic consent, PKCE, wrong issuer/audience/scope, expiry, revocation, malicious client and cross-user access for each target.
