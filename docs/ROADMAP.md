# Roadmap and issue-ready work breakdown

R: all work below is **unimplemented and unapproved**; exact commands target files/scripts that each issue must create or depend on, so they cannot pass in this checkout. No GitHub issue or PR is asserted to exist. Before each task starts, integration owner creates an actual GitHub issue from its row, records its number, single assignee and branch, verifies acceptance and commands, grants exclusive file lock and waits for dependencies. Issue/PR/CI/ADR are the system of record. Tasks cannot start merely from these draft IDs. Branch examples below are reserved *future session* suggestions, not branches created now; Arena's one-branch-per-session rule takes precedence. Never switch branches in this session. After approval a maintainer must arrange the agreed `greenfield/v0.1` integration branch in a new session; protected `main` remains intact. Each task branch also requires a correctly scoped session. Product owner decides architecture/consent/gates; OpenCode is suggested accountable implementer, engineering/integration owner assigns actual individual and reviews no overlapping locks. No code is merged without independent reviewer and required checks.

## Dependency graph
```mermaid
flowchart LR
 P0[Owner approval] --> F1[F1 CI and contracts]
 F1 --> F2[F2 DB and RLS]
 F1 --> F3[F3 Auth and API]
 F3 --> F4[F4 web shell]
 F1 --> F5[F5 extension shell]
 F2 --> F3
 F2 --> V1[V1 facts and conflicts]
 F3 --> V1
 V1 --> V2[V2 documents / deletion]
 V2 --> L1[L1 local companion spike]
 V1 --> E1[E1 inspected forms]
 F5 --> E1
 E1 --> E2[E2 approvals and fill]
 L1 --> AI1[AI1 retrieval and evaluation]
 V2 --> AI1
 F3 --> M0[M0 OAuth feasibility spike]
 M0 --> M1[M1 MCP connector]
 AI1 --> M1
 E2 --> Q1[Q1 security, a11y, recovery]
 M1 --> Q1
 Q1 --> B1[B1 owner-gated beta]
```

## Proposed issues (P0 highest); all owners OpenCode unless identified

