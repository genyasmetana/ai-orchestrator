---
name: tracker-github
description: Tracker adapter for GitHub Issues. Use to fetch a GitHub issue into ticket.md and to comment on it. Input is a github.com issue URL or owner/repo#N.
---

# Tracker adapter: GitHub Issues

Requires the `gh` CLI, authenticated (`gh auth status`). If it is missing or not logged in, stop and report `need_human` with the exact fix (`gh auth login`).

## Recognise

- `https://github.com/<owner>/<repo>/issues/<n>`
- `<owner>/<repo>#<n>`
- `#<n>` — only when the repo's `origin` is on github.com; use that repo.

Ticket key: `gh-<n>` (if the issue is in a different repo than `origin`, use `gh-<repo>-<n>`).

## fetch → ticket.md

```bash
gh issue view <n> --repo <owner>/<repo> --json number,title,body,labels,url,comments,state
```

Write `.orchestrator/<key>/ticket.md` in the format from the `artifacts` skill:
- `source: github`, `url`, `title`, `labels` from the JSON.
- `## Description` — the body verbatim.
- `## Comments` — each as `**<author.login>, <createdAt date>:** <body>`, oldest first.
- `## Related` — issue/PR references (`#123`, URLs) found in body/comments, if any.

If the issue is closed, still fetch it but mention `state: closed` to the user before continuing.

## comment (optional)

```bash
gh issue comment <n> --repo <owner>/<repo> --body "<text>"
```

Used once, after the CR is created: `Change request opened: <cr url>`. Do not change labels, assignees or state.

## transition

Not supported: GitHub issues have no workflow statuses. Report that the status was not changed.
