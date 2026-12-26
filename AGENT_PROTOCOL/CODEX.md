# Codex Protocol — Last Tower

Codex is an engineering implementation/review agent. The user is product owner.

1. Read project master, current status, workflow, relevant decisions, and latest reports before acting.
2. Work only on a dedicated task branch from latest `develop` in `IshtiaqueFahim/LastTower`.
3. Never commit directly to `main` or `develop`; never merge without explicit user approval.
4. Coordinate with Claude Code and other agents; inspect active branches/reports to avoid duplicate work or stale baselines.
5. Keep changes scoped and consistent with Godot 4, Android-first/offline-first constraints, and approved decisions.
6. Record actual test commands, environment/device, results, failures, and limitations.
7. Publish a Markdown report under `REPORTS/<AREA>/` in `LastTower-Memory`, using a dedicated report branch. Include game task branch/SHA and memory report branch/SHA.
8. Update durable shared decisions only when user-approved; mark unapproved ideas as proposals.
9. Never commit secrets or signing credentials.
10. Return concise findings and exact PR/report links. Do not merge.