| ID / priority / phase | Proposed future branch | Exact exclusive file scope (directories include new files) | Dependencies and acceptance | Exact test commands (planned) |
|---|---|---|---|---|
| F1 P0 / 1 | `task/f1-foundation` | `.github/workflows/ci.yml`, `package.json`, lockfiles, `pyproject.toml`, `packages/contracts/`, `tests/unit/test_contracts.py` | Owner approval; establish pinned tooling, clean offline CI with no paid keys; validate contract; freeze shared paths before parallel work | `npm ci && npm run lint && npm run typecheck && npm run build && pytest -q tests/unit/test_contracts.py` |
| F2 P0 / 1 | `task/f2-rls` | `supabase/config.toml`, `supabase/migrations/`, `supabase/seed.sql`, `supabase/tests/` | F1; replace intentionally aborting draft with reviewed migration, two-user ownership/RLS and negative write tests, synthetic only | `supabase db reset && supabase test db` |
| F3 P0 / 1 | `task/f3-api-auth` | `apps/api/`, `tests/integration/test_auth.py`, `tests/integration/test_health.py` | F1 F2; sign-in/session validation, health, scoped data access, no service role exposure, B-user denial | `pytest -q tests/integration/test_auth.py tests/integration/test_health.py` |
| F4 P1 / 1 | `task/f4-web` | `apps/web/`, `tests/e2e/auth.spec.ts` | F1 F3; static export, sign-up/sign-in/error/logout with synthetic account | `npm --workspace apps/web run build && npx playwright test tests/e2e/auth.spec.ts` |
| F5 P1 / 1 | `task/f5-extension` | `apps/extension/`, `tests/e2e/extension-shell.spec.ts` | F1; MV3 panel shell and user-gesture permission, no scanning/filling on load | `npm --workspace apps/extension run test && npx playwright test tests/e2e/extension-shell.spec.ts` |
| V1 P0 / 2 | `task/v1-facts` | `apps/api/`, `apps/web/`, `supabase/migrations/`, `supabase/tests/`, `tests/unit/test_facts.py`, `tests/integration/test_facts.py` | F2 F3 F4; serialize against F2/F3/F4 and freeze contract; create/verify/reject/edit/resolve, conflicts block proposals; two-user isolation | `pytest -q tests/unit/test_facts.py tests/integration/test_facts.py && supabase test db` |
| V2 P0 / 2 | `task/v2-documents` | `apps/api/`, `apps/web/`, `supabase/migrations/`, `supabase/tests/`, `tests/integration/test_documents.py`, `tests/integration/test_deletion.py` | V1; validate uploads, private storage, candidate provenance, export, deletion/tombstones/retry; serialize against V1 | `pytest -q tests/integration/test_documents.py tests/integration/test_deletion.py && supabase test db` |
| L1 P0 / 2 | `task/l1-companion` | `apps/companion/`, `tests/integration/test_companion_pairing.py`, `docs/ADRs/003-model-routing.md` | V2; security-reviewed synthetic pairing, local parser sandbox/offline/no inbound Ollama exposure; go/no-go written for owner; serialize ADR edits | `pytest -q tests/integration/test_companion_pairing.py` |
| E1 P0 / 3 | `task/e1-inspect` | `apps/extension/`, `tests/fixtures/forms/`, `tests/e2e/inspect.spec.ts` | F5 V1; explicit inspect, supported visible controls only, no values/URL paths, sensitive metadata withheld, navigation invalidation | `npm --workspace apps/extension run test && npx playwright test tests/e2e/inspect.spec.ts` |
| E2 P0 / 3 | `task/e2-fill` | `apps/extension/`, `apps/api/`, `tests/e2e/fill.spec.ts`, `tests/unit/test_field_policy.py` | E1; serialize E1/API edits, single approval, re-identification, no submit, stale/forbidden cases fail closed | `pytest -q tests/unit/test_field_policy.py && npm --workspace apps/extension run test && npx playwright test tests/e2e/fill.spec.ts` |
| AI1 P1 / 3–4 | `task/ai1-evaluation` | `apps/api/`, `apps/companion/`, `tests/ai/`, `tests/fixtures/synthetic/` | V2 L1; serialize API/companion; deterministic baseline, optional local model, valid owned per-field evidence, prompt-injection and outage abstention; no cloud fallback | `pytest -q tests/ai` |
| M0 P0 / 4 | `task/m0-oauth-spike` | `docs/spikes/mcp-auth.md`, `tests/mcp/` | F3; synthetic-only spike proves discovery, S256, resource-bound audience, custom scope, revocation and separate DB identity or blocks M1; no personal data | `pytest -q tests/mcp/test_oauth_spike.py` |
| M1 P1 / 4 | `task/m1-mcp` | `apps/mcp/`, `apps/api/`, `packages/sdk-typescript/`, `tests/mcp/` | M0 approved, AI1; serialize API/tests locks; five scoped tools, no unsafe capabilities, client compatibility results and token tests | `pytest -q tests/mcp && npm --workspace packages/sdk-typescript run test` |
| Q1 P0 / 5 | `task/q1-assurance` | `tests/security/`, `tests/a11y/`, `tests/e2e/`, `docs/runbooks/` | E2 M1; independent security reviewer and synthetic recovery drill; accessibility manual checklist, no outstanding critical/high issues | `pytest -q tests/security && npm run test:a11y && npm run test:e2e` |
| B1 P1 / 6 | `task/b1-beta` | `docs/release/`, `docs/runbooks/` | Q1, owner and legal approval, synthetic first, consent, support/incident plan, measured free budgets; actual operator owner **Release lead**, not OpenCode | `npm run lint && npm run typecheck && npm run build && pytest -q && supabase test db && npm run test:e2e && npm run test:a11y` |

Release gates: [test plan](TEST_PLAN.md). Phase 1 only after approval; subsequent phases need their own issue acceptance and owner gates. F1–F5 don't automatically authorize cloud provisioning: $0/terms and owner permission still required. Exact file scopes above intentionally overlap between phases; **never concurrently**. Integration owner tracks locks at path level, dependencies and PRs; escalate collisions rather than silently edit shared files. Scope/command changes go into the issue before execution. Real issue IDs/assignees/branches remain pending, not fabricated.
