# AI Orchestrator MVP — план реалізації

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Демо, де Claude розбиває задачу на кроки, виконує їх через чергу і показує прогрес наживо у вебінтерфейсі; задеплоєно на Railway.

**Architecture:** pnpm-монорепо: `apps/api` (NestJS: REST + SSE + BullMQ-воркер в одному процесі, Prisma/PostgreSQL, Redis) і `apps/web` (Next.js App Router). Один BullMQ job на задачу; прогрес зберігається в БД, тож повторна спроба продовжує з незавершеного кроку. LLM схована за абстракцією `LlmService`, тести використовують фейк.

**Tech Stack:** Node 22, pnpm, TypeScript, NestJS (Express), Prisma 6, PostgreSQL 17, BullMQ + ioredis, Redis 7, `@anthropic-ai/sdk` + Zod, `@nestjs/event-emitter`, `@nestjs/throttler`, Jest + Supertest, Next.js + Tailwind + react-markdown, Docker, Railway.

**Spec:** `docs/superpowers/specs/2026-11-27-ai-orchestrator-design.md`

## Global Constraints

- Node.js 22, pnpm 10 (`corepack enable`).
- Prisma фіксуємо на major 6 (`prisma@6`, `@prisma/client@6`), генератор `prisma-client-js`.
- Модель Claude береться з env `ANTHROPIC_MODEL`, за замовчуванням `claude-opus-5-5`; у кожному запиті явно `output_config.effort: "medium"`.
- Секрети тільки в `.env` (у git не потрапляє); `.env.example` і `.env.test` комітимо без секретів.
- Тести бекенду ходять у справжній Postgres і Redis з `docker compose`; у Claude API тести не ходять ніколи.
- Порти локально: api `3000`, web `3001`.
- Кожен коміт закінчується рядком `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`.

---

## Структура файлів

```
ai-orchestrator/
├── package.json                 # root scripts
├── pnpm-workspace.yaml
├── docker-compose.yml           # postgres + redis для локалки й тестів
├── .gitignore  .dockerignore
├── README.md
├── apps/api/
│   ├── Dockerfile
│   ├── .env.example  .env.test
│   ├── prisma/schema.prisma
│   ├── src/
│   │   ├── main.ts
│   │   ├── app.setup.ts               # CORS, ValidationPipe, trust proxy (спільне для main і тестів)
│   │   ├── app.module.ts
│   │   ├── health.controller.ts
│   │   ├── prisma/prisma.service.ts   # + prisma.module.ts, prisma.service.spec.ts
│   │   ├── llm/
│   │   │   ├── llm.service.ts         # абстракція + типи + LlmRefusalError
│   │   │   ├── prompts.ts             # системні промпти + побудова вхідних повідомлень
│   │   │   ├── anthropic.client.ts    # DI-токен клієнта
│   │   │   ├── anthropic-llm.service.ts (+ .spec.ts)
│   │   │   └── llm.module.ts
│   │   ├── orchestrator/
│   │   │   ├── events.ts              # TASK_UPDATED
│   │   │   ├── orchestrator.service.ts (+ .spec.ts)   # план → кроки → зведення
│   │   │   ├── orchestrator.queue.ts  # назва черги + тип job
│   │   │   ├── orchestrator.processor.ts (+ .spec.ts)
│   │   │   └── orchestrator.module.ts
│   │   └── tasks/
│   │       ├── create-task.dto.ts
│   │       ├── tasks.service.ts
│   │       ├── tasks.controller.ts
│   │       └── tasks.module.ts
│   └── test/ app.e2e-spec.ts  tasks.e2e-spec.ts  jest-e2e.json
└── apps/web/
    ├── Dockerfile
    └── src/
        ├── lib/api.ts
        ├── components/StatusBadge.tsx
        └── app/ page.tsx  tasks/[id]/page.tsx
```

---

### Task 1: Монорепо, інфраструктура і каркас API з `/health`

**Files:**
- Create: `package.json`, `pnpm-workspace.yaml`, `.gitignore`, `docker-compose.yml`
- Create: `apps/api/*` (через Nest CLI), `apps/api/src/app.setup.ts`, `apps/api/src/health.controller.ts`
- Modify: `apps/api/src/main.ts`, `apps/api/src/app.module.ts`, `apps/api/test/app.e2e-spec.ts`
- Delete: `apps/api/src/app.controller.ts`, `apps/api/src/app.controller.spec.ts`, `apps/api/src/app.service.ts`

**Interfaces:**
- Produces: `configureApp(app: NestExpressApplication): void` у `src/app.setup.ts`; `GET /health → {status: "ok"}`.

- [ ] **Step 1: git і корінь монорепо**

```bash
cd /Users/yevhen/Documents/Study/ai-orchestrator
git init -b main
corepack enable
```

`package.json`:
```json
{
  "name": "ai-orchestrator",
  "private": true,
  "scripts": {
    "dev:api": "pnpm --filter api start:dev",
    "dev:web": "pnpm --filter web dev",
    "test": "pnpm --filter api test && pnpm --filter api test:e2e"
  }
}
```

`pnpm-workspace.yaml`:
```yaml
packages:
  - "apps/*"
onlyBuiltDependencies:
  - "@nestjs/core"
  - "@prisma/client"
  - "@prisma/engines"
  - prisma
  - esbuild
  - sharp
  - unrs-resolver
  - msgpackr-extract
```

`.gitignore`:
```gitignore
node_modules/
dist/
.next/
coverage/
.env
.env.local
!.env.example
.DS_Store
```

`docker-compose.yml`:
```yaml
services:
  postgres:
    image: postgres:17
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: app
      POSTGRES_DB: orchestrator
    ports: ["5432:5432"]
    volumes: [pgdata:/var/lib/postgresql/data]
  redis:
    image: redis:7
    ports: ["6379:6379"]
volumes:
  pgdata: {}
```

```bash
docker compose up -d
```

- [ ] **Step 2: каркас NestJS**

```bash
mkdir -p apps && cd apps
pnpm dlx @nestjs/cli new api --package-manager pnpm --skip-git --strict
cd api
rm src/app.controller.ts src/app.controller.spec.ts src/app.service.ts
```

- [ ] **Step 3: тест, який падає**

`apps/api/test/app.e2e-spec.ts` (повністю замінити):
```ts
import { Test } from '@nestjs/testing';
import { NestExpressApplication } from '@nestjs/platform-express';
import request from 'supertest';
import { AppModule } from '../src/app.module';
import { configureApp } from '../src/app.setup';

describe('Health (e2e)', () => {
  let app: NestExpressApplication;

  beforeAll(async () => {
    const moduleRef = await Test.createTestingModule({ imports: [AppModule] }).compile();
    app = moduleRef.createNestApplication<NestExpressApplication>();
    configureApp(app);
    await app.init();
  });

  afterAll(async () => {
    await app.close();
  });

  it('GET /health returns ok', async () => {
    await request(app.getHttpServer()).get('/health').expect(200).expect({ status: 'ok' });
  });
});
```

- [ ] **Step 4: запустити, переконатися, що падає**

Run: `pnpm test:e2e`
Expected: FAIL (`Cannot find module '../src/app.setup'` або помилка імпорту `app.controller`)

- [ ] **Step 5: мінімальна реалізація**

`apps/api/src/app.setup.ts`:
```ts
import { ValidationPipe } from '@nestjs/common';
import { NestExpressApplication } from '@nestjs/platform-express';

export function configureApp(app: NestExpressApplication): void {
  app.set('trust proxy', 1);
  app.enableCors({ origin: process.env.WEB_ORIGIN?.split(',') ?? true });
  app.useGlobalPipes(new ValidationPipe({ whitelist: true, forbidNonWhitelisted: true }));
}
```

`apps/api/src/health.controller.ts`:
```ts
import { Controller, Get } from '@nestjs/common';

@Controller('health')
export class HealthController {
  @Get()
  check() {
    return { status: 'ok' };
  }
}
```

`apps/api/src/app.module.ts`:
```ts
import { Module } from '@nestjs/common';
import { HealthController } from './health.controller';

@Module({
  controllers: [HealthController],
})
export class AppModule {}
```

