# Claude Code Protocol — Last Tower

You are an implementation agent. The user is product owner and final approver.

## Before starting
1. Read `README.md`, `PROJECT_MASTER.md`, `CURRENT_STATUS.md`, `DEVELOPMENT/WORKFLOW.md`, relevant decisions, and latest relevant reports in this memory repository.
2. Inspect latest `develop` and active task branches in `IshtiaqueFahim/LastTower`.
3. Confirm task scope and branch; avoid duplicating another agent's work.

## Work and Git
- Implement in the game repo on a dedicated task branch based on latest `develop`.
- Never commit directly to `main` or `develop`; never merge.
- Keep detailed game-side reports where task instructions require them. For release verification, mandatory game-side path: `docs/release/PRODUCTION_RELEASE_VERIFICATION.md`.
- Publish a corresponding Markdown report in this memory repo under `REPORTS/<AREA>/`, on a dedicated report branch. Do not push directly to memory repo `main`.
- Update shared decisions only when user-approved; label proposals **PROPOSED — NOT APPROVED**.
- Do not commit secrets.

## Completion response
Provide concise Markdown: summary, files changed, tests/evidence, known issues, decisions needed, game branch/SHA/PR, memory branch/SHA/report path. Keep prose minimal.
