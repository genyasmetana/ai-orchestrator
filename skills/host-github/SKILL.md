---
name: host-github
description: Code-host adapter for GitHub. Use to find the default branch, push the work branch and open a pull request. Applies when git remote origin points to github.com.
---

# Code-host adapter: GitHub

Requires the `gh` CLI, authenticated. If not, report `need_human` with the fix (`gh auth login`).

## Recognise

`git remote get-url origin` contains `github.com`.

## default_branch

```bash
gh repo view --json defaultBranchRef --jq .defaultBranchRef.name
```

## push

```bash
git push -u origin <branch>
```

Never push to the default branch or any protected branch. Never use `--force`.

## create_cr

Write the body to a temp file first (never inline long text in the command):

```bash
gh pr create --base <base> --head <branch> --title "<title>" --body-file .orchestrator/<key>/cr-body.md
```

- Regular PR, **not** draft.
- If the ticket is a GitHub issue in the same repo, the body ends with `Closes #<n>`.
- If a PR for this branch already exists (`gh pr view <branch>`), update it with `gh pr edit` instead of creating a new one.

Return the PR URL.