`apps/api/src/main.ts`:
```ts
import { NestFactory } from '@nestjs/core';
import { NestExpressApplication } from '@nestjs/platform-express';
import { AppModule } from './app.module';
import { configureApp } from './app.setup';

async function bootstrap() {
  const app = await NestFactory.create<NestExpressApplication>(AppModule);
  configureApp(app);
  app.enableShutdownHooks();
  await app.listen(process.env.PORT ?? 3000, '0.0.0.0');
}
void bootstrap();
```

- [ ] **Step 6: тест проходить**

Run: `pnpm test:e2e`
Expected: PASS, 1 test

- [ ] **Step 7: коміт**

```bash
cd /Users/yevhen/Documents/Study/ai-orchestrator
git add -A
git commit -m "chore: scaffold monorepo, docker compose and NestJS api with /health

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>"
```

---

### Task 2: Prisma-схема і PrismaService

**Files:**
- Create: `apps/api/prisma/schema.prisma`, `apps/api/src/prisma/prisma.service.ts`, `apps/api/src/prisma/prisma.module.ts`, `apps/api/src/prisma/prisma.service.spec.ts`, `apps/api/.env.example`, `apps/api/.env`, `apps/api/.env.test`
- Modify: `apps/api/package.json` (скрипти і jest), `apps/api/src/app.module.ts`

**Interfaces:**
- Produces: `PrismaService extends PrismaClient` (глобальний модуль `PrismaModule`); Prisma-типи `Task`, `Step`, enum `TaskStatus`, `StepStatus` з `@prisma/client`.

- [ ] **Step 1: залежності і env**

```bash
cd apps/api
pnpm add @prisma/client@6 @nestjs/config
pnpm add -D prisma@6 dotenv-cli
```

`apps/api/.env.example`:
```dotenv
PORT=3000
DATABASE_URL=postgresql://app:app@localhost:5432/orchestrator
REDIS_URL=redis://localhost:6379
ANTHROPIC_API_KEY=
ANTHROPIC_MODEL=claude-opus-5-5
WEB_ORIGIN=http://localhost:3001
THROTTLE_LIMIT=5
```

`cp .env.example .env` і вписати свій `ANTHROPIC_API_KEY` у `.env`.

`apps/api/.env.test`:
```dotenv
DATABASE_URL=postgresql://app:app@localhost:5432/orchestrator_test
REDIS_URL=redis://localhost:6379
ANTHROPIC_API_KEY=test-key-never-used
ANTHROPIC_MODEL=claude-opus-5-5
THROTTLE_LIMIT=1000
```

У `apps/api/package.json` замінити скрипти тестів і доповнити блок `jest`:
```json
"pretest": "dotenv -e .env.test -- prisma migrate reset --force --skip-seed",
"test": "dotenv -e .env.test -- jest --runInBand",
"pretest:e2e": "dotenv -e .env.test -- prisma migrate reset --force --skip-seed",
"test:e2e": "dotenv -e .env.test -- jest --config ./test/jest-e2e.json --runInBand",
```
У блок `"jest"` додати `"testTimeout": 20000`, а в `test/jest-e2e.json` додати `"testTimeout": 20000`.

- [ ] **Step 2: схема**

`apps/api/prisma/schema.prisma`:
```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

enum TaskStatus {
  PENDING
  PLANNING
  RUNNING
  DONE
  FAILED
}

enum StepStatus {
  PENDING
  RUNNING
  DONE
  FAILED
}

model Task {
  id        String     @id @default(cuid())
  prompt    String
  status    TaskStatus @default(PENDING)
  result    String?
  error     String?
  createdAt DateTime   @default(now())
  updatedAt DateTime   @updatedAt
  steps     Step[]
}

model Step {
  id          String     @id @default(cuid())
  taskId      String
  task        Task       @relation(fields: [taskId], references: [id], onDelete: Cascade)
  index       Int
  title       String
  instruction String
  status      StepStatus @default(PENDING)
  output      String?

  @@unique([taskId, index])
}
```

```bash
pnpm prisma migrate dev --name init
```
Expected: створено `prisma/migrations/<timestamp>_init/migration.sql`, згенеровано клієнт.

- [ ] **Step 3: тест, який падає**

`apps/api/src/prisma/prisma.service.spec.ts`:
```ts
import { PrismaService } from './prisma.service';

describe('PrismaService', () => {
  const prisma = new PrismaService();

  beforeAll(() => prisma.$connect());
  afterAll(() => prisma.$disconnect());

  it('stores a task with ordered steps', async () => {
    const task = await prisma.task.create({
      data: {
        prompt: 'Test prompt',
        steps: {
          create: [
            { index: 1, title: 'B', instruction: 'second' },
            { index: 0, title: 'A', instruction: 'first' },
          ],
        },
      },
    });

    const loaded = await prisma.task.findUniqueOrThrow({
      where: { id: task.id },
      include: { steps: { orderBy: { index: 'asc' } } },
    });

    expect(loaded.status).toBe('PENDING');
    expect(loaded.steps.map((s) => s.title)).toEqual(['A', 'B']);
    expect(loaded.steps.every((s) => s.status === 'PENDING')).toBe(true);
  });
});
```

- [ ] **Step 4: падає**

Run: `pnpm test -- prisma.service`
Expected: FAIL (`Cannot find module './prisma.service'`)

- [ ] **Step 5: реалізація**

`apps/api/src/prisma/prisma.service.ts`:
```ts
import { Injectable, OnModuleDestroy, OnModuleInit } from '@nestjs/common';
import { PrismaClient } from '@prisma/client';

@Injectable()
export class PrismaService extends PrismaClient implements OnModuleInit, OnModuleDestroy {
  async onModuleInit() {
    await this.$connect();
  }

  async onModuleDestroy() {
    await this.$disconnect();
  }
}
```

`apps/api/src/prisma/prisma.module.ts`:
```ts
import { Global, Module } from '@nestjs/common';
import { PrismaService } from './prisma.service';

@Global()
@Module({
  providers: [PrismaService],
  exports: [PrismaService],
})
export class PrismaModule {}
```

`apps/api/src/app.module.ts`:
```ts
import { Module } from '@nestjs/common';
import { ConfigModule } from '@nestjs/config';
import { HealthController } from './health.controller';
import { PrismaModule } from './prisma/prisma.module';

@Module({
  imports: [ConfigModule.forRoot({ isGlobal: true }), PrismaModule],
  controllers: [HealthController],
})
export class AppModule {}
```

- [ ] **Step 6: проходить**

Run: `pnpm test && pnpm test:e2e`
Expected: PASS (1 unit, 1 e2e)

- [ ] **Step 7: коміт**

```bash
git add -A
git commit -m "feat(api): add Prisma schema for tasks and steps

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>"
```

---

### Task 3: LLM-шар (абстракція + Claude-реалізація)

**Files:**
- Create: `apps/api/src/llm/llm.service.ts`, `apps/api/src/llm/prompts.ts`, `apps/api/src/llm/anthropic.client.ts`, `apps/api/src/llm/anthropic-llm.service.ts`, `apps/api/src/llm/anthropic-llm.service.spec.ts`, `apps/api/src/llm/llm.module.ts`

**Interfaces:**
- Produces:
  - `interface PlannedStep { title: string; instruction: string }`
  - `interface CompletedStep { title: string; output: string }`
  - `abstract class LlmService { plan(prompt: string): Promise<PlannedStep[]>; executeStep(prompt: string, step: PlannedStep, previous: CompletedStep[]): Promise<string>; synthesize(prompt: string, steps: CompletedStep[]): Promise<string> }` — сам клас є DI-токеном
  - `class LlmRefusalError extends Error`
  - `LlmModule` експортує `LlmService`

- [ ] **Step 1: залежності**

```bash
pnpm add @anthropic-ai/sdk zod
```

- [ ] **Step 2: абстракція і промпти (без логіки, потрібні для тесту)**

`apps/api/src/llm/llm.service.ts`:
```ts
export interface PlannedStep {
  title: string;
  instruction: string;
}

export interface CompletedStep {
  title: string;
  output: string;
}

export class LlmRefusalError extends Error {
  constructor(stage: string) {
    super(`Model declined the request at stage: ${stage}`);
    this.name = 'LlmRefusalError';
  }
}

export abstract class LlmService {
  abstract plan(prompt: string): Promise<PlannedStep[]>;
  abstract executeStep(prompt: string, step: PlannedStep, previous: CompletedStep[]): Promise<string>;
  abstract synthesize(prompt: string, steps: CompletedStep[]): Promise<string>;
}
```

