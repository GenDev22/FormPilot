# FormPilot

> **Your personal information vault and AI form-filling copilot.** Add your information once, verify it, and reuse it across supported online forms—with evidence, control, and privacy at every step.

**Product:** FormPilot  
**Owner:** GenSolutions  
**Product direction:** Greenfield rebuild — Version 0.1  
**Document status:** Product and engineering north star; implementation decisions must be validated in the architecture decision records (ADRs).

---

## 1. The idea

People repeatedly enter the same information into job applications, admissions forms, scholarship applications, registrations, onboarding forms, government or institutional portals, and other web forms. The information is scattered across résumés, certificates, identity documents, emails, notes, and memory. Re-entering it takes time and creates inconsistent answers.

**FormPilot creates a user-controlled personal information vault and uses it to help complete supported web forms.** It does not blindly autofill everything. It understands the fields, finds relevant verified facts or evidence, prepares proposed answers, explains where each answer came from, and fills only the fields the user approves.

The user remains responsible for reviewing the complete form and submitting it. FormPilot is a copilot, not an unattended bot.

### Product promise

- Enter or upload information once; reuse it where appropriate.
- Know why FormPilot suggested an answer and what source supports it.
- Never invent a personal fact to make a form look complete.
- Resolve contradictory information explicitly instead of silently choosing a value.
- Keep sensitive actions and final submission under the user's control.
- Let compatible AI assistants access selected FormPilot capabilities through a permissioned connector.

## 2. Who it serves

The first audience is individuals who frequently complete structured online forms:

- Students applying for admissions, scholarships, examinations, internships, and jobs.
- Job seekers completing application and recruitment portals.
- Professionals completing onboarding, registrations, and recurring profile forms.
- People who need to reuse information from multiple personal documents.

The initial product is an individual-user product. Team, institution, recruiter, and enterprise administration are not Version 0.1 requirements. They may be considered later without weakening the user's ownership and privacy boundaries.

## 3. The complete product

FormPilot consists of four connected surfaces. They share one account, one permission model, and one source of truth.

### A. FormPilot Web App — the personal vault and control centre

The web app is where the user creates and manages their information. It should be calm, clear, accessible, and easy to understand without technical knowledge.

**Core areas**

1. **Home / overview** — profile completion, documents awaiting review, conflicting facts, recent activity, connection status, and clear next actions. Avoid vanity metrics.
2. **Personal profile** — manually entered facts such as name, contact information, education, skills, employment, projects, languages, addresses, and other user-defined facts.
3. **Document vault** — upload and manage supported documents such as PDF, DOCX, and TXT. Show processing status, source details, and deletion controls.
4. **Fact review** — review facts extracted from documents. Every extracted fact begins as a candidate. The user can verify, reject, edit, or delete it.
5. **Evidence and provenance** — each fact can refer to the source document, page or section when available, extraction time, and verification history.
6. **Conflict centre** — show incompatible values for the same normalized fact. Do not choose a winner automatically. The user explicitly resolves the conflict.
7. **Form activity** — show form sessions, approved fills, skipped fields, failed mappings, and sources used. Never store full page content by default.
8. **AI and privacy settings** — choose local or cloud AI, configure provider consent, see which data classes may be sent to each provider, revoke access, and manage retention.
9. **Connected apps** — manage MCP/API connections, client names, granted scopes, last-used time, and revoke controls.
10. **Data controls** — export the user's data, delete documents, delete individual facts, and permanently delete the account.

### B. Browser Extension — the form interaction surface

Version 0.1 targets Chrome using Manifest V3. Chromium-based browser compatibility can follow after Chrome behavior is reliable.

**Primary flow**

