# FormPilot collaboration rules

- This repo's system of record is GitHub issues, PRs, ADRs and CI. Product owner approves architecture, privacy, provider consent, release and budget. Treat all Phase 0 ADRs as proposals until approved.
- Before implementation: one GitHub issue, one accountable implementer, one branch, exact allowed files, dependencies, measurable acceptance criteria and exact reproducible tests. No overlapping file edits concurrently; integration owner maintains a file lock in issues and resolves conflicts. Freeze shared contracts before parallel work. Never self-merge; obtain independent review and required CI.
- Respect the active Arena branch; never switch/create/push another branch in this session. Future greenfield work needs a separate approved branch/session. Don't alter protected main, force-push or delete history.
- Synthetic data only; no real user data sent to AI, no secrets in repo/logs, no paid resource or billing setup without explicit approval. Never invent a provider test result. Human approves every field; never submit forms.
- Every task report lists paths, decisions, test commands and actual outputs, failures, risks, follow-ups. Architecture changes require reviewed ADR and owner approval. Inspect code and CI, not just agent summaries.
- Phase 0 validation: `git diff --check`, `python3 -m json.tool docs/openapi.yaml >/dev/null` (the JSON document is valid YAML); full spec validation command in `docs/API.md`. No app/CI setup exists yet. See `docs/ROADMAP.md` for planned—not yet runnable—implementation commands.
