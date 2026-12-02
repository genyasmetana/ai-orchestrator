# ai-orchestrator

Плагін для Claude Code: даєш посилання на тікет (або текст) — оркестратор сам доводить його до запиту на злиття (PR/MR).

```
тікет → analyst → ⏸ ти кажеш «ок» → planner → implementer → test-writer
      → verifier (↺ фікси) → reviewer (↺ фікси) → publisher → PR
```

Оркестратор нічого не робить руками — лише керує сабагентами, кожен з яких працює у своєму чистому контексті. Обмін між ними — через файли в `.orchestrator/<ключ>/`.

Дизайн: [docs/superpowers/specs/2026-11-27-orchestrator-design.md](docs/superpowers/specs/2026-11-27-orchestrator-design.md)

## Запуск

```bash
cd <твій репо>
claude -w <назва> --plugin-dir ~/Documents/Study/ai-orchestrator --agent ai-orchestrator:orchestrator
```

Потім у сесії:

```
зроби https://github.com/<owner>/<repo>/issues/<n>
```

або просто встав текст тікета.

- `-w <назва>` — сесія працює в окремому git worktree (`.claude/worktrees/<назва>`), твоя робоча копія не зачіпається.
- Після `spec.md` оркестратор зупиниться і чекатиме твого «ок». Там же покаже назву гілки — вона береться з конвенцій проєкту (`.orchestrator.yml` → `CLAUDE.md`/`CONTRIBUTING.md` → як названі останні гілки). Можна змінити у відповіді.
- Продовжити перервану роботу: `продовж <ключ>`.

## Що підтримується (v1)

| | Платформа |
|---|---|
| Трекер | GitHub Issues, вставлений текст / локальний файл |
| Хостинг коду | GitHub |

Jira, GitLab, Linear, Bitbucket — наступні адаптери (`skills/tracker-*`, `skills/host-*`).

## Вимоги

- Claude Code
- `gh` (GitHub CLI), залогінений: `gh auth login`

## Структура

```
.claude-plugin/plugin.json
agents/      orchestrator + analyst, planner, implementer, test-writer, verifier, reviewer, publisher
skills/      agent-report, artifacts (спільні) + адаптери tracker-github, tracker-text, host-github
docs/        дизайн
```

## Після злиття PR

```bash
git worktree remove .claude/worktrees/<назва>
git branch -D worktree-<назва>
```
