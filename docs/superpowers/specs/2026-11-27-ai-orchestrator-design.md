# AI Orchestrator — дизайн MVP

**Дата:** 2026-11-27
**Статус:** чернетка для погодження

## Що це

Демо-застосунок: користувач вводить велику задачу (наприклад, «Порівняй NestJS і Fastify для стартапу і дай рекомендацію»). Система:

1. **Планує**: агент-планувальник (Claude) розбиває задачу на 3–6 послідовних кроків.
2. **Виконує**: агент-виконавець проходить кроки по черзі. Кожен крок бачить задачу і результати попередніх кроків.
3. **Зводить**: агент-редактор збирає фінальну відповідь у Markdown.
4. **Показує прогрес наживо**: UI отримує оновлення через SSE (статус задачі, статуси кроків, їхні результати).

## Архітектура

```
[Next.js web] --REST--> [NestJS api] --BullMQ--> [Worker (той самий процес)] --> Claude API
      ^                      |                          |
      +-------SSE------------+<----- EventEmitter ------+
                             |
                        PostgreSQL (Prisma)      Redis (черга)
```

- **Один процес NestJS** обслуговує HTTP і BullMQ-воркер. Події прогресу йдуть через in-process EventEmitter → SSE. Для MVP з одним інстансом цього достатньо. При масштабуванні на кілька інстансів події треба буде пустити через Redis pub/sub (поза скоупом MVP).
- **Один job на задачу** (`run`). Прогрес зберігається в БД, тому повторна спроба (BullMQ `attempts: 2`) продовжує з першого незавершеного кроку і не планує задачу наново.
- **LLM за абстракцією** `LlmService` (abstract class як DI-токен). Тести підміняють її фейком, і в тестах немає мережевих викликів.

## Модель даних

- `Task`: `id`, `prompt`, `status` (PENDING | PLANNING | RUNNING | DONE | FAILED), `result?`, `error?`, `createdAt`, `updatedAt`
- `Step`: `id`, `taskId`, `index`, `title`, `instruction`, `status` (PENDING | RUNNING | DONE | FAILED), `output?`; унікальність `(taskId, index)`

## API

| Метод | Шлях | Опис |
|---|---|---|
| GET | `/health` | `{status: "ok"}` |
| POST | `/tasks` | `{prompt}` (5–4000 символів) → створює задачу і ставить job; rate limit на IP |
| GET | `/tasks` | останні 20 задач |
| GET | `/tasks/:id` | задача з кроками; 404, якщо немає |
| GET (SSE) | `/tasks/:id/events` | знімок задачі одразу і після кожної зміни; закривається на DONE/FAILED |

## LLM

- SDK `@anthropic-ai/sdk`, модель з env `ANTHROPIC_MODEL` (за замовчуванням `claude-opus-5-5`), `effort: "medium"` задано явно.
- Планувальник: `client.messages.parse` + Zod-схема (structured outputs).
- Виконавець і редактор: `client.beta.messages.create` з `fallbacks: "default"` (server-side fallback при відмові моделі).
- `stop_reason === "refusal"` → `LlmRefusalError` → крок і задача FAILED.

## Деплой

Railway, один проєкт: сервіси `api` (Dockerfile), `web` (Dockerfile), PostgreSQL, Redis. Захист від спалення токенів: rate limit на `POST /tasks` і ліміт витрат в Anthropic Console.

## Поза скоупом MVP

Паралельне виконання кроків, tool use (вебпошук), авторизація користувачів, облік вартості токенів, Redis pub/sub для подій, граф кроків (React Flow).
