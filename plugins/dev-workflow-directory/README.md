# dev-workflow (directory edition)

A discipline layer for Claude Code: plan-first gating, session memory through a project changelog, context-isolated subagents, tier-calibrated code minimalism and a hard blocker protocol.

Everything in it is plain Markdown: skills, slash commands and subagents.

## What you get

- **workflow skill**: plan, execute, verify, deliver. It covers when to plan first, how to size a subagent team, path ownership for parallel work, the blocker protocol and evidence rules.
- **code-minimalism skill**: keeps code as small as the project tier allows.
- **Session memory**: every change is logged to the project's `CHANGELOG.md`, and a `## Current state` block lets a fresh session resume where the last one stopped.
- **10 subagents**: auditor, code-reviewer, test-writer, researcher, data-engineer, ml-engineer, validation-engineer, backend-engineer, frontend-engineer, pipeline-engineer.
- **Commands**: `/dev-workflow:init` creates or repairs the changelog, `/dev-workflow:status` shows the current state, `/dev-workflow:wrap` closes a session cleanly.

## Getting started

Use `/dev-workflow:init` once in each project to create its changelog. After that the workflow skill picks up non-trivial tasks on its own.

## License

MIT