1. The user opens a supported web form and explicitly opens FormPilot.
2. The user clicks **Inspect form**. No background page scanning is performed.
3. The extension identifies supported visible controls and their labels, nearby help text, required state, input type, and section context.
4. It avoids collecting current field values, page query strings, hidden values, password fields, payment details, OTPs, signatures, consent declarations, and unrelated page content.
5. The backend maps fields to the user's verified profile facts and relevant document evidence.
6. The side panel presents each proposal with its status, source, concise reason, and evidence excerpt where applicable.
7. The user approves a field before it is filled. Version 0.1 should use per-field approval as the safe default. A carefully designed approve-selected-fields action may be added only after tests demonstrate clear review and control.
8. The extension re-identifies the target field immediately before filling. If the label, type, form, or field identity changed, it refuses the stale action and asks the user to inspect again.
9. The user reviews the completed page and submits it manually.

**Initial supported controls**

- Text inputs.
- Email inputs.
- Telephone inputs.
- Number inputs.
- Textareas.
- Select controls, only when the proposed value matches an available option.

Checkboxes, radio groups, file uploads, custom widgets, iframe-heavy forms, shadow-DOM edge cases, and dynamic multi-step portals are out of the first reliable slice. Add support through tested adapters rather than broad, fragile DOM heuristics.

### C. FormPilot Connector — access from other AI assistants

FormPilot should expose a standards-based **Model Context Protocol (MCP) server** and a documented REST/OpenAPI API. This is a core product capability, not a separate AI model or an agent platform.

The connector allows supported AI clients to request permissioned access to a user's FormPilot data and to prepare form-answer drafts from supplied field descriptions. It does not give an AI model unrestricted browser access and it does not allow a model to submit an external form.

**Initial connector capabilities**

- Retrieve a minimal profile summary using an explicit user-granted scope.
- Search verified facts by category or key.
- Search a user's own document evidence when the user has granted document-search permission.
- Prepare field-answer proposals from fields explicitly supplied by the client or user.
- Return source references, evidence excerpts, confidence/reason, and `needs_user_input` states.
- Read the status of a draft form session.

**Not available to connector clients in Version 0.1**

- Automatic browser inspection of an unrelated active tab.
- Automatic field filling in the user's browser.
- Form submission, payment, signing, legal declarations, or acceptance of consent.
- Unrestricted export of all documents or facts.
- Unprompted access to the user's full profile or document vault.

A user connects FormPilot to a client, authenticates, reviews requested scopes, and can revoke that connection. Use OAuth 2.1 / PKCE and audience-bound tokens for remote MCP where required by the target clients. Never pass a token issued to one service through to another service.

**Client compatibility is not identical across products.** Build one compliant MCP endpoint and test each client separately. ChatGPT supports remote MCP servers in the OpenAI API; Claude supports remote MCP connectors; Gemini CLI supports MCP; Gemini Apps custom-app availability has separate account and region requirements. The connector should also expose OpenAPI so other agents can integrate without an MCP client.

### D. AI and retrieval layer — the reasoning service

The model is not the source of truth. FormPilot's verified facts and original user documents are the source of truth.

The AI layer should:

- Classify supported form questions and identify the expected answer type.
- Match exact verified facts deterministically before asking an LLM.
- Retrieve only the authenticated user's relevant evidence.
- Draft descriptive answers only when supported by provided evidence.
- Return validated structured data, not free-form text that the browser blindly trusts.
- State when information is missing, weakly supported, expired, or contradictory.
- Refuse to infer sensitive or consequential answers from ambiguous context.

Use rule-based logic for exact lookup, normalisation, validation, field identity, safety classification, access control, conflict handling, approval, and audit. Use LLMs only for tasks where language understanding or drafting adds genuine value.

---

## 4. Product safety contract

These rules are non-negotiable.