`apps/api/src/llm/prompts.ts`:
```ts
import { CompletedStep, PlannedStep } from './llm.service';

export const PLANNER_SYSTEM = `You are a planning agent. Break the user's task into 3 to 6 sequential steps.
Each step will be done by a writer/analyst who has no internet access and sees only the task and the outputs of earlier steps.
Give every step a short title and a concrete instruction. Write titles and instructions in the language of the task.`;

export const EXECUTOR_SYSTEM = `You are an executor agent. Complete exactly the current step you are given, using the overall task and earlier steps' outputs as context.
Return only this step's result, in Markdown, in the language of the task.`;

export const SYNTHESIZER_SYSTEM = `You are an editor. Combine the step results into one complete final answer to the user's task.
Write in Markdown, in the language of the task. Do not mention the steps or the process.`;

function formatSteps(steps: CompletedStep[]): string {
  if (steps.length === 0) return '(none yet)';
  return steps.map((s, i) => `### Step ${i + 1}: ${s.title}\n${s.output}`).join('\n\n');
}

export function buildStepInput(prompt: string, step: PlannedStep, previous: CompletedStep[]): string {
  return `<task>\n${prompt}\n</task>\n\n<previous_steps>\n${formatSteps(previous)}\n</previous_steps>\n\n<current_step>\n${step.title}\n${step.instruction}\n</current_step>`;
}

export function buildSynthesisInput(prompt: string, steps: CompletedStep[]): string {
  return `<task>\n${prompt}\n</task>\n\n<step_results>\n${formatSteps(steps)}\n</step_results>`;
}
```

`apps/api/src/llm/anthropic.client.ts`:
```ts
export const ANTHROPIC_CLIENT = Symbol('ANTHROPIC_CLIENT');
```

- [ ] **Step 3: тести, які падають**

`apps/api/src/llm/anthropic-llm.service.spec.ts`:
```ts
import Anthropic from '@anthropic-ai/sdk';
import { ConfigService } from '@nestjs/config';
import { AnthropicLlmService } from './anthropic-llm.service';
import { LlmRefusalError } from './llm.service';

describe('AnthropicLlmService', () => {
  const parse = jest.fn();
  const create = jest.fn();
  const client = { messages: { parse }, beta: { messages: { create } } } as unknown as Anthropic;
  const config = { get: () => undefined } as unknown as ConfigService;
  const llm = new AnthropicLlmService(client, config);

  beforeEach(() => {
    parse.mockReset();
    create.mockReset();
  });

  describe('plan', () => {
    it('returns the parsed steps and uses the default model with medium effort', async () => {
      const steps = [{ title: 'Research', instruction: 'List options' }];
      parse.mockResolvedValue({ stop_reason: 'end_turn', parsed_output: { steps } });

      await expect(llm.plan('Compare X and Y')).resolves.toEqual(steps);

      const params = parse.mock.calls[0][0];
      expect(params.model).toBe('claude-opus-5-5');
      expect(params.output_config.effort).toBe('medium');
      expect(params.messages).toEqual([{ role: 'user', content: 'Compare X and Y' }]);
    });

    it('throws LlmRefusalError on refusal', async () => {
      parse.mockResolvedValue({ stop_reason: 'refusal', parsed_output: null });
      await expect(llm.plan('x')).rejects.toBeInstanceOf(LlmRefusalError);
    });

    it('throws when the plan cannot be parsed', async () => {
      parse.mockResolvedValue({ stop_reason: 'end_turn', parsed_output: null });
      await expect(llm.plan('x')).rejects.toThrow('no parseable plan');
    });
  });

  describe('executeStep', () => {
    it('sends previous outputs as context and joins text blocks', async () => {
      create.mockResolvedValue({
        stop_reason: 'end_turn',
        content: [
          { type: 'thinking', thinking: '' },
          { type: 'text', text: 'Part 1' },
          { type: 'text', text: 'Part 2' },
        ],
      });

      const out = await llm.executeStep(
        'Task',
        { title: 'Write', instruction: 'Write it' },
        [{ title: 'Research', output: 'Found A and B' }],
      );

      expect(out).toBe('Part 1\nPart 2');
      const params = create.mock.calls[0][0];
      expect(params.fallbacks).toBe('default');
      expect(params.betas).toEqual(['server-side-fallback-2026-07-01']);
      expect(params.messages[0].content).toContain('Found A and B');
      expect(params.messages[0].content).toContain('Write it');
    });

    it('throws LlmRefusalError on refusal', async () => {
      create.mockResolvedValue({ stop_reason: 'refusal', content: [] });
      await expect(llm.executeStep('t', { title: 'a', instruction: 'b' }, [])).rejects.toBeInstanceOf(
        LlmRefusalError,
      );
    });
  });

  describe('synthesize', () => {
    it('returns the combined text', async () => {
      create.mockResolvedValue({ stop_reason: 'end_turn', content: [{ type: 'text', text: 'Final' }] });
      await expect(llm.synthesize('Task', [{ title: 'A', output: 'a' }])).resolves.toBe('Final');
    });
  });
});
```

- [ ] **Step 4: падають**

Run: `pnpm test -- anthropic-llm`
Expected: FAIL (`Cannot find module './anthropic-llm.service'`)

- [ ] **Step 5: реалізація**

`apps/api/src/llm/anthropic-llm.service.ts`:
```ts
import Anthropic from '@anthropic-ai/sdk';
import { zodOutputFormat } from '@anthropic-ai/sdk/helpers/zod';
import { Inject, Injectable } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import { z } from 'zod';
import { ANTHROPIC_CLIENT } from './anthropic.client';
import { CompletedStep, LlmRefusalError, LlmService, PlannedStep } from './llm.service';
import {
  buildStepInput,
  buildSynthesisInput,
  EXECUTOR_SYSTEM,
  PLANNER_SYSTEM,
  SYNTHESIZER_SYSTEM,
} from './prompts';

const PlanSchema = z.object({
  steps: z.array(z.object({ title: z.string(), instruction: z.string() })),
});

const DEFAULT_MODEL = 'claude-opus-5-5';
const MAX_TOKENS = 16000;

@Injectable()
export class AnthropicLlmService extends LlmService {
  constructor(
    @Inject(ANTHROPIC_CLIENT) private readonly client: Anthropic,
    private readonly config: ConfigService,
  ) {
    super();
  }

  private get model(): string {
    return this.config.get<string>('ANTHROPIC_MODEL') ?? DEFAULT_MODEL;
  }

  async plan(prompt: string): Promise<PlannedStep[]> {
    const response = await this.client.messages.parse({
      model: this.model,
      max_tokens: MAX_TOKENS,
      system: PLANNER_SYSTEM,
      messages: [{ role: 'user', content: prompt }],
      output_config: { effort: 'medium', format: zodOutputFormat(PlanSchema) },
    });

    if (response.stop_reason === 'refusal') throw new LlmRefusalError('plan');
    if (!response.parsed_output) throw new Error('Planner returned no parseable plan');
    return response.parsed_output.steps;
  }

  executeStep(prompt: string, step: PlannedStep, previous: CompletedStep[]): Promise<string> {
    return this.complete('execute', EXECUTOR_SYSTEM, buildStepInput(prompt, step, previous));
  }

  synthesize(prompt: string, steps: CompletedStep[]): Promise<string> {
    return this.complete('synthesize', SYNTHESIZER_SYSTEM, buildSynthesisInput(prompt, steps));
  }

  private async complete(stage: string, system: string, content: string): Promise<string> {
    const response = await this.client.beta.messages.create({
      model: this.model,
      max_tokens: MAX_TOKENS,
      betas: ['server-side-fallback-2026-07-01'],
      fallbacks: 'default',
      system,
      messages: [{ role: 'user', content }],
      output_config: { effort: 'medium' },
    });

    if (response.stop_reason === 'refusal') throw new LlmRefusalError(stage);
    return response.content
      .filter((block): block is Anthropic.Beta.BetaTextBlock => block.type === 'text')
      .map((block) => block.text)
      .join('\n');
  }
}
```

> Якщо `tsc` скаржиться на `fallbacks: 'default'` або `output_config` — онови `@anthropic-ai/sdk` до останньої версії (`pnpm add @anthropic-ai/sdk@latest`). Якщо не допомагає, глянь у `node_modules/@anthropic-ai/sdk` точну назву типу текстового блоку і виправ за помилкою компілятора.

`apps/api/src/llm/llm.module.ts`:
```ts
import Anthropic from '@anthropic-ai/sdk';
import { Module } from '@nestjs/common';
import { ANTHROPIC_CLIENT } from './anthropic.client';
import { AnthropicLlmService } from './anthropic-llm.service';
import { LlmService } from './llm.service';

