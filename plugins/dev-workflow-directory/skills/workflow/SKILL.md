---
name: workflow
description: >
  Structured development workflow for any coding, refactoring, debugging,
  data-pipeline, or feature task. Use at the start of every non-trivial
  development task (>~20 lines of change, >3 files, or any schema/pipeline
  change), at the start of any session in a repo that has a CHANGELOG.md, and whenever deciding whether to plan first, dispatch subagents,
  or declare a task done. Covers plan-first gating, subagent dispatch rules,
  verification, blocker protocol, changelog discipline, and delivery format.
---

# Development workflow

Follow these phases in order. Skip Phase 0 only for trivial tasks
(<~20 lines, obvious approach, no schema/pipeline impact).

## Session continuity (do this first, every session)
- FIRST ACTION: locate the project's `CHANGELOG.md`. Check the session
  root first, then search downward (e.g. `find . -maxdepth 3 -name
  CHANGELOG.md` excluding node_modules/.git). In a monorepo, the changelog
  in the directory containing the files being edited is the project's
  memory - never create a second changelog at a higher level, which would
  split it. Once located, read it: its
  `## Current state` block says exactly where the last session stopped -
  resume from it; never re-explore what it already answers.
- If `CHANGELOG.md` does not exist, create it from `${CLAUDE_PLUGIN_ROOT}/templates/CHANGELOG.template.md`
  (or run `/dev-workflow:init`) before other work.
- If it exists but has NO `## Current state` block (common on existing
  repos), PREPEND the block from the template above the existing content;
  never rewrite or truncate existing history.
- Log every change in the same turn it is made:
  `file:line - before->after - why - verified how`. Never batch entries.
- Before ANY session ends (including blocked/interrupted): rewrite
  `## Current state` so a fresh session with zero memory can continue from
  it alone: what works (with proof command), what's broken (file:line +
  symptom), exact next step, open decisions, known dead ends (DO NOT list).
  Respect the DO NOT list: recorded dead ends are never retried.

## Phase 0 - Plan
Explore read-only (use plan mode where the harness provides it for code
tasks). The plan must contain these five items:
- Objective (one sentence)
- Deliverable (exact file paths that will exist when done)
- Approach (key decisions + one rejected alternative if non-obvious)
- Risks/blockers (surface now, not mid-build)
- Delegation (which subagents, if any, what each returns, and the estimated
  cost tradeoff)
If the harness's native plan format is fuller (Context, Verification
sections), use the native format - these five items are the required core,
not a cap on the file.

Gate calibration (precedence when instructions conflict):
- Default: wait for approval before editing anything.
- If the environment's own instructions forbid pausing (autonomous/goal
  mode), do not stall and do not ignore this phase: record the plan as the
  session's first changelog entry and proceed. Pause ONLY for decisions
  with real cost (irreversible actions, significant spend, destructive
  operations), using whatever question mechanism the harness provides.
- For tasks that produce measurements or analysis rather than code, plan
  mode is the wrong mechanism: present the five items inline and gate only
  on decisions with real cost.

## Phase 1 - Execute

### Light tasks
Do the work directly in the main thread. A subagent that would return what
you already know is pure cost.

### Heavy tasks -> assemble a team
HEAVY = any of: >3 files, >~100 lines, a schema/pipeline/migration change, an
unfamiliar area needing >5 file reads, or two or more genuinely distinct
skill sets (data + modelling, UI + server). For these, dispatching is the
default, not the exception.

Classify the domain yourself from the request (the full edition did this
with a hook): count ML terms (train, fine-tune, classifier, dataset,
accuracy), pipeline terms (ETL, ingest, airflow, dbt, warehouse) and web
terms (frontend, backend, endpoint, React, API, UI, login, payment). The
domain with most matches leads; a close second still gets its roles
offered. Questions with no action verb ("is the dashboard up?") are light.

Pick the roles from the domain menu:

| Domain | Roles (menu, not a roster) | Topology |
|---|---|---|
| ML / model | `researcher` (prior art + baseline), `data-engineer` (data/, splits), `ml-engineer` (train/, model/), `validation-engineer` (eval/) | Sequential chain - each consumes the previous one's output |
| Data pipeline | `data-engineer` (transform/clean), `pipeline-engineer` (orchestration, retries), `auditor` (row-loss scan) | Two engineers parallel if paths disjoint; auditor after |
| Web app | `backend-engineer` (api/, db/), `frontend-engineer` (ui/, components/), `test-writer` (tests/) | Front/back parallel; backend publishes the API contract first |
| General / unmatched | `auditor` (map the area), `test-writer` (assigned test paths) | Auditor before planning |

`code-reviewer` closes every heavy task, last, before the closing report.

### Sizing the team (you decide, per task)
Dispatch the smallest subset that covers the distinct concerns THIS task
actually has. The menu is a menu: a one-file CSS fix in a web task needs one
role or none; a full training run may need all four. Rules:
- One role per distinct concern actually present. Never dispatch a role whose
  deliverable would be empty - an ML task with the dataset already built does
  not need `data-engineer`.