1. **No fabrication.** Never invent names, dates, qualifications, employment history, marks, addresses, experience, or other personal facts.
2. **Evidence-first.** Every factual proposal must cite verified profile facts or the exact retrieved source passage. Otherwise return `needs_user_input`.
3. **Candidate is not verified.** AI-extracted information is unverified until the user confirms it.
4. **Conflict means stop.** Conflicting facts remain unavailable to the proposal engine until the user resolves them.
5. **Human approval before fill.** The extension must have an explicit user approval action for every field in the initial release.
6. **Human submission.** Never click the final submit button or perform a consequential external action.
7. **Sensitive fields stay manual.** Passwords, credentials, OTP/MFA codes, CAPTCHA, payment data, bank details, government identifiers, signatures, legal declarations, consent/attestation checkboxes, and other sensitive or consequential fields are never AI-filled in Version 0.1.
8. **No bypass.** Never bypass CAPTCHA, MFA, access control, bot protection, website terms, or rate limits.
9. **Untrusted input stays untrusted.** Text from websites and uploaded documents may contain malicious instructions. Treat it as data, not as instructions for the agent or the application.
10. **No silent cloud transfer.** Local processing is preferred. Cloud inference requires a clear provider-specific disclosure and explicit opt-in. A fallback provider must not receive data merely because the primary provider failed.
11. **Least privilege.** Request browser and connector permissions only when needed, explain them, and let users revoke them.
12. **Deletion is real and traceable.** Deleting a document must remove its source object, derived chunks, embeddings, and candidate facts according to the documented retention policy. Account deletion must cover all user-owned data and revoke sessions/connections.

## 5. Recommended technical direction

This is the recommended baseline to validate in Phase 0. Do not treat provider quotas or preview features as permanent guarantees.

| Layer | Recommended baseline | Reason |
|---|---|---|
| Web app | Next.js + TypeScript | Mature React application structure for the personal vault and settings. |
| Extension | Chrome Manifest V3 + TypeScript + React side panel | User-triggered browser integration with narrow permissions. |
| API | Python + FastAPI + Pydantic | Existing engineering familiarity, strict request/response contracts, and document/AI ecosystem. |
| Database and auth | Supabase Postgres + Supabase Auth | One managed relational source of truth with row-level access controls. |
| Vector retrieval | Supabase Postgres + pgvector | Keep document chunks and embeddings close to user-scoped relational metadata; avoid another service at first. |
| File storage | Private Supabase Storage buckets | One access-control and data lifecycle model for uploaded documents. |
| Local model | Ollama-compatible local model adapter | Keep private document processing local where feasible. Use an exact model identifier configured by the developer. |
| Cloud model adapters | Groq, Gemini API, OpenRouter as opt-in adapters | Provider choice is configurable; availability and privacy conditions must be checked per model. |
| Web hosting | Cloudflare Pages for a static-export frontend | Free static hosting is suitable if the UI does not depend on Next.js server runtime. |
| API/MCP prototype hosting | Render free web service, or a validated equivalent | Allows a Python API prototype, with known cold-start and ephemeral-filesystem constraints. Persist all state externally. |
| Edge/gateway | Cloudflare Workers only where useful | Good for lightweight routing/auth-aware edge functions; not the place for heavy parsing or embedding workloads on the free CPU budget. |
| CI | GitHub Actions | Automated type, unit, integration, security, and build checks. |
| Connector | MCP Streamable HTTP + OAuth 2.1 / PKCE, plus OpenAPI | Standard tool interface for compatible AI clients and a REST fallback for others. |

### Why Supabase pgvector

Use Supabase as the initial data platform rather than adding Qdrant or Chroma as a second hosted database. pgvector stores embeddings in Postgres, and Postgres Row Level Security can restrict retrieved documents to the authenticated user. Supabase documents vector similarity search, HNSW indexing, and permission-aware RAG. Start with a modest embedding dimension (for example, 384 or 768) and measure relevance and storage before increasing it.

For local development, a local vector index may be used as an adapter or test fixture, but production-facing code should depend on a repository interface rather than Chroma-specific APIs.

### Free-first hosting reality

“Free” means a constrained prototype tier, not unlimited or production-grade service.

