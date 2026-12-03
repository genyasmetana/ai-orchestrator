# ai-orchestrator

Плагін для Claude Code: даєш посилання на тікет (або текст) — оркестратор сам доводить його до запиту на злиття (PR/MR).

```
тікет → analyst → ⏸ ти кажеш «ок» → planner → implementer → test-writer
      → verifier (↺ фікси) → reviewer (↺ фікси) → publisher → PR
```

Оркестратор нічого не робить руками — лише керує сабагентами, кожен з яких працює у своєму чистому контексті. Обмін між ними — через файли в `.orchestrator/<ключ>/`.

Дизайн: [docs/superpowers/specs/2026-11-27-orchestrator-design.md](docs/superpowers/specs/2026-11-27-orchestrator-design.md)

## Запуск у звичайному чаті Claude Code (вкладка Code)

Плагін встановлений локально (один раз):

```bash
claude plugin marketplace add ~/Documents/Study/ai-orchestrator
claude plugin install ai-orchestrator@ai-orchestrator-local
```

У новому чаті (найкраще з увімкненим worktree), відкритому в потрібному репо:

```
/ai-orchestrator:orchestrate https://github.com/<owner>/<repo>/issues/<n>
```

Якщо чат не у worktree — оркестратор сам створить worktree.

Після змін у плагіні: підняти `version` у `plugin.json`, потім
`claude plugin marketplace update ai-orchestrator-local && claude plugin update ai-orchestrator@ai-orchestrator-local` і перезапустити чат.

## Запуск з терміналу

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

Jira, GitLab, Linear, Bitbucket — наступні адаптери (`skills/tracker-*`, `skills/host-*`). Поки їх немає в плагіні, проєкт може підключити власні локальні адаптери через `.orchestrator.yml` (див. нижче).

## Налаштування під проєкт: `.orchestrator.yml`

Необов'язковий файл у корені репо (зазвичай у `.git/info/exclude`). Повний формат — у `skills/artifacts/SKILL.md`, розділ «Project config». Приклад: Jira + GitLab, нічого не комітимо й не пушимо, а тікет після роботи переводимо в Code Review:

```yaml
tracker:
  mycompany.atlassian.net: jira
host:
  gitlab.mycompany.com: gitlab
adapters:                       # локальні адаптери (шлях до SKILL.md)
  tracker-jira: /abs/path/repo/.claude/skills/tracker-jira/SKILL.md
  host-gitlab: /abs/path/repo/.claude/skills/host-gitlab/SKILL.md
publish:
  commit: false                 # зміни лишаються незакоміченими у worktree
  push: false                   # без push і без MR
tracker_on_done:
  transition_to: "Code Review"  # цільовий статус тікета
  comment: false
```

Без цього файлу все працює як раніше: коміт → push → PR.

## Вимоги

- Claude Code
- `gh` (GitHub CLI), залогінений: `gh auth login`

## Структура

```
.claude-plugin/plugin.json
agents/      orchestrator + analyst, planner, implementer, test-writer, verifier, reviewer, publisher
skills/      orchestrate (весь потік), agent-report, artifacts (спільні) + адаптери tracker-github, tracker-text, host-github
docs/        дизайн
```

## Після злиття PR

```bash
git worktree remove .claude/worktrees/<назва>
git branch -D worktree-<назва>
```
