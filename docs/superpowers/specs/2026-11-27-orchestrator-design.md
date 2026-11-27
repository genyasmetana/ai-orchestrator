# AI Orchestrator — дизайн v1

Дата: 2026-11-27
Статус: чернетка, чекає апруву

## 1. Мета

Плагін для Claude Code, який бере GitHub issue і сам доводить його до draft Pull Request:
прочитати → зрозуміти → спланувати → написати код → написати тести → перевірити → зарев'юїти → закомітити → запушити → створити PR.

**Головний принцип:** контекст головного агента (оркестратора) лишається маленьким.
Оркестратор — менеджер, а не розробник. Важка робота відбувається в сабагентах, кожен у своєму чистому вікні.

## 2. Ключові рішення

| # | Рішення |
|---|---|
| 1 | Рушій — Claude Code, без власного коду (не Agent SDK) |
| 2 | Оркестратор — окремий агент `orchestrator.md`, сесія запускається від його імені через `--agent` |
| 3 | Форма поставки — плагін Claude Code у цій папці; під час розробки підключається через `--plugin-dir`, пізніше встановлюється глобально |
| 4 | Сабагенти обмінюються даними через файли-артефакти, а не через контекст оркестратора |
| 5 | Кожен сабагент повертає оркестратору рівно 3 рядки (`status / summary / artifact`) |
| 6 | Джерело тікетів — GitHub Issues (`gh issue view`); також локальний файл або текст |
| 7 | Ціль — GitHub, draft PR через `gh pr create --draft` |
| 8 | Одна зупинка для людини — після `spec.md` |
| 9 | Один коміт на тікет |
| 10 | Робота в окремому git worktree, робоча копія користувача не зачіпається |
| 11 | Плагін задає **процес**, цільовий репо задає **правила** (`CLAUDE.md`, свої агенти/skills). При конфлікті: про код перемагає репо, про процес — плагін |

## 3. Запуск

```bash
cd <будь-який репо>
claude -w <issue> --plugin-dir ~/Documents/Study/ai-orchestrator --agent orchestrator
> зроби #208
```

## 4. Структура плагіна

```
ai-orchestrator/
├── .claude-plugin/
│   └── plugin.json
├── agents/
│   ├── orchestrator.md     ← головний, тільки керує
│   ├── analyst.md
│   ├── planner.md
│   ├── implementer.md
│   ├── test-writer.md
│   ├── verifier.md
│   ├── reviewer.md
│   └── publisher.md
├── skills/
│   ├── agent-report/       ← формат 3-рядкової відповіді (спільний для всіх сабагентів)
│   └── artifacts/          ← структура .orchestrator/<issue>/ і state.json
└── docs/
```

## 5. Ролі

### Orchestrator (головна сесія)
- Знає потік, етапи, петлі, ліміти; веде `state.json`.
- Викликає сабагентів, отримує від них 3 рядки, вирішує, що далі.
- **Не читає код, диф і логи.** Дозволені інструменти: `Agent` (виклик сабагентів), `Bash` (лише `gh`, `git`), `Read`/`Write` (лише `state.json` і короткі резюме).
- Підготовка (без сабагента): `gh issue view` → `ticket.md`; переконатись, що гілка `agent/<issue>-<slug>` від свіжого `origin/<default>`; додати `.orchestrator/` у `.git/info/exclude`.

### Сабагенти

| Агент | Читає | Пише | Інструменти |
|---|---|---|---|
| analyst | `ticket.md`, код, docs репо | `spec.md` | Read, Grep, Glob, Write |
| planner | `spec.md`, код | `plan.md` | Read, Grep, Glob, Write |
| implementer | `spec.md`, своя задача з `plan.md`, `verify.md`/`review.md` при фіксі | код, `tasks/NN-report.md` | Read, Grep, Glob, Edit, Write, Bash |
| test-writer | `spec.md`, код | тести, `tests-report.md` | Read, Grep, Glob, Edit, Write, Bash |
| verifier | `CLAUDE.md`/`package.json` (команди) | `verify.md` | Read, Bash, Write |
| reviewer | `spec.md`, `git diff` | `review.md` | Read, Grep, Glob, Bash, Write |
| publisher | `spec.md`, звіти | коміт, push, PR, `pr.md` | Read, Bash, Write |

