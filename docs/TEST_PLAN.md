# Test and release plan

R: before implementation, issue defines the exact commands and creates reproducible scripts. Existing repo has no test harness, runtime or CI; the commands below are planned, **not runnable today**.

| Suite | Cases and proposed command |
|---|---|
| Unit/domain | fact state/conflicts, allowlist, validators, quotas/router, fingerprints: `pytest -q tests/unit` |
| API | authentication, idempotency, CRUD, parsing limits, delete/export, RLS: `pytest -q tests/integration` |
| DB | clean local disposable Supabase, two users and anon, storage, foreign keys, vectors and unauthorized role: `supabase test db` |
| Extension | supported, forbidden, stale, changing form/tab/navigation and zero-submit: `npm --workspace apps/extension run test` |
| MCP | bad token, aud, iss, scope, expiry, revoke, schema, client and owner isolation: `pytest -q tests/mcp` |
| AI | malformed, injection, hallucination, cited evidence, conflict, no fallback: `pytest -q tests/ai` |
| E2E | synthetic login/vault/form/approve/deletion with Chrome, no external portal: `npm run test:e2e` |
| Accessibility | axe + keyboard + screen-reader/manual narrow panel: `npm run test:a11y` plus recorded manual checklist |
| Baseline checks | `npm run lint && npm run typecheck && npm run build && pytest -q` |

CI must provision ephemeral dependencies with no model key and no paid resources; real external providers not required. Use mocked auth/services as appropriate, but real PostgreSQL/RLS and real Chrome in separate integration jobs; mock-only tests do not prove RLS or browser behavior. Pin dependency versions and images; attest audit results; no real fixtures or secrets. Test clean checkout before merge. Issue tests can be narrower than full suite but integration owner runs full required checks.

Gates: Phase 1 signup/sign-in plus A/B RLS reads/writes and CI. Phase 2 lifecycle/provenance, conflict, deletion and restore drill. Phase 3 explicit scan + approved single-field fill, forbidden/stale/no-submit zero, dynamic synthetic E2E. Phase 4 OAuth metadata + PKCE, per-tool scopes/audience/revocation and real client-specific synthetic compatibility. Phase 5 manual accessibility, independent security review, recovery, zero unresolved critical/high accepted risks. Phase 6 legal/privacy/provider/owner signoff and opt-in beta procedures. Full product is not production-ready merely because happy path or CI passes.
