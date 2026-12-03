---
name: artifacts
description: Layout of the ai-orchestrator run folder (.orchestrator/<key>/), the ticket.md format and the state.json schema. Preloaded into the orchestrator and every subagent.
---

# Run artifacts

Agents never pass work to each other through conversation. Each step reads the files it needs and writes its result to a file in the run folder.

## Run folder

All paths are relative to the repository (worktree) root. `<key>` is the ticket key (e.g. `PROJ-123`, `gh-42`, `txt-20261129-1530`).

```
.orchestrator/<key>/
├── ticket.md          ← tracker adapter (orchestrator)
├── spec.md            ← analyst
├── plan.md            ← planner
├── tasks/NN-report.md ← implementer, one per task (NN = 01, 02, ...)
├── tests-report.md    ← test-writer
├── verify.md          ← verifier (overwritten on each run)
├── review.md          ← reviewer (overwritten on each round)
├── cr.md              ← publisher
└── state.json         ← orchestrator only
```

`.orchestrator/` is listed in `.git/info/exclude`. It must never be committed.

## Project config (`.orchestrator.yml`, repo root, optional)

Local to the repo (usually listed in `.git/info/exclude`). Every key is optional; defaults keep the standard flow.

```yaml
tracker:                 # domain → adapter name (tracker-<name>)
  example.atlassian.net: jira
host:                    # domain → adapter name (host-<name>)
  gitlab.example.com: gitlab
adapters:                # adapter name → absolute path to a local SKILL.md (wins over the plugin's skill)
  tracker-jira: /abs/path/.claude/skills/tracker-jira/SKILL.md
  host-gitlab: /abs/path/.claude/skills/host-gitlab/SKILL.md
publish:
  commit: true           # false → never git add/commit; changes stay in the working tree
  push: true             # false → never push, never create or update a CR (implied by commit: false)
tracker_on_done:
  transition_to: null    # e.g. "Code Review" — target status the ticket is moved to after publish
  comment: true          # false → no comment on the ticket
```

Adapter-specific sections (`jira:`, `gitlab:`, …) are read by those adapters only.

## Adapters

To use adapter `tracker-<name>` / `host-<name>`:
1. If `.orchestrator.yml` `adapters:` has a path for it, `Read` that SKILL.md and follow it (run its commands from the repo root; files it references are next to it).
2. Otherwise load the plugin skill `ai-orchestrator:tracker-<name>` / `ai-orchestrator:host-<name>` with the Skill tool.

Adapter contract:
- tracker: `fetch` (→ `ticket.md`), optional `comment`, optional `transition(status)` — move the ticket to the workflow status with that name (pick the transition whose **target status** matches, not the transition's own name); report the status it landed in.
- host: `default_branch`, `push`, `create_cr`.

## ticket.md (same format for every tracker)

```markdown
---
key: PROJ-123
source: github | jira | gitlab | linear | text
url: <ticket URL, or empty for text>
title: <title>
labels: [a, b]
---
## Description
<body, verbatim>

## Comments
<author, date: text — oldest first; omit section if none>

## Related
<linked tickets / PRs / docs; omit section if none>
```

## spec.md (analyst)

First line: `Branch: <name>` — the proposed work branch, following the project's naming convention (the line below it may say where the convention came from, e.g. `<!-- convention: recent branches feat/… -->`). The user can change it at approval.

Then sections, in this order:
1. **Goal** — what must be true when done, in 1–3 sentences.
2. **Context** — relevant files, modules and existing behaviour (with paths).
3. **Requirements** — numbered, testable.
4. **Acceptance criteria** — numbered; each is something a person can check by hand. These become "How to verify manually" in the CR.
5. **Out of scope**.
6. **Open questions** — anything ambiguous. If non-empty and blocking, the analyst returns `need_human`.

## plan.md (planner)

A numbered list of small tasks. Each task: title, files it touches, what "done" means. Tasks are ordered so each one leaves the code compiling. Format each task header as `## Task NN: <title>`.

## state.json (orchestrator only)

```json
{
  "key": "PROJ-123",
  "ticket_url": "https://...",
  "tracker": "github",
  "host": "github",
  "branch": "feat/PROJ-123-short-slug",
  "base": "main",
  "stage": "prepare | analyse | await_approval | plan | implement | test | verify | review | publish | done | blocked",
  "tasks": [{"id": "01", "title": "...", "status": "pending | done | failed"}],
  "attempts": {"verify": 0, "review": 0, "escalated": false},
  "publish": {"commit": true, "push": true},
  "cr_url": null,
  "transitioned_to": null,
  "history": [{"stage": "analyse", "status": "ok", "summary": "..."}]
}
```

`branch` is `null` until the spec is approved; then it holds the name from `spec.md`'s `Branch:` line (or the user's correction).