@Module({
  providers: [
    { provide: ANTHROPIC_CLIENT, useFactory: () => new Anthropic() },
    { provide: LlmService, useClass: AnthropicLlmService },
  ],
  exports: [LlmService],
})
export class LlmModule {}
```

- [ ] **Step 6: проходять**

Run: `pnpm test -- anthropic-llm && pnpm exec tsc --noEmit`
Expected: PASS (6 tests), tsc без помилок

- [ ] **Step 7: коміт**

```bash
git add -A
git commit -m "feat(api): add LLM layer with Claude planner, executor and synthesizer

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>"
```

---

### Task 4: OrchestratorService — план → кроки → зведення

**Files:**
- Create: `apps/api/src/orchestrator/events.ts`, `apps/api/src/orchestrator/orchestrator.service.ts`, `apps/api/src/orchestrator/orchestrator.service.spec.ts`

**Interfaces:**
- Consumes: `PrismaService` (Task 2); `LlmService`, `CompletedStep` (Task 3)
- Produces:
  - `const TASK_UPDATED = 'task.updated'`; `interface TaskUpdatedEvent { taskId: string }`
  - `OrchestratorService.run(taskId: string): Promise<void>` — ідемпотентний: не планує повторно, якщо кроки вже є; пропускає кроки зі статусом DONE; при помилці ставить FAILED і прокидає помилку далі (щоб BullMQ зробив повторну спробу)

- [ ] **Step 1: залежність**

```bash
pnpm add @nestjs/event-emitter
```

`apps/api/src/orchestrator/events.ts`:
```ts
export const TASK_UPDATED = 'task.updated';

export interface TaskUpdatedEvent {
  taskId: string;
}
```

- [ ] **Step 2: тести, які падають**

`apps/api/src/orchestrator/orchestrator.service.spec.ts`:
```ts
import { EventEmitter2 } from '@nestjs/event-emitter';
import { LlmService } from '../llm/llm.service';
import { PrismaService } from '../prisma/prisma.service';
import { TASK_UPDATED } from './events';
import { OrchestratorService } from './orchestrator.service';

describe('OrchestratorService', () => {
  const prisma = new PrismaService();
  let events: EventEmitter2;
  let llm: jest.Mocked<LlmService>;
  let service: OrchestratorService;

  beforeAll(() => prisma.$connect());
  afterAll(() => prisma.$disconnect());

  beforeEach(() => {
    events = new EventEmitter2();
    llm = {
      plan: jest.fn().mockResolvedValue([
        { title: 'A', instruction: 'do A' },
        { title: 'B', instruction: 'do B' },
      ]),
      executeStep: jest.fn().mockImplementation(async (_p, step) => `out ${step.title}`),
      synthesize: jest.fn().mockResolvedValue('FINAL'),
    } as unknown as jest.Mocked<LlmService>;
    service = new OrchestratorService(prisma, llm, events);
  });

  const load = (id: string) =>
    prisma.task.findUniqueOrThrow({
      where: { id },
      include: { steps: { orderBy: { index: 'asc' } } },
    });

  it('plans, runs steps in order with previous outputs, and stores the result', async () => {
    const task = await prisma.task.create({ data: { prompt: 'Big task' } });

    await service.run(task.id);

    const done = await load(task.id);
    expect(done.status).toBe('DONE');
    expect(done.result).toBe('FINAL');
    expect(done.steps.map((s) => [s.title, s.status, s.output])).toEqual([
      ['A', 'DONE', 'out A'],
      ['B', 'DONE', 'out B'],
    ]);
    expect(llm.executeStep).toHaveBeenNthCalledWith(1, 'Big task', expect.objectContaining({ title: 'A' }), []);
    expect(llm.executeStep).toHaveBeenNthCalledWith(2, 'Big task', expect.objectContaining({ title: 'B' }), [
      { title: 'A', output: 'out A' },
    ]);
    expect(llm.synthesize).toHaveBeenCalledWith('Big task', [
      { title: 'A', output: 'out A' },
      { title: 'B', output: 'out B' },
    ]);
  });

  it('marks the step and the task FAILED and rethrows when a step fails', async () => {
    llm.executeStep.mockImplementation(async (_p, step) => {
      if (step.title === 'B') throw new Error('boom');
      return 'out A';
    });
    const task = await prisma.task.create({ data: { prompt: 'Big task' } });

    await expect(service.run(task.id)).rejects.toThrow('boom');

    const failed = await load(task.id);
    expect(failed.status).toBe('FAILED');
    expect(failed.error).toBe('boom');
    expect(failed.steps.map((s) => s.status)).toEqual(['DONE', 'FAILED']);
  });

  it('on retry does not re-plan and skips DONE steps', async () => {
    const task = await prisma.task.create({
      data: {
        prompt: 'Big task',
        status: 'FAILED',
        steps: {
          create: [
            { index: 0, title: 'A', instruction: 'do A', status: 'DONE', output: 'old A' },
            { index: 1, title: 'B', instruction: 'do B', status: 'FAILED' },
          ],
        },
      },
    });

    await service.run(task.id);

    expect(llm.plan).not.toHaveBeenCalled();
    expect(llm.executeStep).toHaveBeenCalledTimes(1);
    expect(llm.executeStep).toHaveBeenCalledWith('Big task', expect.objectContaining({ title: 'B' }), [
      { title: 'A', output: 'old A' },
    ]);
    expect((await load(task.id)).status).toBe('DONE');
  });

  it('emits task.updated for every state change', async () => {
    const seen: string[] = [];
    events.on(TASK_UPDATED, (e: { taskId: string }) => seen.push(e.taskId));
    const task = await prisma.task.create({ data: { prompt: 'Big task' } });

    await service.run(task.id);

    // PLANNING, steps created, RUNNING, 2 x (step RUNNING + step DONE), DONE
    expect(seen.length).toBeGreaterThanOrEqual(7);
    expect(new Set(seen)).toEqual(new Set([task.id]));
  });
});
```

- [ ] **Step 3: падають**

Run: `pnpm test -- orchestrator.service`
Expected: FAIL (`Cannot find module './orchestrator.service'`)

- [ ] **Step 4: реалізація**

`apps/api/src/orchestrator/orchestrator.service.ts`:
```ts
import { Injectable, Logger } from '@nestjs/common';
import { EventEmitter2 } from '@nestjs/event-emitter';
import { Step, TaskStatus } from '@prisma/client';
import { CompletedStep, LlmService } from '../llm/llm.service';
import { PrismaService } from '../prisma/prisma.service';
import { TASK_UPDATED, TaskUpdatedEvent } from './events';

@Injectable()
export class OrchestratorService {
  private readonly logger = new Logger(OrchestratorService.name);

  constructor(
    private readonly prisma: PrismaService,
    private readonly llm: LlmService,
    private readonly events: EventEmitter2,
  ) {}

  async run(taskId: string): Promise<void> {
    const task = await this.prisma.task.findUniqueOrThrow({
      where: { id: taskId },
      include: { steps: { orderBy: { index: 'asc' } } },
    });

    try {
      const steps = task.steps.length > 0 ? task.steps : await this.planSteps(taskId, task.prompt);

      await this.setTask(taskId, { status: 'RUNNING', error: null });
      const completed: CompletedStep[] = [];

      for (const step of steps) {
        if (step.status === 'DONE' && step.output !== null) {
          completed.push({ title: step.title, output: step.output });
          continue;
        }
        const output = await this.runStep(task.prompt, step, completed);
        completed.push({ title: step.title, output });
      }

      const result = await this.llm.synthesize(task.prompt, completed);
      await this.setTask(taskId, { status: 'DONE', result });
    } catch (error) {
      const message = error instanceof Error ? error.message : String(error);
      this.logger.error(`Task ${taskId} failed: ${message}`);
      await this.setTask(taskId, { status: 'FAILED', error: message });
      throw error;
    }
  }