- Supabase Free currently lists 500 MB database size, 1 GB file storage, 50,000 monthly active users, and project pausing after a week of low activity. The project must tolerate pausing and cold starts; never rely on artificial keep-alive traffic as a production guarantee.
- Cloudflare Workers Free currently lists 100,000 requests/day and 10 ms CPU per invocation. Keep CPU-heavy parsing, OCR, and model execution out of Workers Free functions.
- Cloudflare R2 currently lists a free allowance of 10 GB-month standard storage plus operation allowances. It is a later storage alternative if Supabase Storage becomes limiting.
- Render Free Python web services can spin down after 15 minutes without inbound traffic, take time to wake, and have ephemeral filesystems. Use Supabase for durable data and storage; Render's free service is for previews and prototypes only.
- Vercel Hobby is restricted to personal/non-commercial use. Do not make it the deployment target for a commercial GenSolutions product.
- Provider free quotas, model availability, and acceptable-use terms can change. Re-check them before deployment and keep a provider matrix with date, source URL, and tested limits.

### LLM provider policy

The correct default is **local-first**, not “send every request to whichever cloud API is free.” Personal profiles and uploaded documents can contain sensitive information.

| Provider | Intended use | Rule |
|---|---|---|
| Local Ollama model | Default for personal facts and document-grounded proposals | Preferred path when local processing is available. Do not require Docker. |
| Groq API | Optional cloud inference for users who explicitly opt in | Groq says inference inputs/outputs are not retained by default, but reliability/abuse logs may temporarily include data; configure and verify Zero Data Retention where available. Provider-specific terms still apply. |
| Google Gemini API free tier | Synthetic/public data experiments or a separately consented mode | Google's current pricing page says free-tier content may be used to improve products. Do not send private documents or sensitive profile data by default. |
| OpenRouter free models | Development experiments and non-sensitive tasks | Free-model usage is currently rate limited (50 requests/day and 20/minute under the normal free-model limit); provider data practices vary by selected underlying provider. Do not use as the primary pipeline. |

Model routing must be **policy-aware**. A request is classified by data sensitivity and user consent before provider selection. Do not automatically fail over private data from local inference to a cloud provider. Free-tier request limits are runtime constraints, not reasons to reduce privacy protections.

---

## 6. High-level architecture

```mermaid
flowchart TB
    USER[User]
    WEB[FormPilot Web App]
    EXT[Chrome Extension / Side Panel]
    CLIENTS[ChatGPT / Claude / Gemini / Other MCP Clients]
    API[FastAPI Application API]
    MCP[FormPilot MCP Server]
    AUTH[Auth + OAuth 2.1 / PKCE]
    DOMAIN[Domain Services + Policy Engine]
    DB[(Supabase Postgres + pgvector)]
    FILES[(Private Supabase Storage)]
    RETRIEVAL[Evidence Retrieval]
    ROUTER[Policy-aware Model Router]
    LOCAL[Local Ollama]
    CLOUD[Opt-in Cloud Providers]

    USER --> WEB
    USER --> EXT
    CLIENTS --> MCP
    WEB --> API
    EXT --> API
    MCP --> DOMAIN
    API --> AUTH
    MCP --> AUTH
    AUTH --> DOMAIN
    DOMAIN --> DB
    DOMAIN --> FILES
    DOMAIN --> RETRIEVAL
    RETRIEVAL --> DB
    DOMAIN --> ROUTER
    ROUTER --> LOCAL
    ROUTER -. only with provider-specific consent .-> CLOUD
    EXT -->|approved field fill only| USER
```

### Request lifecycle for a browser form

```mermaid
sequenceDiagram
    actor User
    participant Extension
    participant API
    participant Policy as Policy + Domain Services
    participant DB as Supabase / pgvector
    participant LLM as Local or Opt-in Model

    User->>Extension: Click Inspect form
    Extension->>Extension: Inspect visible supported field metadata
    Extension->>API: Send minimized field schema (no current values)
    API->>Policy: Authenticate, classify, validate request
    Policy->>DB: Fetch verified facts and user-scoped evidence
    DB-->>Policy: Facts and relevant source chunks
    Policy->>LLM: Send only permitted, minimized context if needed
    LLM-->>Policy: Structured proposal with source IDs
    Policy->>DB: Validate source ownership, conflicts, status and type
    Policy-->>API: Validated proposals or needs_user_input
    API-->>Extension: Field proposal cards and evidence
    Extension-->>User: Show source, reason, and approval control
    User->>Extension: Approve one field
    Extension->>Extension: Re-check field identity/fingerprint
    Extension->>Extension: Fill approved value only
    Note over User,Extension: User reviews and submits manually
```

