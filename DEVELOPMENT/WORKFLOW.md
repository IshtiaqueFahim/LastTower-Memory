# Development and Git Workflow

## Repositories
- Game: https://github.com/IshtiaqueFahim/LastTower
- Memory: https://github.com/IshtiaqueFahim/LastTower-Memory

## Game repository branches
- `main`: stable baseline.
- `develop`: approved integration baseline.
- Each task uses a dedicated branch from latest `develop`, e.g. `task/007-visual-polish`.
- Agents implement, test, document, commit, and push only their task branch.
- Reviewer inspects code diff, report, and evidence.
- User explicitly approves before task branches are merged into `develop`.
- No direct commits to `main` or `develop`; no agent merges.
- Do not merge `develop` into `main` unless explicitly asked.

## Memory repository
- Keep durable project decisions and protocols here.
- Publish each task report under `REPORTS/<AREA>/`, e.g. `REPORTS/DEVELOPMENT/` or `REPORTS/RELEASE/`.
- Use a dedicated report branch such as `report/007-visual-polish`; do not commit directly to memory repo `main`.
- Update durable memory only for user-approved decisions. Mark unapproved ideas **PROPOSED — NOT APPROVED**.
- Include both repository branch names and commit SHAs in the final report.

## Task report requirements
Include task ID/objective, agent/date, implementation summary, exact changed files, game branch/SHA, memory branch/SHA, tests actually run and results, evidence, known issues/risks, unverified claims, decisions requested, and PR links/merge status.

## Coordination
Check branch heads and latest reports before starting. Avoid duplicate work, stale baselines, and competing changes. If another agent's branch is unmerged, coordinate and state dependencies. Never claim a task is complete without evidence.
