# Capacity, risks, recovery and migration

## Capacity model (A, not observed usage)
Assume 20 synthetic testers × 10 documents × 0.5 MB = 100 MB objects; 200 documents × 20 chunks × 384 float32 × 4 bytes = 6,144,000 bytes (~5.9 MiB) raw vectors, before text, indexes, row overhead, replicas and database bloat. At 2 MB/month data delivered/user × 20 = 40 MB, excluding auth, API, provider traffic and repeats. This fits published Supabase headline 1 GB storage/500 MB DB/5 GB egress on paper, not a demonstrated entitlement or measured workload. Set warnings at 50%, 75%, 90%; stop new ingestion at 90% of configured hard budget and fail closed; preserve deletion/export within safety limits. Operator reviews all dashboards weekly in preview; quotas are org/workspace-wide, shared services matter.

Render 750h/month is shared: one continuously awake instance can consume 720–744h; two can exceed it. Sleep means ~1min cold start, ephemeral filesystem. No durable worker on free web service; use user-run companion or disable processing. New Hobby includes 5 GB bandwidth and 500 standard build minutes/month on the pricing page; confirm exact workspace, build/egress, payment and suspension settings before any deployment. Cloudflare Pages 500 builds/month, Workers 100k/day; GitHub Actions usage/billing varies by account; apply no-paid settings and budget stops before use. R2 subscription and paid overages; no R2 baseline. Local computer and network/electricity have costs and performance limitations. Accounts and deployment have not been created; current usage/limits reached are **unknown**, not zero.

## Risks
| Risk | Severity | Mitigation / owner |
|---|---|---|
| Companion pairing/channel compromised or infeasible | High | security-reviewed device auth, no listener; synthetic spike, manual-only fallback; security lead |
| OAuth custom scopes/aud/revocation unsupported | High | Phase 4 auth spike, external audited AS if needed, defer connector; security lead |
| Tenant leakage via service role, FK, RLS bypass, vectors, storage | Critical | scoped access, negative DB/storage tests, independently review; backend lead |
| Deletion/backups not verifiable | High | inventory, tombstones/reconciliation, restore drill, explicit retention; ops lead |
| Prompt injection/fabrication or unsafe field selection | High | allowlist, no tool authority, source/entailment tests, human review; AI lead |
| Cloud retention/provider policies or third-party client use | High | hard block unpaid Gemini personal info, per-provider/client consent and contract checks; privacy owner |
| Cold starts, sleep, 750h and overages | Medium | synthetic-only preview, budget alarms/stops, local/manual fallback; ops lead |
| Limited Chrome activeTab lifecycle | Medium | actual user gesture/permission test; invalidate on navigation; extension lead |
| Data residency/legal eligibility unresolved | High | legal review and owner signoff before personal data; product owner |
| Repo/CI protection or competing writers | Medium | issue/branch scope locks, required reviews, integration owner; maintainer |

## Migration and rollback
V: no historical app in this checkout; no migration from code is established. Preserve git history and current branch; never delete or force-push. O: owner may identify another source before any reuse. After approval, maintainer arranges a new Arena session with the agreed branch, never switch branches inside this session. Build new directories alongside existing content. Schema changes expand → dual-read/backfill only if real old data exists and has explicit consent → verify counts, ownership, hashes and rollback → cut over after approval → contract only in later approved migration. For this empty repo no data migration is currently required.

Roll back stateless web/API to last known compatible build; feature flags disable new ingestion/AI/MCP; additive SQL retained when code rolls back, destructive reversals only from reviewed restore; don't revert DB blindly. No backup assumed: before any real-data launch create encrypted database AND object exports, key access plan, retention, scheduled test restore in isolated environment, tombstone replay and defined RPO/RTO approved by owner. A successful synthetic restore is a prerequisite, not a guarantee. Document recovery contact and outage runbook before beta. Never transfer sensitive exports to unapproved systems.