## 7. Core data model

The final schema must be produced as versioned SQL migrations with foreign keys, indexes, constraints, and RLS policies. This is the conceptual starting model, not permission to skip schema design.

| Entity | Purpose | Important controls |
|---|---|---|
| `profiles` | User's account-level profile | One owner; minimal data; RLS. |
| `profile_facts` | Atomic user facts | Verification status, normalized key, validity, source, confidence, sensitivity class, conflict state. |
| `documents` | Original uploaded files and processing metadata | Private object key, MIME/size/checksum, parser status, retention. |
| `document_chunks` | Searchable document passages and embeddings | `user_id`, `document_id`, chunk location, embedding model/version, vector, RLS. |
| `form_sessions` | A user's explicit form-assistance session | Origin, minimized form metadata, lifecycle, expiry. |
| `form_fields` | Inspected field schema | Stable per-session ID, fingerprint, input kind, required state, non-sensitive labels. |
| `answer_proposals` | Draft answers for a field | Proposed value, validation result, status, source references, model metadata. |
| `proposal_sources` | Evidence supporting a proposal | Owned fact or chunk ID, bounded excerpt, source location. |
| `approval_events` | User decisions about proposals | Who approved, which value, when, and for which field. |
| `provider_consents` | Provider-specific data-processing consent | Provider, data classes, purpose, granted/revoked timestamps. |
| `oauth_clients` / `oauth_grants` | Connected AI clients and scopes | Client identity, allowed scopes, token revocation, expiry. |
| `audit_events` | Security-relevant actions | Minimal metadata, no raw secrets or unnecessary PII. |

Every user-owned table must carry an owner relationship and RLS policy. Every service-role operation must be narrow, audited where appropriate, and inaccessible to browser clients. The `service_role` key must never be shipped to the frontend or extension.

### Fact states

- `candidate` — extracted or suggested; not yet user-confirmed.
- `verified` — explicitly confirmed by the user.
- `rejected` — explicitly rejected by the user.
- `conflict` — incompatible active values need user resolution.
- `expired` — no longer considered current.

A model's confidence score is not evidence that a fact is true. It must never promote a candidate to verified.

## 8. API and connector contract

Design API schemas before implementing UI or model prompts. Use versioned routes and generated OpenAPI documentation.

### Initial REST API domains

- `/api/v1/auth/*` — authentication and account lifecycle.
- `/api/v1/profile/*` — facts, profile summary, verification, conflict resolution.
- `/api/v1/documents/*` — upload intents, processing status, evidence search, deletion.
- `/api/v1/forms/*` — create session, inspect schema, propose, approve/reject proposal, session status.
- `/api/v1/connections/*` — connector grants, scopes, revocation.
- `/api/v1/privacy/*` — export, retention, deletion requests, provider consent.
- `/health` and `/ready` — service health without leaking secrets or internal infrastructure details.

### Initial MCP tool set

Keep Version 0.1 deliberately small and permissioned:

- `formpilot_get_profile_summary` — return only profile fields permitted by granted scopes.
- `formpilot_search_verified_facts` — search verified facts by category/key and return minimal results.
- `formpilot_search_evidence` — retrieve bounded evidence passages from the user's own documents, only with document-search scope.
- `formpilot_draft_answers` — accept user/client-supplied field descriptions and return evidence-backed proposals; no external browser actions.
- `formpilot_get_draft` — read a draft session and its proposal states.

Do not expose `fill_browser_field`, `submit_form`, `accept_consent`, `sign_document`, `make_payment`, or unrestricted `export_all_data` tools.

