# Repository guidance

## Agent skills

### Issue tracker

Use this repository's GitHub Issues for specs and work. See `docs/agents/issue-tracker.md`.

### Domain docs

Use a single domain context. See `docs/agents/domain.md`.

## Workflow

- Read the README and relevant existing docs before changing anything.
- Read the applicable skill in `.agents/skills/` or at the pinned upstream source listed in `docs/agents/pocock-source.md`. Follow its process and record what actually ran.
- Use `writing-for-agents` for instruction changes and `code-review` to check standards and the requested scope.
- Use `pr` for pull request evidence and `handoff` for unfinished work. Use the linked project repos for application changes.
- Keep changes small. Run relevant checks and report exact commands and outcomes. Never claim unrun checks passed.
- Keep secrets and sensitive data out of issues, logs, and commits.

Keep the portfolio README accurate and links to owned projects valid. Use documentation review and handoff skills for changes. Apply engineering test skills in the project repos linked from the README.

## Skill source

See `docs/agents/pocock-source.md` for the pinned upstream revision and installation scope.

## Closeout

- Reference the issue in the PR without auto-closing it when main verification is required.
- Close the issue after the main checks pass. Record the exact commit and run link.

## Workflow evidence

Use the pull request template to record applicable skills, how they were
applied, test commands and results, and separate Standards and Spec reviews.
Record native invocation only when a trace exists. Label retrospective
red/green checks as retrospective. Record missing evidence and blockers.