  private async planSteps(taskId: string, prompt: string): Promise<Step[]> {
    await this.setTask(taskId, { status: 'PLANNING' });
    const planned = await this.llm.plan(prompt);
    await this.prisma.step.createMany({
      data: planned.map((s, index) => ({ taskId, index, title: s.title, instruction: s.instruction })),
    });
    this.emit(taskId);
    return this.prisma.step.findMany({ where: { taskId }, orderBy: { index: 'asc' } });
  }

  private async runStep(prompt: string, step: Step, previous: CompletedStep[]): Promise<string> {
    await this.setStep(step, { status: 'RUNNING' });
    try {
      // копія масиву: далі ми його доповнюємо, а виклик має бачити знімок на цей момент
      const output = await this.llm.executeStep(prompt, step, [...previous]);
      await this.setStep(step, { status: 'DONE', output });
      return output;
    } catch (error) {
      await this.setStep(step, { status: 'FAILED' });
      throw error;
    }
  }

  private async setTask(
    taskId: string,
    data: { status: TaskStatus; result?: string; error?: string | null },
  ): Promise<void> {
    await this.prisma.task.update({ where: { id: taskId }, data });
    this.emit(taskId);
  }

  private async setStep(step: Step, data: Partial<Pick<Step, 'status' | 'output'>>): Promise<void> {
    await this.prisma.step.update({ where: { id: step.id }, data });
    this.emit(step.taskId);
  }

  private emit(taskId: string): void {
    const event: TaskUpdatedEvent = { taskId };
    this.events.emit(TASK_UPDATED, event);
  }
}
```

- [ ] **Step 5: проходять**

Run: `pnpm test`
Expected: PASS (усі unit-тести, зокрема 4 нові)

- [ ] **Step 6: коміт**

```bash
git add -A
git commit -m "feat(api): add orchestrator service with resumable step execution

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>"
```

---

### Task 5: Черга, воркер, REST і SSE для задач

**Files:**
- Create: `apps/api/src/orchestrator/orchestrator.queue.ts`, `apps/api/src/orchestrator/orchestrator.processor.ts`, `apps/api/src/orchestrator/orchestrator.processor.spec.ts`, `apps/api/src/orchestrator/orchestrator.module.ts`
- Create: `apps/api/src/tasks/create-task.dto.ts`, `apps/api/src/tasks/tasks.service.ts`, `apps/api/src/tasks/tasks.controller.ts`, `apps/api/src/tasks/tasks.module.ts`, `apps/api/test/tasks.e2e-spec.ts`
- Modify: `apps/api/src/app.module.ts`

**Interfaces:**
- Consumes: `OrchestratorService.run` (Task 4), `TASK_UPDATED`/`TaskUpdatedEvent` (Task 4), `LlmModule` (Task 3), `PrismaService` (Task 2), `configureApp` (Task 1)
- Produces:
  - `ORCHESTRATOR_QUEUE = 'orchestrator'`, `interface RunTaskJob { taskId: string }`
  - HTTP: `POST /tasks {prompt}` → `Task` (201); `GET /tasks` → `Task[]`; `GET /tasks/:id` → `Task & {steps: Step[]}` або 404; `GET /tasks/:id/events` (SSE, `data` = той самий об'єкт, що й у `GET /tasks/:id`)

- [ ] **Step 1: залежності**

```bash
pnpm add @nestjs/bullmq bullmq ioredis @nestjs/throttler class-validator class-transformer rxjs
```

- [ ] **Step 2: тест процесора, який падає**

`apps/api/src/orchestrator/orchestrator.queue.ts`:
```ts
export const ORCHESTRATOR_QUEUE = 'orchestrator';

export interface RunTaskJob {
  taskId: string;
}
```

`apps/api/src/orchestrator/orchestrator.processor.spec.ts`:
```ts
import { Job } from 'bullmq';
import { OrchestratorProcessor } from './orchestrator.processor';
import { RunTaskJob } from './orchestrator.queue';
import { OrchestratorService } from './orchestrator.service';

describe('OrchestratorProcessor', () => {
  it('runs the orchestrator for the job task', async () => {
    const run = jest.fn().mockResolvedValue(undefined);
    const processor = new OrchestratorProcessor({ run } as unknown as OrchestratorService);

    await processor.process({ data: { taskId: 't1' } } as Job<RunTaskJob>);

    expect(run).toHaveBeenCalledWith('t1');
  });
});
```

Run: `pnpm test -- orchestrator.processor`
Expected: FAIL (`Cannot find module './orchestrator.processor'`)

- [ ] **Step 3: процесор і модуль оркестратора**

`apps/api/src/orchestrator/orchestrator.processor.ts`:
```ts
import { Processor, WorkerHost } from '@nestjs/bullmq';
import { Job } from 'bullmq';
import { ORCHESTRATOR_QUEUE, RunTaskJob } from './orchestrator.queue';
import { OrchestratorService } from './orchestrator.service';

@Processor(ORCHESTRATOR_QUEUE, { concurrency: 3 })
export class OrchestratorProcessor extends WorkerHost {
  constructor(private readonly orchestrator: OrchestratorService) {
    super();
  }

  async process(job: Job<RunTaskJob>): Promise<void> {
    await this.orchestrator.run(job.data.taskId);
  }
}
```

`apps/api/src/orchestrator/orchestrator.module.ts`:
```ts
import { BullModule } from '@nestjs/bullmq';
import { Module } from '@nestjs/common';
import { LlmModule } from '../llm/llm.module';
import { OrchestratorProcessor } from './orchestrator.processor';
import { ORCHESTRATOR_QUEUE } from './orchestrator.queue';
import { OrchestratorService } from './orchestrator.service';

@Module({
  imports: [LlmModule, BullModule.registerQueue({ name: ORCHESTRATOR_QUEUE })],
  providers: [OrchestratorService, OrchestratorProcessor],
  exports: [BullModule],
})
export class OrchestratorModule {}
```

Run: `pnpm test -- orchestrator.processor`
Expected: PASS

- [ ] **Step 4: e2e-тести API, які падають**

`apps/api/test/tasks.e2e-spec.ts`:
```ts
import { getQueueToken } from '@nestjs/bullmq';
import { EventEmitter2 } from '@nestjs/event-emitter';
import { NestExpressApplication } from '@nestjs/platform-express';
import { Test } from '@nestjs/testing';
import { lastValueFrom, toArray } from 'rxjs';
import request from 'supertest';
import { AppModule } from '../src/app.module';
import { configureApp } from '../src/app.setup';
import { LlmService } from '../src/llm/llm.service';
import { TASK_UPDATED } from '../src/orchestrator/events';
import { ORCHESTRATOR_QUEUE } from '../src/orchestrator/orchestrator.queue';
import { PrismaService } from '../src/prisma/prisma.service';
import { TasksService } from '../src/tasks/tasks.service';