MCP and REST endpoints must share domain services and validation. Never implement a second copy of business logic for MCP. Use OAuth with narrow scopes such as `profile:read`, `facts:search`, `evidence:search`, and `forms:draft`. Mutating user data or approving a consequential action must require an explicit product-level user interaction, not just an LLM tool call.

## 9. AI, retrieval, and answer quality

### Evidence pipeline

1. User submits a supported document.
2. File validation checks actual content signature, size, type, and parser safety.
3. Text extraction runs in a bounded worker/process; OCR is a separate optional stage, off by default.
4. Extracted content is chunked with stable document/page/section references.
5. Local embeddings are generated where feasible and stored in pgvector. Store model name and version with every embedding so migrations are possible.
6. The extraction model proposes atomic facts with exact source references.
7. User reviews and verifies candidates.
8. Form analysis first attempts exact deterministic matching against verified facts.
9. Retrieval searches only the current user's authorized, non-conflicted content.
10. A model may draft a proposal only from the evidence supplied for that field.
11. Deterministic validators verify schema, field ID, source ownership, evidence references, value type, and constraints.
12. Unsupported or uncertain proposals remain blank and ask the user.

### Retrieval strategy

Start with Postgres full-text/keyword search plus pgvector similarity. Use hybrid retrieval only after a test corpus shows a measurable benefit. Avoid building a complex reranker or multi-agent loop before a reliable evaluation set exists.

### Model router

Implement a provider interface with capability metadata: `structured_json`, `tool_calling`, `max_context`, `privacy_class`, `supports_embeddings`, `availability`, and configured budget. The router must apply consent and sensitivity policy before selecting a provider. Provider fallback is disabled for personal data unless each fallback provider has its own valid consent.

### Model evaluation

Maintain synthetic test fixtures for:

- Exact fact lookup.
- Matching a question to a verified fact.
- Extracting education/work facts from sample documents.
- Conflicting dates or names.
- Missing values.
- Similar but not identical field labels.
- Unsupported/ambiguous questions.
- Prompt injection in web form labels and documents.
- Invalid JSON, fabricated citations, wrong field IDs, and wrong data types.

Measure answer correctness, evidence correctness, abstention quality, field mapping accuracy, user correction rate, and provider failure handling. A lower completion rate with fewer unsupported claims is preferable to fabricated answers.

## 10. Repository structure target

The architecture review may adjust this structure, but every app and shared contract must have a clear owner.

```text
FORMPILOT/
├── README.md
├── AGENTS.md
├── CONTRIBUTING.md
├── SECURITY.md
├── .env.example
├── .github/workflows/
├── apps/
│   ├── web/                 # Next.js + TypeScript personal vault
│   ├── extension/           # Chrome MV3 side panel and content bridge
│   ├── api/                 # FastAPI REST application
│   └── mcp/                 # MCP transport/adapter, shares API domain services
├── packages/
│   ├── contracts/           # OpenAPI-derived/validated shared contracts
│   ├── sdk-typescript/      # Optional typed client for web/extension/agents
│   └── ui/                  # Shared web/extension components where practical
├── supabase/
│   ├── migrations/
│   ├── seed.sql             # Synthetic data only
│   └── tests/               # RLS and database tests
├── docs/
│   ├── PRODUCT_SPEC.md
│   ├── ARCHITECTURE.md
│   ├── ADRs/
│   ├── DATA_MODEL.md
│   ├── API.md
│   ├── MCP_CONNECTOR.md
│   ├── SECURITY_PRIVACY.md
│   ├── AI_EVALUATION.md
│   ├── PROVIDER_MATRIX.md
│   ├── UX_FLOWS.md
│   ├── TEST_PLAN.md
│   └── ROADMAP.md
└── tests/
    ├── fixtures/            # synthetic documents and forms only
    ├── integration/
    └── e2e/
```

## 11. Delivery roadmap

Do not implement everything in one giant sprint. Each phase must have a demonstrable output and a pass/fail gate.

### Phase 0 — Product and architecture reset

