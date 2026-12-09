# Data model and isolation contract

R conceptual design. `supabase/migrations/20261209000000_phase0_draft.sql` is deliberately fail-closed/non-deployable; its commented SQL sketches the entity tables and deny-all RLS plus example owner-read policies, not an approved schema or complete RLS implementation. Never run it against a real project. Design is a proposal, not proof of RLS.

Every owned entity has `owner_id` referencing auth users, UUID PK, creation/update timestamps, indexes by `(owner_id, id)` and composite FKs `(owner_id, parent_id)` referencing unique `(owner_id,id)` to prevent cross-tenant associations. RLS enabled and forced as appropriate, roles/grants explicit; authenticated `USING (owner_id = auth.uid())` and `WITH CHECK` policies for allowed operations, no anon writes. Postgres table owners/service role can bypass RLS; don't claim otherwise. Privileged paths require separately reviewed bounded operations. Do not allow users to write status/audit/verification fields directly through generic PostgREST policies; use tightly permissioned server functions with explicit ownership checking.

| Entity | Important fields/constraints |
|---|---|
| profiles | owner unique; account metadata only |
| profile_facts | normalized key, JSON typed value, status candidate/verified/rejected/expired, sensitivity, context, valid_from/to, version; conflicts tracked separately; verified only by user action |
| fact_sources | owner, fact, nullable document/chunk or manual user attestation, exact offsets/page and checksum; composite owner FKs |
| fact_conflicts / members | owner, normalized key/context, unresolved/resolved, fact links; transaction locks group, prevents proposal use while unresolved |
| documents | private object key, media/signature, byte size, sha256, state and deletion tombstone; unique owner/object key |
| document_chunks | owner/doc, ordinal, page/offsets, bounded text, optional vector(384), embedding model+version+dimension; owner/document composite FK; FTS GIN and measured vector HNSW optional |
| form_sessions / fields | origin only; expiry; field fingerprint, control, labels only as minimized; no current values, no path/query/fragment |
| answer_proposals / sources | session+field, status (`ready`,`needs_user_input`,`manual_only`,`conflict`), value, source references and per-field retrieval authorization; reject source not returned for same field, even if owned |
| approval_events | immutable user decision, proposal revision/fingerprint, timestamp; no browser fill authority to MCP |
| provider_consents | versioned provider, categories, purpose, granted/revoked, policy/version. Revocation checked immediately before dispatch |
| oauth_clients / grants | authorization-server identifiers, user, scopes, expiry, revocation; no stored bearer/refresh tokens in application tables |
| audit_events | owner, action, opaque identifiers, timestamp, minimal result; no raw content; lifecycle policy |
| deletion_jobs | owner/tombstone, inventory, steps, retry/verification state, deletion timestamps and backup exceptions |

R: state transition service, not LLM, enforces candidate→verified only through human action; editing a verified value creates new version requiring confirmation. Conflict resolution atomic and verified by user. Cascading logical dependencies don't by themselves delete object storage; use deletion workflow. Document deletion first denies reads/retrieval, then removes source object, chunks/vectors, candidate facts and dependent evidence/proposals; user-verified facts derived exclusively from a deleted source become invalid/unusable or are separately reconfirmed as manual facts (owner decision). Failed steps retry and never claim completion. Account deletion revokes sessions/grants, denies new access, removes objects, relational rows, jobs and provider-held data where supported; backup residuals clearly reported.

Search must use user JWT/RLS or an explicitly user-scoped authorized repository; SQL function is SECURITY INVOKER, schema-qualified, validated query and filtered by owner and non-deleted document. Test vector and FTS queries and FK attacks as user A/B/anon plus any privileged path. Indexing strategy and pgvector dimensions require measurements; no cross-model vector comparisons.
