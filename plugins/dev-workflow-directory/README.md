# dev-workflow (directory edition)

A discipline layer for Claude Code: plan-first gating, session memory through a project changelog, context-isolated subagents, tier-calibrated code minimalism and a hard blocker protocol.

This is the Markdown-only edition published in the Claude plugin directory. It contains skills, slash commands and subagents, and no hooks or scripts.

## What you get

- **workflow skill**: plan, execute, verify, deliver. It covers when to plan first, how to size a subagent team, path ownership for parallel work, the blocker protocol and evidence rules.
- **code-minimalism skill**: keeps code as small as the project tier allows.
- **Session memory**: every change is logged to the project's `CHANGELOG.md`, and a `## Current state` block lets a fresh session resume where the last one stopped.
- **10 subagents**: auditor, code-reviewer, test-writer, researcher, data-engineer, ml-engineer, validation-engineer, backend-engineer, frontend-engineer, pipeline-engineer.
- **Commands**: `/dev-workflow:init` sets up or repairs the changelog, `/dev-workflow:status` shows the current state, `/dev-workflow:wrap` closes a session cleanly.

## Getting started

Open a project with the plugin enabled and run `/dev-workflow:init` once. After that the workflow skill picks up non-trivial tasks on its own.

## Full edition

The full edition on GitHub adds deterministic hooks: automatic resume context at session start, domain-team routing on each prompt, lint after edits and tests at session end. See the repository: https://github.com/Dhananjay625/dev-workflow

## License

MIT