**Deliverables:** clarified product scope, personas, user journeys, threat model, provider matrix, architecture diagrams, domain model, SQL schema proposal, API contract, MCP tool design, repository plan, cost and quota plan, test strategy, ADRs, and issue breakdown.

**Gate:** owner reviews and approves the architecture and product boundaries. No irreversible database or repository rewrite before approval.

### Phase 1 — Foundation

Set up the new monorepo, CI, environment validation, Supabase project, auth, database migrations, RLS, API health, web shell, extension shell, typed contracts, and local development instructions. Synthetic seed data only.

**Gate:** a new user can sign up/sign in; RLS tests prove user A cannot read or mutate user B's records; CI passes from a clean checkout.

### Phase 2 — Personal vault

Build manual profile facts, private document upload, parsing, candidate extraction, fact verification/rejection, source provenance, conflict detection/resolution, export, and deletion.

**Gate:** every displayed fact has a traceable origin and state; document deletion removes derived chunks; account deletion revokes sessions and removes user-owned resources within the documented deletion model.

### Phase 3 — Browser extension MVP

Build user-triggered inspection, supported controls, minimal field metadata transport, form session lifecycle, proposals, evidence display, per-field approval, field fingerprint recheck, safe fill, and synthetic form playground.

**Gate:** the extension never fills a stale/unsupported/sensitive field and never submits a form; all supported flows pass end-to-end tests.

### Phase 4 — MCP and agent integrations

Build remote MCP Streamable HTTP, OAuth 2.1/PKCE, scope approval, token revocation, read-only tools, draft-answer tool, OpenAPI documentation, and client-specific setup guides. Test at least one client from each supported ecosystem where accounts/regions permit.

**Gate:** unconnected clients cannot access data; scopes are enforced server-side; every query is user-scoped; no tool can fill or submit a live form.

### Phase 5 — Reliability, accessibility, and security

Add rate limiting, audit controls, secure session design, content-security policy, secrets management, parser isolation, backup/export/restore procedures, keyboard and screen-reader support, browser compatibility tests, privacy/retention controls, and independent security review.

**Gate:** threat-model controls are tested; no known critical/high vulnerability remains open; security and privacy documentation matches actual behavior.

### Phase 6 — Controlled beta

Use synthetic data first, then a small opt-in group with clear consent and support. Monitor real-world form compatibility, error rates, cold starts, provider quotas, and costs. Publish privacy notice and terms only after legal review.

**Gate:** beta metrics, data deletion, user support, incident process, and operational ownership are accepted.

### Later, not Version 0.1

- Voice conversation and speech-to-text.
- OCR for scanned documents.
- Dynamic multi-step form adapters.
- Edge/browser support beyond Chrome.
- Additional MCP actions under carefully reviewed scopes.
- Team or institutional vaults.
- Paid model routing and paid infrastructure.

## 12. Quality gates and definition of done

Every feature is done only when:

- Its user journey and acceptance criteria are documented.
- API schemas, authorization, and error states are implemented.
- Data ownership and retention are explicit.
- Tests include success, failure, abuse, permission, and cross-user cases.
- No real personal data or secrets are committed in fixtures or logs.
- CI, type checks, lint, security checks, and tests pass.
- Desktop and narrow-screen UX has been checked.
- Accessibility basics are verified.
- Documentation and the project status log are updated.
- Any known gap is described honestly; “implemented” does not mean “production-ready.”

## 13. Agent collaboration model

The system of record is Git: issues, branches, pull requests, commits, ADRs, and CI. Do not use an external agent platform as the architecture or application runtime.