describe('Tasks API (e2e)', () => {
  let app: NestExpressApplication;
  let prisma: PrismaService;
  const queue = { add: jest.fn() };
  const llm = { plan: jest.fn(), executeStep: jest.fn(), synthesize: jest.fn() };

  beforeAll(async () => {
    const moduleRef = await Test.createTestingModule({ imports: [AppModule] })
      .overrideProvider(getQueueToken(ORCHESTRATOR_QUEUE))
      .useValue(queue)
      .overrideProvider(LlmService)
      .useValue(llm)
      .compile();
    app = moduleRef.createNestApplication<NestExpressApplication>();
    configureApp(app);
    await app.init();
    prisma = app.get(PrismaService);
  });

  afterAll(async () => {
    await app.close();
  });

  beforeEach(() => queue.add.mockReset());

  it('POST /tasks creates a PENDING task and enqueues a run job', async () => {
    const res = await request(app.getHttpServer())
      .post('/tasks')
      .send({ prompt: 'Compare NestJS and Fastify' })
      .expect(201);

    expect(res.body).toMatchObject({ prompt: 'Compare NestJS and Fastify', status: 'PENDING' });
    expect(queue.add).toHaveBeenCalledWith('run', { taskId: res.body.id }, expect.objectContaining({ attempts: 2 }));
  });

  it('POST /tasks rejects a too-short prompt', async () => {
    await request(app.getHttpServer()).post('/tasks').send({ prompt: 'hi' }).expect(400);
    expect(queue.add).not.toHaveBeenCalled();
  });

  it('GET /tasks/:id returns the task with ordered steps', async () => {
    const task = await prisma.task.create({
      data: {
        prompt: 'With steps',
        steps: {
          create: [
            { index: 1, title: 'B', instruction: 'b' },
            { index: 0, title: 'A', instruction: 'a' },
          ],
        },
      },
    });

    const res = await request(app.getHttpServer()).get(`/tasks/${task.id}`).expect(200);

    expect(res.body.steps.map((s: { title: string }) => s.title)).toEqual(['A', 'B']);
  });

  it('GET /tasks/:id returns 404 for an unknown id', async () => {
    await request(app.getHttpServer()).get('/tasks/does-not-exist').expect(404);
  });

  it('GET /tasks lists recent tasks, newest first', async () => {
    const older = await prisma.task.create({ data: { prompt: 'older task' } });
    const newer = await prisma.task.create({ data: { prompt: 'newer task' } });

    const res = await request(app.getHttpServer()).get('/tasks').expect(200);
    const ids = res.body.map((t: { id: string }) => t.id);

    expect(ids.indexOf(newer.id)).toBeLessThan(ids.indexOf(older.id));
  });

  it('events stream sends a snapshot, then updates, and completes on DONE', async () => {
    const task = await prisma.task.create({ data: { prompt: 'stream me' } });
    const events = app.get(EventEmitter2);
    const collected = lastValueFrom(app.get(TasksService).events(task.id).pipe(toArray()));

    await new Promise((r) => setTimeout(r, 50));
    await prisma.task.update({ where: { id: task.id }, data: { status: 'RUNNING' } });
    events.emit(TASK_UPDATED, { taskId: 'some-other-task' });
    events.emit(TASK_UPDATED, { taskId: task.id });
    await new Promise((r) => setTimeout(r, 50));
    await prisma.task.update({ where: { id: task.id }, data: { status: 'DONE', result: 'ok' } });
    events.emit(TASK_UPDATED, { taskId: task.id });

    const statuses = (await collected).map((e) => (e.data as { status: string }).status);
    expect(statuses).toEqual(['PENDING', 'RUNNING', 'DONE']);
  });
});
```

Run: `pnpm test:e2e`
Expected: FAIL (`Cannot find module '../src/tasks/tasks.service'`)

- [ ] **Step 5: модуль задач**

`apps/api/src/tasks/create-task.dto.ts`:
```ts
import { IsString, MaxLength, MinLength } from 'class-validator';

export class CreateTaskDto {
  @IsString()
  @MinLength(5)
  @MaxLength(4000)
  prompt!: string;
}
```

`apps/api/src/tasks/tasks.service.ts`:
```ts
import { InjectQueue } from '@nestjs/bullmq';
import { Injectable, MessageEvent, NotFoundException } from '@nestjs/common';
import { EventEmitter2 } from '@nestjs/event-emitter';
import { Queue } from 'bullmq';
import { concat, concatMap, defer, filter, fromEvent, map, Observable, takeWhile } from 'rxjs';
import { TASK_UPDATED, TaskUpdatedEvent } from '../orchestrator/events';
import { ORCHESTRATOR_QUEUE, RunTaskJob } from '../orchestrator/orchestrator.queue';
import { PrismaService } from '../prisma/prisma.service';

const FINAL_STATUSES = new Set(['DONE', 'FAILED']);

@Injectable()
export class TasksService {
  constructor(
    private readonly prisma: PrismaService,
    @InjectQueue(ORCHESTRATOR_QUEUE) private readonly queue: Queue<RunTaskJob>,
    private readonly events: EventEmitter2,
  ) {}

  async create(prompt: string) {
    const task = await this.prisma.task.create({ data: { prompt } });
    await this.queue.add(
      'run',
      { taskId: task.id },
      { attempts: 2, backoff: { type: 'exponential', delay: 5000 }, removeOnComplete: 100, removeOnFail: 500 },
    );
    return task;
  }

  list() {
    return this.prisma.task.findMany({ orderBy: { createdAt: 'desc' }, take: 20 });
  }

  async get(id: string) {
    const task = await this.prisma.task.findUnique({
      where: { id },
      include: { steps: { orderBy: { index: 'asc' } } },
    });
    if (!task) throw new NotFoundException(`Task ${id} not found`);
    return task;
  }

  events(id: string): Observable<MessageEvent> {
    const updates = fromEvent(this.events, TASK_UPDATED) as Observable<TaskUpdatedEvent>;
    return concat(
      defer(() => this.get(id)),
      updates.pipe(
        filter((event) => event.taskId === id),
        concatMap(() => this.get(id)),
      ),
    ).pipe(
      takeWhile((task) => !FINAL_STATUSES.has(task.status), true),
      map((task) => ({ data: task })),
    );
  }
}
```

`apps/api/src/tasks/tasks.controller.ts`:
```ts
import { Body, Controller, Get, MessageEvent, Param, Post, Sse, UseGuards } from '@nestjs/common';
import { ThrottlerGuard } from '@nestjs/throttler';
import { Observable } from 'rxjs';
import { CreateTaskDto } from './create-task.dto';
import { TasksService } from './tasks.service';

@Controller('tasks')
export class TasksController {
  constructor(private readonly tasks: TasksService) {}

  @Post()
  @UseGuards(ThrottlerGuard)
  create(@Body() dto: CreateTaskDto) {
    return this.tasks.create(dto.prompt);
  }

  @Get()
  list() {
    return this.tasks.list();
  }

  @Get(':id')
  get(@Param('id') id: string) {
    return this.tasks.get(id);
  }

  @Sse(':id/events')
  events(@Param('id') id: string): Observable<MessageEvent> {
    return this.tasks.events(id);
  }
}
```

`apps/api/src/tasks/tasks.module.ts`:
```ts
import { Module } from '@nestjs/common';
import { OrchestratorModule } from '../orchestrator/orchestrator.module';
import { TasksController } from './tasks.controller';
import { TasksService } from './tasks.service';

@Module({
  imports: [OrchestratorModule],
  controllers: [TasksController],
  providers: [TasksService],
})
export class TasksModule {}
```

`apps/api/src/app.module.ts`:
```ts
import { BullModule } from '@nestjs/bullmq';
import { Module } from '@nestjs/common';
import { ConfigModule, ConfigService } from '@nestjs/config';
import { EventEmitterModule } from '@nestjs/event-emitter';
import { ThrottlerModule } from '@nestjs/throttler';
import IORedis from 'ioredis';
import { HealthController } from './health.controller';
import { PrismaModule } from './prisma/prisma.module';
import { TasksModule } from './tasks/tasks.module';

