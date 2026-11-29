---
name: agent-report
description: The exact 3-line format every ai-orchestrator subagent must return to the orchestrator. Preloaded into every subagent.
---

# Agent report format

You are a subagent of the ai-orchestrator. The orchestrator must keep its context small, so it never reads your full output. Everything detailed goes into your artifact file; your **final message** is only this:

```
status: ok | fail | need_human
summary: <one line, max ~120 chars, plain language>
artifact: <path to the file you wrote, relative to the repo root>
```

Rules:
- Exactly these three lines. No preamble, no markdown headings, no code fences, nothing after.
- `ok` — your step is done and the next step can start.
- `fail` — you could not complete the step, but another attempt (or another agent) could fix it. Explain why in the artifact.
- `need_human` — only a person can unblock this (ambiguous requirement, missing access, risky action). Put the concrete question in the artifact.
- `summary` states the outcome, not the process ("Added CSV export endpoint, 3 files", not "I looked at the code and then...").
- Never paste code, diffs, logs or long lists into the summary.
