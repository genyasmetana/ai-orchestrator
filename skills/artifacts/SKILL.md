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
  "cr_url": null,
  "history": [{"stage": "analyse", "status": "ok", "summary": "..."}]
}
```

`branch` is `null` until the spec is approved; then it holds the name from `spec.md`'s `Branch:` line (or the user's correction).