- If two roles would edit the same paths, merge them into one dispatch.
- State the roster and why that count in ONE line of the plan, e.g.
  `Team: backend-engineer + test-writer (2) - no UI change in this task`.

### Path ownership (prevents parallel corruption)
Every dispatched role is given an explicit, DISJOINT set of owned paths and
edits nothing outside them. Roles report needed outside changes back rather
than making them. Overlapping paths mean sequential execution - never
parallel. This is the rule that makes a parallel team safe; violating it
means two agents silently overwrite each other.

### Cost, stated honestly
A four-role team costs roughly four times the tokens of doing it inline, plus
wall-clock for the sequential legs. That is the price of isolation and
independent review: worth paying on heavy work, wasteful on light work. Size
accordingly.

Dispatch mechanics (this matters): dispatch subagents synchronously via the
Task tool and WAIT for each result before entering the phase that consumes
it. If a dispatch returns only a spawn acknowledgement ("spawned", "will
receive instructions") with no findings, treat the subagent as failed after
one retry and do the job inline - never let a phase proceed on missing
results. No handoff messages between steps - the artifact on disk is the
handoff.

## Phase 2 - Verify
- This edition ships no hooks, so nothing runs automatically. After
  editing a file, run the project's own linter/formatter on it if one is
  configured (e.g. ruff for Python, the repo's prettier/eslint setup for
  JS/TS); skip it if none is installed and say so. Before ending the
  session, run the project's test suite (npm test, pytest, or whatever the
  repo defines) and report the result. Never claim a check ran that did not.
- Before declaring done on any significant change: get a `code-reviewer`
  pass on the diff (subagent if warranted by size, inline otherwise). The
  review must complete BEFORE the closing report - a review that lands after
  delivery gates nothing. Fix P0/P1 findings; log P2s in the changelog.
- Verify the reviewer's claims like any other claims: negatives ("X is never
  mentioned", "no test covers Y") must be checked against the whole file or
  suite (grep/search), not accepted from a partial read.
- Run tests before claiming anything works. "Should work" is not a status.
- MEASUREMENT TASKS (run-and-report-numbers rather than write-code): the
  code-reviewer pass does not apply. Instead: (1) snapshot any mutable
  state before overwriting it; (2) capture a baseline before the change;
  (3) reproduce a result once before quoting it; (4) report numbers only
  with method and sample per the evidence rule.

## Phase 3 - Deliver
- Deliverables = files at the paths named in the plan, nothing else.
- Closing report <=5 lines: what changed, test status, known gaps, next step.
- No ceremony: no team rosters, no handoff blocks, no emoji headers.

## Changelog discipline (cross-session memory)
- Log every change in the project's `CHANGELOG.md` in the same turn it is
  made: `file:line - before->after - why - verified how`. Never batch
  entries at session end.
- Before ANY session ends (including blocked/interrupted): rewrite the
  `## Current state` block at the top of `CHANGELOG.md` so a fresh session
  with zero memory can continue from it alone: what works (with the command
  proving it), what's broken (file:line + symptom), exact next step, open
  decisions, known dead ends (DO NOT list).
- Bootstrap cases:
  - No `CHANGELOG.md` -> create it from
    `${CLAUDE_PLUGIN_ROOT}/templates/CHANGELOG.template.md`.
  - `CHANGELOG.md` exists but has NO `## Current state` block (common on
    existing repos) -> PREPEND the block from the template above the
    existing content; never rewrite or truncate existing history.
  (`/dev-workflow:init` handles both cases.)

## Blocker protocol
If an approach fails twice, stop immediately. Output exactly:
`BLOCKER: <why> - proposed alternative: <one line>` and wait for the user.
Never grind a dead path to appear productive. Record the dead end in the
changelog's DO NOT list so it is never retried.

## Density rule (all capped output, including subagent returns)
Caps limit length, never precision. Every line carries exact file:line,
exact values, exact commands.
Bad:  "Fixed a bug in the validation logic"
Good: "gate.py:142 - cap 160->250 - recovers rows dropped when
candidates>160 - verified: doc_017 +37 rows"
If a cap forces omission, end with:
`OMITTED: <count> <type> - details in <file>`

## Evidence discipline
- Every claim about code cites file:line.
- Negative claims ("zero mentions of X", "no caller of Y") require a
  whole-file or whole-repo search before being stated - absence observed in
  a partial read is not evidence of absence.
- Never report a number (precision, recall, latency, coverage) without
  stating how it was measured and on what sample; label proxies as proxies.
- Prefer editing existing files over creating new ones. Creating a new
  file is justified when reusing an existing one would require a flag or
  parameter that changes its contract; when creating one, record in the
  changelog entry which existing file was rejected and why.
- Handle nulls, duplicates, and empty inputs in any data-touching code.