`spec.md` містить: що треба зробити, де в коді, критерії готовності, що поза скоупом, відкриті питання.

## 6. Потік

```
підготовка → analyst → ⏸ ЛЮДИНА → planner → implementer (по задачі, свіже вікно на кожну)
   → test-writer → verifier ──червоно──→ implementer (фікс), макс. 3 спроби
                      │ зелено
                      ↓
                   reviewer ──зауваження──→ implementer → verifier, макс. 2 кола
                      │ OK
                      ↓
                   publisher → draft PR
```

**Зупинка після spec:** оркестратор показує резюме і шлях до `spec.md`. Користувач:
- «ок» → далі;
- правки руками у `spec.md` + «ок» → далі з його версією;
- зауваження текстом → analyst переписує.

**Ліміт вичерпано** або сабагент повернув `need_human` → оркестратор зупиняється і питає користувача.

**Відновлення:** якщо сесію перервано, оркестратор при «продовж #208» читає `state.json` і стартує з поточного етапу.

## 7. Контракт

### Відповідь сабагента
```
status: ok | fail | need_human
summary: <один рядок>
artifact: <шлях до файлу>
```
Нічого більше. Деталі — тільки у файлі.

### Артефакти
```
.orchestrator/<issue>/
├── ticket.md
├── spec.md
├── plan.md
├── tasks/NN-report.md
├── tests-report.md
├── verify.md
├── review.md
├── pr.md
└── state.json
```

### state.json
```json
{
  "issue": 208,
  "branch": "agent/208-status-badge-dot",
  "base": "develop",
  "stage": "verify",
  "tasks": [{"id": 1, "title": "...", "status": "done"}],
  "attempts": {"verify": 1, "review": 0},
  "history": [{"stage": "analyst", "status": "ok", "summary": "..."}]
}
```

## 8. Використання ресурсів цільового репо

- `CLAUDE.md` (кореневий і вкладені) — підтягується автоматично; з нього verifier бере команди тестів/лінту.
- Агенти репо (`.claude/agents/`) — оркестратор може викликати їх як додаткові перевірки. За замовчуванням: якщо в репо є свій reviewer, запускаються **обидва** — наш (відповідність `spec.md`) і їхній (правила проєкту).
- Skills репо — сабагенти мають інструкцію використовувати skill проєкту, якщо він підходить до їхньої задачі.
- `.claude/settings.json` репо — дозволи і hooks діють і на наших агентів.

## 9. Обмеження безпеки

- Ніколи не пушити в default/protected гілки, ніколи `--force`.
- PR тільки draft.
- Не запускати deploy/infra-скрипти, не чіпати `.env` і секрети.
- `.orchestrator/` ніколи не потрапляє в коміт (`.git/info/exclude`).

## 10. Що перевірити першим кроком реалізації

1. Як називається агент плагіна для `--agent` (`orchestrator` чи `ai-orchestrator:orchestrator`).
2. Чи може агент, запущений через `--agent`, викликати сабагентів (інструмент `Agent` у `tools`).
3. Як працює `-w`: від якої гілки створює worktree, де кладе, як називає гілку.
4. Чи можна технічно (hook або permissions) заборонити оркестратору `Read` поза `.orchestrator/`. Якщо ні — тримається на інструкції.

## 11. Перевірка самого оркестратора

1. Прогін на маленькому issue (UI-баг) у тестовому репо.
2. Прогін на середньому issue (кілька файлів, нові тести).

Критерії: PR адекватний задачі; тести зелені; петлі не зациклюються; контекст оркестратора наприкінці малий (перевірити через `/context`).

## 12. Поза скоупом v1

- Режим `--auto` без зупинок
- Jira / GitLab / Linear
- UI (Electron)
- Кілька тікетів паралельно
- Перехід на Agent SDK
- Доопрацювання PR за коментарями рев'ю
