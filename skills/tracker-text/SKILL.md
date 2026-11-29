---
name: tracker-text
description: Tracker adapter for a ticket given as pasted text or as a path to a local file. Works with any platform, used when there is no link or no adapter for the link.
---

# Tracker adapter: pasted text or local file

## Recognise

- The user's input is not a URL and not a known ticket reference → it is the ticket text itself.
- The input is a path to an existing local file (`.md`, `.txt`) → read that file.

Ticket key: `txt-<YYYYMMDD-HHMM>` (current local time). If the text clearly contains its own key (e.g. `PROJ-123`), use that key instead.

## fetch → ticket.md

Write `.orchestrator/<key>/ticket.md` in the format from the `artifacts` skill:
- `source: text`, `url:` empty (or the file path).
- `title` — the first heading or first line, shortened to one line.
- `labels: []`.
- `## Description` — the full text verbatim.

## comment

Not supported. Skip silently.