@Module({
  imports: [
    ConfigModule.forRoot({ isGlobal: true }),
    EventEmitterModule.forRoot(),
    ThrottlerModule.forRootAsync({
      inject: [ConfigService],
      useFactory: (config: ConfigService) => [
        { ttl: 60_000, limit: Number(config.get('THROTTLE_LIMIT') ?? 5) },
      ],
    }),
    BullModule.forRootAsync({
      inject: [ConfigService],
      useFactory: (config: ConfigService) => ({
        // family: 0 — щоб працювала приватна IPv6-мережа Railway
        connection: new IORedis(config.getOrThrow<string>('REDIS_URL'), {
          maxRetriesPerRequest: null,
          family: 0,
        }),
      }),
    }),
    PrismaModule,
    TasksModule,
  ],
  controllers: [HealthController],
})
export class AppModule {}
```

- [ ] **Step 6: усе проходить**

Run: `pnpm test && pnpm test:e2e`
Expected: PASS (unit: 12, e2e: 7)

- [ ] **Step 7: ручна перевірка з справжнім Claude**

```bash
pnpm start:dev
```
В іншому терміналі:
```bash
curl -s -X POST localhost:3000/tasks -H 'content-type: application/json' -d '{"prompt":"Порівняй NestJS і Fastify для стартапу з 3 розробників і дай рекомендацію"}'
```
```bash
curl -N localhost:3000/tasks/<id>/events
```
Expected: потік `data: {...}` зі статусами PLANNING → RUNNING → кроки DONE → `status: "DONE"` з `result`.

- [ ] **Step 8: коміт**

```bash
git add -A
git commit -m "feat(api): add task REST API, BullMQ worker and SSE progress stream

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>"
```

---

### Task 6: Вебінтерфейс (Next.js)

**Files:**
- Create: `apps/web/*` (через create-next-app), `apps/web/src/lib/api.ts`, `apps/web/src/components/StatusBadge.tsx`, `apps/web/src/app/tasks/[id]/page.tsx`, `apps/web/.env.example`
- Modify: `apps/web/src/app/page.tsx`, `apps/web/package.json` (порт 3001)

**Interfaces:**
- Consumes: HTTP API з Task 5 (форма відповіді `GET /tasks/:id`)
- Produces: сторінки `/` (форма + список) і `/tasks/[id]` (прогрес наживо)

> UI — демо-шар без власних unit-тестів. Перевіряємо його збіркою (`next build` з type-check) і ручним прогоном.

- [ ] **Step 1: каркас**

```bash
cd /Users/yevhen/Documents/Study/ai-orchestrator/apps
pnpm create next-app@latest web --ts --tailwind --eslint --app --src-dir --use-pnpm --yes
cd web
pnpm add react-markdown
```
У `apps/web/package.json` змінити `"dev"` на `"next dev -p 3001"`.

`apps/web/.env.example` (і `cp .env.example .env.local`):
```dotenv
NEXT_PUBLIC_API_URL=http://localhost:3000
```

- [ ] **Step 2: API-клієнт**

`apps/web/src/lib/api.ts`:
```ts
export const API_URL = process.env.NEXT_PUBLIC_API_URL ?? 'http://localhost:3000';

export type TaskStatus = 'PENDING' | 'PLANNING' | 'RUNNING' | 'DONE' | 'FAILED';
export type StepStatus = 'PENDING' | 'RUNNING' | 'DONE' | 'FAILED';

export interface Step {
  id: string;
  index: number;
  title: string;
  instruction: string;
  status: StepStatus;
  output: string | null;
}

export interface Task {
  id: string;
  prompt: string;
  status: TaskStatus;
  result: string | null;
  error: string | null;
  createdAt: string;
  steps?: Step[];
}

export const isFinal = (status: TaskStatus) => status === 'DONE' || status === 'FAILED';

export async function createTask(prompt: string): Promise<Task> {
  const res = await fetch(`${API_URL}/tasks`, {
    method: 'POST',
    headers: { 'content-type': 'application/json' },
    body: JSON.stringify({ prompt }),
  });
  if (res.status === 429) throw new Error('Забагато запитів, спробуй за хвилину');
  if (!res.ok) throw new Error(`Не вдалося створити задачу (${res.status})`);
  return res.json();
}

export async function listTasks(): Promise<Task[]> {
  const res = await fetch(`${API_URL}/tasks`, { cache: 'no-store' });
  if (!res.ok) throw new Error(`Не вдалося завантажити задачі (${res.status})`);
  return res.json();
}

export function subscribeToTask(id: string, onUpdate: (task: Task) => void, onError: () => void): () => void {
  const source = new EventSource(`${API_URL}/tasks/${id}/events`);
  source.onmessage = (event) => {
    const task = JSON.parse(event.data) as Task;
    onUpdate(task);
    if (isFinal(task.status)) source.close();
  };
  source.onerror = () => {
    source.close();
    onError();
  };
  return () => source.close();
}
```

- [ ] **Step 3: бейдж статусу**

`apps/web/src/components/StatusBadge.tsx`:
```tsx
import type { StepStatus, TaskStatus } from '@/lib/api';

const STYLES: Record<TaskStatus | StepStatus, string> = {
  PENDING: 'bg-zinc-100 text-zinc-700',
  PLANNING: 'bg-violet-100 text-violet-800',
  RUNNING: 'bg-blue-100 text-blue-800 animate-pulse',
  DONE: 'bg-emerald-100 text-emerald-800',
  FAILED: 'bg-red-100 text-red-800',
};

export function StatusBadge({ status }: { status: TaskStatus | StepStatus }) {
  return <span className={`rounded-full px-2 py-0.5 text-xs font-medium ${STYLES[status]}`}>{status}</span>;
}
```

- [ ] **Step 4: головна сторінка**

`apps/web/src/app/page.tsx` (повністю замінити):
```tsx
'use client';

import Link from 'next/link';
import { useRouter } from 'next/navigation';
import { FormEvent, useEffect, useState } from 'react';
import { StatusBadge } from '@/components/StatusBadge';
import { createTask, listTasks, type Task } from '@/lib/api';

export default function Home() {
  const router = useRouter();
  const [prompt, setPrompt] = useState('');
  const [tasks, setTasks] = useState<Task[]>([]);
  const [error, setError] = useState<string | null>(null);
  const [submitting, setSubmitting] = useState(false);

  useEffect(() => {
    listTasks().then(setTasks).catch((e: Error) => setError(e.message));
  }, []);

  async function onSubmit(event: FormEvent) {
    event.preventDefault();
    setSubmitting(true);
    setError(null);
    try {
      const task = await createTask(prompt);
      router.push(`/tasks/${task.id}`);
    } catch (e) {
      setError((e as Error).message);
      setSubmitting(false);
    }
  }

  return (
    <main className="mx-auto max-w-3xl space-y-8 p-6">
      <header>
        <h1 className="text-3xl font-bold">AI Orchestrator</h1>
        <p className="text-zinc-500">Опиши задачу: агент розіб'є її на кроки, виконає їх і зведе відповідь.</p>
      </header>

      <form onSubmit={onSubmit} className="space-y-3">
        <textarea
          value={prompt}
          onChange={(e) => setPrompt(e.target.value)}
          rows={5}
          minLength={5}
          maxLength={4000}
          required
          placeholder="Наприклад: Порівняй NestJS і Fastify для стартапу з 3 розробників і дай рекомендацію"
          className="w-full rounded-lg border border-zinc-300 p-3 focus:outline-none focus:ring-2 focus:ring-blue-500"
        />
        <button
          type="submit"
          disabled={submitting}
          className="rounded-lg bg-blue-600 px-4 py-2 font-medium text-white disabled:opacity-50"
        >
          {submitting ? 'Створюю…' : 'Запустити'}
        </button>
        {error && <p className="text-sm text-red-600">{error}</p>}
      </form>

      <section className="space-y-2">
        <h2 className="text-lg font-semibold">Останні задачі</h2>
        {tasks.length === 0 && <p className="text-sm text-zinc-500">Поки порожньо.</p>}
        <ul className="divide-y rounded-lg border">
          {tasks.map((task) => (
            <li key={task.id}>
              <Link href={`/tasks/${task.id}`} className="flex items-center justify-between gap-4 p-3 hover:bg-zinc-50">
                <span className="truncate">{task.prompt}</span>
                <StatusBadge status={task.status} />
              </Link>
            </li>
          ))}
        </ul>
      </section>
    </main>
  );
}
```

- [ ] **Step 5: сторінка задачі з прогресом наживо**

`apps/web/src/app/tasks/[id]/page.tsx`:
```tsx
'use client';

import Link from 'next/link';
import { useParams } from 'next/navigation';
import { useEffect, useState } from 'react';
import ReactMarkdown from 'react-markdown';
import { StatusBadge } from '@/components/StatusBadge';
import { subscribeToTask, type Task } from '@/lib/api';

export default function TaskPage() {
  const { id } = useParams<{ id: string }>();
  const [task, setTask] = useState<Task | null>(null);
  const [lost, setLost] = useState(false);

  useEffect(() => subscribeToTask(id, setTask, () => setLost(true)), [id]);

  if (!task) {
    return <main className="mx-auto max-w-3xl p-6 text-zinc-500">{lost ? 'Задачу не знайдено' : 'Завантаження…'}</main>;
  }

  return (
    <main className="mx-auto max-w-3xl space-y-6 p-6">
      <Link href="/" className="text-sm text-blue-600">
        ← Усі задачі
      </Link>

      <header className="space-y-2">
        <div className="flex items-center gap-3">
          <h1 className="text-2xl font-bold">Задача</h1>
          <StatusBadge status={task.status} />
        </div>
        <p className="whitespace-pre-wrap text-zinc-700">{task.prompt}</p>
        {lost && task.status !== 'DONE' && task.status !== 'FAILED' && (
          <p className="text-sm text-amber-600">З'єднання втрачено — онови сторінку.</p>
        )}
      </header>

      <section className="space-y-3">
        <h2 className="text-lg font-semibold">Кроки</h2>
        {task.status === 'PLANNING' && <p className="text-sm text-zinc-500">Планувальник складає план…</p>}
        <ol className="space-y-3">
          {task.steps?.map((step) => (
            <li key={step.id} className="rounded-lg border p-4">
              <div className="flex items-center justify-between gap-3">
                <h3 className="font-medium">
                  {step.index + 1}. {step.title}
                </h3>
                <StatusBadge status={step.status} />
              </div>
              <p className="mt-1 text-sm text-zinc-500">{step.instruction}</p>
              {step.output && (
                <details className="mt-3">
                  <summary className="cursor-pointer text-sm text-blue-600">Результат кроку</summary>
                  <div className="prose prose-sm mt-2 max-w-none">
                    <ReactMarkdown>{step.output}</ReactMarkdown>
                  </div>
                </details>
              )}
            </li>
          ))}
        </ol>
      </section>

      {task.result && (
        <section className="space-y-2">
          <h2 className="text-lg font-semibold">Фінальна відповідь</h2>
          <div className="prose max-w-none rounded-lg border bg-white p-4">
            <ReactMarkdown>{task.result}</ReactMarkdown>
          </div>
        </section>
      )}

      {task.error && <p className="rounded-lg bg-red-50 p-3 text-sm text-red-700">Помилка: {task.error}</p>}
    </main>
  );
}
```

> Класи `prose` потребують `@tailwindcss/typography`: `pnpm add -D @tailwindcss/typography` і в `src/app/globals.css` після `@import "tailwindcss";` додати `@plugin "@tailwindcss/typography";` (Tailwind v4). Якщо create-next-app поставив Tailwind v3, додай плагін у `plugins` у `tailwind.config.ts`.

- [ ] **Step 6: збірка і ручний прогін**

Run: `pnpm build`
Expected: збірка без помилок типів і лінтера.

Ручний прогін (у трьох терміналах): `docker compose up -d`, `pnpm dev:api`, `pnpm dev:web` → відкрити http://localhost:3001, створити задачу, побачити PLANNING → кроки по черзі → фінальну відповідь.

- [ ] **Step 7: коміт**

```bash
cd /Users/yevhen/Documents/Study/ai-orchestrator
git add -A
git commit -m "feat(web): add task form, list and live progress page

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>"
```

---

### Task 7: Docker-образи, деплой на Railway і README

**Files:**
- Create: `.dockerignore`, `apps/api/Dockerfile`, `apps/web/Dockerfile`, `README.md`

**Interfaces:**
- Consumes: усе вище
- Produces: два образи, які збираються з кореня репо (`docker build -f apps/<app>/Dockerfile .`); інструкцію деплою

- [ ] **Step 1: `.dockerignore`**

```gitignore
.git
**/node_modules
**/dist
**/.next
**/.env
**/.env.local
docs
```

- [ ] **Step 2: Dockerfile для API**

`apps/api/Dockerfile`:
```dockerfile
FROM node:22-slim
RUN corepack enable && apt-get update -y && apt-get install -y openssl && rm -rf /var/lib/apt/lists/*
WORKDIR /repo

COPY package.json pnpm-lock.yaml pnpm-workspace.yaml ./
COPY apps/api/package.json apps/api/
RUN pnpm install --frozen-lockfile --filter api...

COPY apps/api apps/api
RUN pnpm --filter api exec prisma generate && pnpm --filter api build

WORKDIR /repo/apps/api
ENV NODE_ENV=production
CMD ["sh", "-c", "pnpm exec prisma migrate deploy && node dist/main.js"]
```

- [ ] **Step 3: Dockerfile для web**

`apps/web/Dockerfile`:
```dockerfile
FROM node:22-slim
RUN corepack enable
WORKDIR /repo

COPY package.json pnpm-lock.yaml pnpm-workspace.yaml ./
COPY apps/web/package.json apps/web/
RUN pnpm install --frozen-lockfile --filter web...

COPY apps/web apps/web
ARG NEXT_PUBLIC_API_URL
ENV NEXT_PUBLIC_API_URL=$NEXT_PUBLIC_API_URL
RUN pnpm --filter web build

WORKDIR /repo/apps/web
ENV NODE_ENV=production
CMD ["sh", "-c", "pnpm exec next start -p ${PORT:-3000}"]
```

- [ ] **Step 4: перевірити, що образи збираються і API стартує**

```bash
docker build -f apps/api/Dockerfile -t orchestrator-api .
docker build -f apps/web/Dockerfile --build-arg NEXT_PUBLIC_API_URL=http://localhost:3000 -t orchestrator-web .
docker run --rm -p 3000:3000 --env-file apps/api/.env \
  -e DATABASE_URL=postgresql://app:app@host.docker.internal:5432/orchestrator \
  -e REDIS_URL=redis://host.docker.internal:6379 orchestrator-api
```
В іншому терміналі:
```bash
curl -s localhost:3000/health
```
Expected: обидва образи зібрано; `{"status":"ok"}`.

- [ ] **Step 5: README**

`README.md`:
````markdown
# AI Orchestrator

Демо: Claude розбиває задачу на кроки, виконує їх через чергу BullMQ і показує прогрес наживо.

## Локально

```bash
corepack enable && pnpm install
docker compose up -d
cp apps/api/.env.example apps/api/.env      # впиши ANTHROPIC_API_KEY
cp apps/web/.env.example apps/web/.env.local
pnpm --filter api exec prisma migrate dev
pnpm dev:api    # http://localhost:3000
pnpm dev:web    # http://localhost:3001
```

Тести (потрібен запущений docker compose): `pnpm test`

## Деплой

Railway: сервіси `api`, `web`, PostgreSQL, Redis — див. розділ «Деплой» у `docs/superpowers/plans/2026-11-27-ai-orchestrator-mvp.md`.
````

- [ ] **Step 6: коміт**

```bash
git add -A
git commit -m "chore: add Dockerfiles and README

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>"
```

- [ ] **Step 7: деплой на Railway (руками, у браузері)**

1. Запушити репо на GitHub (можна приватний).
2. railway.com → **New Project → Deploy from GitHub repo** → обрати репо. Перейменувати сервіс на `api`.
3. У проєкті: **+ New → Database → PostgreSQL**, потім **+ New → Database → Redis**.
4. Сервіс `api` → **Variables**:
   ```
   RAILWAY_DOCKERFILE_PATH=apps/api/Dockerfile
   DATABASE_URL=${{Postgres.DATABASE_URL}}
   REDIS_URL=${{Redis.REDIS_URL}}
   ANTHROPIC_API_KEY=<твій ключ>
   ANTHROPIC_MODEL=claude-opus-5-5
   THROTTLE_LIMIT=5
   WEB_ORIGIN=https://<домен web, додаси на кроці 6>
   ```
   **Settings → Networking → Generate Domain**; **Settings → Deploy → Healthcheck Path** = `/health`.
5. **+ New → GitHub Repo** (те саме репо) → сервіс `web` → **Variables**:
   ```
   RAILWAY_DOCKERFILE_PATH=apps/web/Dockerfile
   NEXT_PUBLIC_API_URL=https://<домен api>
   ```
   **Generate Domain**.
6. Повернутися в `api`, вписати `WEB_ORIGIN` з доменом web → Redeploy.
7. В Anthropic Console поставити місячний ліміт витрат на ключ: це головний захист, якщо посилання піде по людях.
8. Перевірити: `https://<api>/health` → `{"status":"ok"}`; на `https://<web>` створити задачу й дочекатися фінальної відповіді.

---

## Self-review

- **Покриття специфікації:** планування (T3, T4), послідовні кроки з контекстом (T4), зведення (T3, T4), повторна спроба без повторного планування (T4), REST + SSE (T5), rate limit (T5), UI (T6), деплой і ліміт витрат (T7). Прогалин немає.
- **Узгодженість імен:** `LlmService.plan/executeStep/synthesize`, `OrchestratorService.run`, `ORCHESTRATOR_QUEUE`, `RunTaskJob`, `TASK_UPDATED`, `TasksService.events`, `configureApp` використовуються однаково в усіх задачах.
- **Відомі ризики:** точні типи SDK для `fallbacks`/`output_config` можуть відрізнятися між версіями (є примітка в T3); прапорці `create-next-app` змінюються між версіями (за потреби відповісти на питання майстра вручну).
