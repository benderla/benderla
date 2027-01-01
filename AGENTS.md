# Repository guidance

## Agent skills

### Issue tracker

Use this repository's GitHub Issues for specs and work. See `docs/agents/issue-tracker.md`.

### Domain docs

Use a single domain context. See `docs/agents/domain.md`.

## Workflow

- Read the README and relevant existing docs before changing anything.
- Read the applicable `.agents/skills/<name>/SKILL.md` and follow its process. Record which skills actually ran and any steps that could not run.
- Use `grill-with-docs` for unresolved design decisions, `to-spec` for agreed requirements, and `to-tickets` for small testable issues when those skills are available.
- Use `implement`, `tdd`, and `code-review` for behavior changes. Agree on public test boundaries before writing tests. Use `diagnosing-bugs` for reproducible defects.
- Use `pr` for pull request evidence and `handoff` for unfinished work. Use `retro` when reviewing a completed session.
- Keep changes small. Run relevant checks and report exact commands and outcomes. Never claim unrun checks passed.
- Keep secrets and sensitive data out of issues, logs, and commits.

Keep the portfolio README accurate and links to owned projects valid. Use documentation review and handoff skills for changes. Apply engineering test skills in the project repos linked from the README.

## Skill source

See `docs/agents/pocock-source.md` for the pinned upstream revision and installation scope.