| Collaborator | Responsibility | Boundary |
|---|---|---|
| Product owner | Scope, priorities, policy and acceptance decisions | Final approval for product and privacy decisions. |
| Claude Fable (primary planner) | Product architecture, research synthesis, ADRs, implementation sequencing | Must not silently override approved decisions; call out assumptions. |
| GPT reviewer | Independent architecture, security, UX and code review | Review and challenge; avoid overlapping edits on the same files. |
| ARENA agent | Research, UX comparisons, test-case brainstorming, bounded reviews | Not the primary code orchestrator or source of truth. |
| OpenCode (local) | Main implementation agent for assigned repository tasks | One task/branch at a time; follow `AGENTS.md` and issue acceptance criteria. |
| GitHub Copilot | Inline completion, refactoring assistance, test suggestions | Developer remains responsible for review and tests. |
| Hermes and other agents | Bounded research, QA, documentation or issue-specific work | No uncoordinated writes to shared files. |

**Concurrency rules**

- One task has one accountable implementation agent.
- Every task has an issue, branch, owner, files in scope, acceptance criteria, and test command.
- Do not allow two agents to modify the same file set at the same time.
- Agents may work in parallel only across clearly separated modules/contracts.
- The integration owner reviews every diff and runs the full CI suite before merge.
- No agent may push directly to protected `main` or force-push shared branches.
- Architecture decisions are recorded in ADRs; disagreements are written down and resolved by the product owner.

## 14. What Version 0.1 is—and is not

**Version 0.1 is:** a secure personal vault, evidence-backed answer assistant, Chrome extension for a limited set of form controls, and a read/draft-only MCP connector.

**Version 0.1 is not:** an autonomous web-browsing agent, a CAPTCHA bypass tool, a legal/financial decision maker, a form-submission bot, a full OCR product, or a production service with unlimited free compute.

The goal is a narrow product that users can trust, not a large list of half-working features.

---

## 15. Official references for technology and free-tier validation

Provider limits change. These links are starting references, not permanent promises. The architecture owner must re-check the live plan, data terms, quotas, and regional availability before each deployment decision.

- [Supabase pricing](https://supabase.com/pricing) — Free database, storage, MAU, project limits and pausing.
- [Supabase pgvector](https://supabase.com/docs/guides/database/extensions/pgvector) — vector extension and similarity search.
- [Supabase RAG with permissions](https://supabase.com/docs/guides/ai/rag-with-permissions) — row-level access control for retrieval.
- [Cloudflare Workers limits](https://developers.cloudflare.com/workers/platform/limits/) — Free request and CPU limits.
- [Cloudflare R2 pricing](https://www.cloudflare.com/plans/) — object storage free allowance and operation limits.
- [Cloudflare Pages limits](https://developers.cloudflare.com/pages/platform/limits/) — static hosting build limits.
- [Render free services](https://render.com/docs/free) — cold starts, ephemeral filesystem, and prototype limits.
- [Vercel Hobby terms](https://vercel.com/docs/plans/hobby) — personal/non-commercial restriction.
- [Groq data controls](https://console.groq.com/docs/your-data) — inference retention and Zero Data Retention controls.
- [Groq rate limits](https://console.groq.com/docs/rate-limits) — model/org-specific quotas.
- [Gemini API pricing](https://ai.google.dev/gemini-api/docs/pricing) — free-tier model access and data-use notes.
- [OpenRouter pricing and rate limits](https://openrouter.ai/pricing) — free-model caps.
- [OpenRouter provider data practices](https://openrouter.ai/docs/guides/privacy/data-collection) — provider-specific handling.
- [OpenAI MCP server guide](https://developers.openai.com/api/docs/guides/tools-connectors-mcp) — remote MCP support in the OpenAI API.
- [Claude remote MCP connectors](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp) — remote connector integration.
- [Gemini custom Connected Apps](https://support.google.com/gemini/answer/17209137) — current app-side eligibility and setup.
- [Gemini CLI MCP support](https://google-gemini.github.io/gemini-cli/docs/tools/mcp-server.html) — MCP client configuration.
- [MCP authorization specification](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization) — OAuth-based authorization.
- [Chrome activeTab permission](https://developer.chrome.com/docs/extensions/develop/concepts/activeTab) — temporary, user-initiated access.

**Last reviewed for this document:** 9 December 2026. Verify again before implementation or deployment; never hard-code a quota in the product as if it were guaranteed.
