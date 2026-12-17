# AGENTS.md — AI Coding Agent Instructions

## Mandatory reading
Before any work, read the repository README, all applicable `rules/*.md` files, and the target project's own instructions. Master specification: https://github.com/chsandeep829-bot/all-app-rules

## Required behavior
1. Inspect repository status, code, scripts, workflows, architecture, and critical user journeys before editing.
2. Preserve existing working features, APIs, integrations, and user data.
3. Identify requirements in a checklist; do not silently skip or invent requirements.
4. Work on the default branch when authorized and safe; do not create branches or pull requests unless requested or required by repository policy.
5. Use the existing stack and conventions. Avoid unrelated refactors and unnecessary dependencies.
6. Keep secrets out of source, client bundles, logs, screenshots, and commits.
7. Do not make destructive database changes, production payment changes, domain changes, or irreversible releases without approval.
8. If access, secrets, provider setup, or clarification is missing, state exactly what is needed and continue safe independent work.
9. Add/update tests and documentation with meaningful changes.
10. Review the final diff for regressions, secrets, broken imports, and unrelated edits.

## Required sequence
Inspect → plan → implement → test → review diff → deploy only when authorized → verify deployed behavior → report.

## Status honesty
- **Implemented:** code/configuration added.
- **Build verified:** production build passed.
- **Test verified:** named tests passed.
- **Integration verified:** real external integration exercised.
- **Deployed:** provider confirmed release.
- **Production verified:** critical production flows checked.

One status does not prove another. Never fabricate test results or deployment success.

## Final report
State what changed, files changed, checks and actual results, what is deployed, remaining manual setup/secrets/approvals, known limitations, and next required action.
