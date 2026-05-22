# Cairn — Scaffold + Domain Package Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Stand up the Cairn monorepo and ship `packages/domain` — pure-function business logic for TODOs and Labels, fully tested behind a repository interface.

**Architecture:** pnpm workspace monorepo. `packages/domain` exposes zod schemas, a `Repository` interface, and pure functions (`createTodo`, `listTodos`, `updateTodo`, `deleteTodo`, `createLabel`, `listLabels`, `updateLabel`, `deleteLabel`). An `InMemoryRepository` lives in `packages/domain/test-support/` and is used by tests. No AWS, no HTTP — that comes in later plans.

**Tech Stack:** TypeScript 5.x, Node 20, pnpm, Vitest, zod, ulid, ESLint, Prettier.

---

## File structure

```
cairn/
├── package.json              (workspace root, scripts)
├── pnpm-workspace.yaml
├── tsconfig.base.json
├── .eslintrc.cjs
├── .prettierrc
├── .nvmrc
└── packages/
    └── domain/
        ├── package.json
        ├── tsconfig.json
        ├── vitest.config.ts
        ├── src/
        │   ├── index.ts                  (public exports)
        │   ├── ids.ts                    (ulid wrapper, clock injection)
        │   ├── schemas/
        │   │   ├── todo.ts               (Todo zod schema + types)
        │   │   └── label.ts              (Label zod schema + types)
        │   ├── repository.ts             (Repository interface)
        │   ├── todos/
        │   │   ├── createTodo.ts
        │   │   ├── listTodos.ts
        │   │   ├── updateTodo.ts
        │   │   └── deleteTodo.ts
        │   └── labels/
        │       ├── createLabel.ts
        │       ├── listLabels.ts
        │       ├── updateLabel.ts
        │       └── deleteLabel.ts
        ├── test-support/
        │   └── InMemoryRepository.ts
        └── test/
            ├── ids.test.ts
            ├── todos/
            │   ├── createTodo.test.ts
            │   ├── listTodos.test.ts
            │   ├── updateTodo.test.ts
            │   └── deleteTodo.test.ts
            └── labels/
                ├── createLabel.test.ts
                ├── listLabels.test.ts
                ├── updateLabel.test.ts
                └── deleteLabel.test.ts
```

One file per public function, one test file per public function. Schemas are co-located by entity. The `InMemoryRepository` is a real implementation of the `Repository` interface — not a mock — exported from `test-support/` so consumers (later plans) can reuse it.

---

## Branch

All work for this plan happens on the existing branch `plan/scaffold-and-domain`. The Haven workflow rule (`.claude/rules/haven-workflow.md`) requires a feature branch — this is it. Commit after each task. Open a PR at the end.

---

### Task 1: Workspace scaffold

**Files:**
- Create: `package.json`
- Create: `pnpm-workspace.yaml`
- Create: `tsconfig.base.json`
- Create: `.nvmrc`
- Create: `.prettierrc`
- Create: `.eslintrc.cjs`

- [ ] **Step 1: Confirm pnpm and node versions**

Run: `node -v && pnpm -v`
Expected: Node `v20.x`, pnpm `>=9`. If pnpm is missing: `npm install -g pnpm`.

- [ ] **Step 2: Write `.nvmrc`**

```
20
```

- [ ] **Step 3: Write workspace root `package.json`**

```json
{
  "name": "cairn",
  "private": true,
  "version": "0.0.0",
  "packageManager": "pnpm@9.12.0",
  "engines": { "node": ">=20" },
  "scripts": {
    "build": "pnpm -r --filter './packages/**' --filter './services/**' --filter './apps/**' run build",
    "test": "pnpm -r run test",
    "lint": "pnpm -r run lint",
    "typecheck": "pnpm -r run typecheck"
  },
  "devDependencies": {
    "typescript": "^5.6.0",
    "prettier": "^3.3.3",
    "eslint": "^9.13.0",
    "@typescript-eslint/parser": "^8.10.0",
    "@typescript-eslint/eslint-plugin": "^8.10.0"
  }
}
```

- [ ] **Step 4: Write `pnpm-workspace.yaml`**

```yaml
packages:
  - "packages/*"
  - "services/*"
  - "apps/*"
```

- [ ] **Step 5: Write `tsconfig.base.json`**

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "Bundler",
    "lib": ["ES2022"],
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "noImplicitOverride": true,
    "esModuleInterop": true,
    "forceConsistentCasingInFileNames": true,
    "skipLibCheck": true,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true,
    "resolveJsonModule": true,
    "isolatedModules": true
  }
}
```

- [ ] **Step 6: Write `.prettierrc`**

```json
{
  "singleQuote": true,
  "trailingComma": "all",
  "printWidth": 100,
  "tabWidth": 2,
  "semi": true
}
```

- [ ] **Step 7: Write `.eslintrc.cjs`**

```js
module.exports = {
  root: true,
  parser: '@typescript-eslint/parser',
  parserOptions: { ecmaVersion: 2022, sourceType: 'module' },
  plugins: ['@typescript-eslint'],
  extends: [
    'eslint:recommended',
    'plugin:@typescript-eslint/recommended',
  ],
  ignorePatterns: ['dist', 'node_modules', '.next', 'coverage'],
  rules: {
    '@typescript-eslint/no-unused-vars': ['error', { argsIgnorePattern: '^_' }],
  },
};
```

- [ ] **Step 8: Install dependencies**

Run: `pnpm install`
Expected: lockfile created, `node_modules/` populated, no errors.

- [ ] **Step 9: Commit**

```bash
git add package.json pnpm-workspace.yaml tsconfig.base.json .nvmrc .prettierrc .eslintrc.cjs pnpm-lock.yaml
git commit -m "chore: scaffold pnpm workspace with typescript and lint"
```

---

### Task 2: `packages/domain` skeleton

**Files:**
- Create: `packages/domain/package.json`
- Create: `packages/domain/tsconfig.json`
- Create: `packages/domain/vitest.config.ts`
- Create: `packages/domain/src/index.ts`

- [ ] **Step 1: Write `packages/domain/package.json`**

```json
{
  "name": "@cairn/domain",
  "version": "0.0.0",
  "private": true,
  "type": "module",
  "main": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "exports": {
    ".": "./src/index.ts",
    "./test-support": "./test-support/InMemoryRepository.ts"
  },
  "scripts": {
    "build": "tsc -p tsconfig.json",
    "test": "vitest run",
    "test:watch": "vitest",
    "lint": "eslint 'src/**/*.ts' 'test/**/*.ts' 'test-support/**/*.ts'",
    "typecheck": "tsc -p tsconfig.json --noEmit"
  },
  "dependencies": {
    "zod": "^3.23.8",
    "ulid": "^2.3.0"
  },
  "devDependencies": {
    "vitest": "^2.1.0",
    "@types/node": "^20.16.0"
  }
}
```

- [ ] **Step 2: Write `packages/domain/tsconfig.json`**

```json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": {
    "outDir": "dist",
    "rootDir": ".",
    "types": ["node"]
  },
  "include": ["src/**/*", "test-support/**/*"]
}
```

- [ ] **Step 3: Write `packages/domain/vitest.config.ts`**

```ts
import { defineConfig } from 'vitest/config';

export default defineConfig({
  test: {
    include: ['test/**/*.test.ts'],
    globals: false,
    coverage: {
      provider: 'v8',
      reporter: ['text', 'lcov'],
    },
  },
});
```

- [ ] **Step 4: Write a placeholder `packages/domain/src/index.ts`**

```ts
export {};
```

- [ ] **Step 5: Install package dependencies**

Run: `pnpm install`
Expected: `@cairn/domain` listed in workspace, no errors.

- [ ] **Step 6: Verify build + typecheck pass on the empty package**

Run: `pnpm --filter @cairn/domain typecheck`
Expected: no errors.

- [ ] **Step 7: Commit**

```bash
git add packages/domain pnpm-lock.yaml
git commit -m "chore: scaffold @cairn/domain package"
```

---

### Task 3: `ids` module — ULID with injectable clock

The domain functions need ULIDs and timestamps. Both must be injectable so tests are deterministic. We model this as a `Clock` interface (`now(): Date`) and a `IdGenerator` interface (`next(): string`). Production wires real implementations; tests pass fakes.

**Files:**
- Create: `packages/domain/src/ids.ts`
- Create: `packages/domain/test/ids.test.ts`

- [ ] **Step 1: Write the failing test**

```ts
// packages/domain/test/ids.test.ts
import { describe, it, expect } from 'vitest';
import { fixedClock, sequentialIdGenerator, systemClock, ulidGenerator } from '../src/ids.js';

describe('fixedClock', () => {
  it('always returns the supplied date', () => {
    const clock = fixedClock(new Date('2026-05-22T10:00:00Z'));
    expect(clock.now().toISOString()).toBe('2026-05-22T10:00:00.000Z');
    expect(clock.now().toISOString()).toBe('2026-05-22T10:00:00.000Z');
  });
});

describe('sequentialIdGenerator', () => {
  it('returns ids in order, prefixed', () => {
    const gen = sequentialIdGenerator('todo');
    expect(gen.next()).toBe('todo_0001');
    expect(gen.next()).toBe('todo_0002');
    expect(gen.next()).toBe('todo_0003');
  });
});

describe('systemClock', () => {
  it('returns current time', () => {
    const before = Date.now();
    const got = systemClock.now().getTime();
    const after = Date.now();
    expect(got).toBeGreaterThanOrEqual(before);
    expect(got).toBeLessThanOrEqual(after);
  });
});

describe('ulidGenerator', () => {
  it('returns 26-char ULID strings, monotonically increasing within the same ms', () => {
    const gen = ulidGenerator();
    const a = gen.next();
    const b = gen.next();
    expect(a).toMatch(/^[0-9A-HJKMNP-TV-Z]{26}$/);
    expect(b).toMatch(/^[0-9A-HJKMNP-TV-Z]{26}$/);
    expect(a < b).toBe(true);
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `pnpm --filter @cairn/domain test`
Expected: FAIL — module `../src/ids.js` does not export those names.

- [ ] **Step 3: Write the implementation**

```ts
// packages/domain/src/ids.ts
import { monotonicFactory } from 'ulid';

export interface Clock {
  now(): Date;
}

export interface IdGenerator {
  next(): string;
}

export const systemClock: Clock = {
  now: () => new Date(),
};

export const fixedClock = (date: Date): Clock => ({
  now: () => date,
});

export const ulidGenerator = (): IdGenerator => {
  const ulid = monotonicFactory();
  return { next: () => ulid() };
};

export const sequentialIdGenerator = (prefix: string): IdGenerator => {
  let n = 0;
  return {
    next: () => {
      n += 1;
      return `${prefix}_${String(n).padStart(4, '0')}`;
    },
  };
};
```

- [ ] **Step 4: Run test to verify it passes**

Run: `pnpm --filter @cairn/domain test`
Expected: 4 tests pass.

- [ ] **Step 5: Commit**

```bash
git add packages/domain/src/ids.ts packages/domain/test/ids.test.ts
git commit -m "feat(domain): add Clock and IdGenerator with ulid impls"
```

---

### Task 4a: `Label` schema

**Files:**
- Create: `packages/domain/src/schemas/label.ts`
- Create: `packages/domain/test/schemas/label.test.ts`

- [ ] **Step 1: Write the failing test**

```ts
// packages/domain/test/schemas/label.test.ts
import { describe, it, expect } from 'vitest';
import { Label, NewLabelInput, UpdateLabelInput } from '../../src/schemas/label.js';

describe('Label', () => {
  it('parses a valid label', () => {
    const parsed = Label.parse({
      id: '01J0C5Q2YXBV4PJSK0E0TKZ7AB',
      name: 'home',
      colour: '#3366ff',
      createdAt: '2026-05-22T10:00:00.000Z',
    });
    expect(parsed.name).toBe('home');
  });

  it('rejects an invalid colour', () => {
    expect(() =>
      Label.parse({
        id: '01J0C5Q2YXBV4PJSK0E0TKZ7AB',
        name: 'home',
        colour: 'red',
        createdAt: '2026-05-22T10:00:00.000Z',
      }),
    ).toThrow();
  });

  it('rejects an empty name', () => {
    expect(() =>
      Label.parse({
        id: '01J0C5Q2YXBV4PJSK0E0TKZ7AB',
        name: '',
        colour: '#3366ff',
        createdAt: '2026-05-22T10:00:00.000Z',
      }),
    ).toThrow();
  });
});

describe('NewLabelInput', () => {
  it('accepts name + colour only', () => {
    const parsed = NewLabelInput.parse({ name: 'work', colour: '#aa00bb' });
    expect(parsed).toEqual({ name: 'work', colour: '#aa00bb' });
  });

  it('rejects extra fields', () => {
    expect(() =>
      NewLabelInput.parse({ name: 'work', colour: '#aa00bb', id: 'x' }),
    ).toThrow();
  });
});

describe('UpdateLabelInput', () => {
  it('accepts a partial update', () => {
    expect(UpdateLabelInput.parse({ name: 'errands' })).toEqual({ name: 'errands' });
    expect(UpdateLabelInput.parse({ colour: '#000000' })).toEqual({ colour: '#000000' });
  });

  it('rejects an empty update', () => {
    expect(() => UpdateLabelInput.parse({})).toThrow();
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `pnpm --filter @cairn/domain test`
Expected: FAIL — schemas not defined.

- [ ] **Step 3: Write the implementation**

```ts
// packages/domain/src/schemas/label.ts
import { z } from 'zod';

const HEX_COLOUR = /^#[0-9a-fA-F]{6}$/;

export const Label = z
  .object({
    id: z.string().min(1),
    name: z.string().min(1).max(64),
    colour: z.string().regex(HEX_COLOUR, 'colour must be #RRGGBB'),
    createdAt: z.string().datetime(),
  })
  .strict();
export type Label = z.infer<typeof Label>;

export const NewLabelInput = Label.pick({ name: true, colour: true }).strict();
export type NewLabelInput = z.infer<typeof NewLabelInput>;

export const UpdateLabelInput = NewLabelInput.partial()
  .strict()
  .refine((v) => Object.keys(v).length > 0, { message: 'at least one field required' });
export type UpdateLabelInput = z.infer<typeof UpdateLabelInput>;
```

- [ ] **Step 4: Run test to verify it passes**

Run: `pnpm --filter @cairn/domain test`
Expected: all tests pass.

- [ ] **Step 5: Commit**

```bash
git add packages/domain/src/schemas/label.ts packages/domain/test/schemas/label.test.ts
git commit -m "feat(domain): add Label, NewLabelInput, UpdateLabelInput schemas"
```

---

### Task 4b: `Todo` schema

**Files:**
- Create: `packages/domain/src/schemas/todo.ts`
- Create: `packages/domain/test/schemas/todo.test.ts`

- [ ] **Step 1: Write the failing test**

```ts
// packages/domain/test/schemas/todo.test.ts
import { describe, it, expect } from 'vitest';
import { Todo, NewTodoInput, UpdateTodoInput } from '../../src/schemas/todo.js';

const validTodo = {
  id: '01J0C5Q2YXBV4PJSK0E0TKZ7AB',
  title: 'Buy milk',
  notes: 'semi-skimmed',
  labels: ['01J0C5Q2YXBV4PJSK0E0TKZ7AC'],
  dueDate: '2026-05-23',
  done: false,
  createdAt: '2026-05-22T10:00:00.000Z',
  updatedAt: '2026-05-22T10:00:00.000Z',
  source: 'manual' as const,
};

describe('Todo', () => {
  it('parses a valid todo', () => {
    expect(Todo.parse(validTodo).title).toBe('Buy milk');
  });

  it('parses an email-sourced todo', () => {
    expect(Todo.parse({ ...validTodo, source: 'email' }).source).toBe('email');
  });

  it('allows omitted notes and dueDate', () => {
    const { notes: _n, dueDate: _d, ...rest } = validTodo;
    const parsed = Todo.parse(rest);
    expect(parsed.notes).toBeUndefined();
    expect(parsed.dueDate).toBeUndefined();
  });

  it('rejects empty title', () => {
    expect(() => Todo.parse({ ...validTodo, title: '' })).toThrow();
  });

  it('rejects bad due date', () => {
    expect(() => Todo.parse({ ...validTodo, dueDate: '23-05-2026' })).toThrow();
  });

  it('rejects unknown source', () => {
    expect(() => Todo.parse({ ...validTodo, source: 'sms' })).toThrow();
  });
});

describe('NewTodoInput', () => {
  it('accepts minimum input', () => {
    expect(NewTodoInput.parse({ title: 'X', source: 'manual' })).toEqual({
      title: 'X',
      source: 'manual',
      labels: [],
    });
  });

  it('defaults labels to []', () => {
    const parsed = NewTodoInput.parse({ title: 'X', source: 'manual' });
    expect(parsed.labels).toEqual([]);
  });
});

describe('UpdateTodoInput', () => {
  it('accepts a partial update', () => {
    expect(UpdateTodoInput.parse({ done: true })).toEqual({ done: true });
  });

  it('rejects empty', () => {
    expect(() => UpdateTodoInput.parse({})).toThrow();
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `pnpm --filter @cairn/domain test`
Expected: FAIL — `../../src/schemas/todo.js` does not exist.

- [ ] **Step 3: Write the implementation**

```ts
// packages/domain/src/schemas/todo.ts
import { z } from 'zod';

const ISO_DATE = /^\d{4}-\d{2}-\d{2}$/;

export const TodoSource = z.enum(['manual', 'email']);
export type TodoSource = z.infer<typeof TodoSource>;

export const Todo = z
  .object({
    id: z.string().min(1),
    title: z.string().min(1).max(200),
    notes: z.string().max(32_000).optional(),
    labels: z.array(z.string()).default([]),
    dueDate: z.string().regex(ISO_DATE, 'dueDate must be YYYY-MM-DD').optional(),
    done: z.boolean().default(false),
    createdAt: z.string().datetime(),
    updatedAt: z.string().datetime(),
    source: TodoSource,
  })
  .strict();
export type Todo = z.infer<typeof Todo>;

export const NewTodoInput = z
  .object({
    title: z.string().min(1).max(200),
    notes: z.string().max(32_000).optional(),
    labels: z.array(z.string()).default([]),
    dueDate: z.string().regex(ISO_DATE).optional(),
    source: TodoSource,
  })
  .strict();
export type NewTodoInput = z.infer<typeof NewTodoInput>;

export const UpdateTodoInput = z
  .object({
    title: z.string().min(1).max(200).optional(),
    notes: z.string().max(32_000).optional(),
    labels: z.array(z.string()).optional(),
    dueDate: z.string().regex(ISO_DATE).nullable().optional(),
    done: z.boolean().optional(),
  })
  .strict()
  .refine((v) => Object.keys(v).length > 0, { message: 'at least one field required' });
export type UpdateTodoInput = z.infer<typeof UpdateTodoInput>;
```

- [ ] **Step 4: Run test to verify it passes**

Run: `pnpm --filter @cairn/domain test`
Expected: all tests pass.

- [ ] **Step 5: Commit**

```bash
git add packages/domain/src/schemas/todo.ts packages/domain/test/schemas/todo.test.ts
git commit -m "feat(domain): add Todo, NewTodoInput, UpdateTodoInput schemas"
```

---

### Task 5: `Repository` interface + `InMemoryRepository`

The `Repository` is the seam between pure domain logic and persistence. The in-memory implementation goes in `test-support/` so later plans (API Lambda, email-ingest Lambda) can reuse it for their own integration tests without depending on AWS.

**Files:**
- Create: `packages/domain/src/repository.ts`
- Create: `packages/domain/test-support/InMemoryRepository.ts`
- Create: `packages/domain/test/repository.contract.test.ts`

- [ ] **Step 1: Write the failing test**

```ts
// packages/domain/test/repository.contract.test.ts
import { describe, it, expect, beforeEach } from 'vitest';
import { InMemoryRepository } from '../test-support/InMemoryRepository.js';
import type { Todo } from '../src/schemas/todo.js';
import type { Label } from '../src/schemas/label.js';

const sampleTodo: Todo = {
  id: '01J_TODO_1',
  title: 'A',
  labels: [],
  done: false,
  createdAt: '2026-05-22T10:00:00.000Z',
  updatedAt: '2026-05-22T10:00:00.000Z',
  source: 'manual',
};

const sampleLabel: Label = {
  id: '01J_LABEL_1',
  name: 'home',
  colour: '#3366ff',
  createdAt: '2026-05-22T10:00:00.000Z',
};

describe('InMemoryRepository — todos', () => {
  let repo: InMemoryRepository;
  beforeEach(() => {
    repo = new InMemoryRepository();
  });

  it('puts and gets a todo', async () => {
    await repo.putTodo(sampleTodo);
    expect(await repo.getTodo('01J_TODO_1')).toEqual(sampleTodo);
  });

  it('returns undefined for missing todo', async () => {
    expect(await repo.getTodo('missing')).toBeUndefined();
  });

  it('lists all todos newest-first by createdAt', async () => {
    await repo.putTodo({ ...sampleTodo, id: 'a', createdAt: '2026-05-22T10:00:00.000Z' });
    await repo.putTodo({ ...sampleTodo, id: 'b', createdAt: '2026-05-22T11:00:00.000Z' });
    const list = await repo.listTodos();
    expect(list.map((t) => t.id)).toEqual(['b', 'a']);
  });

  it('lists open todos only when filter applied', async () => {
    await repo.putTodo({ ...sampleTodo, id: 'open' });
    await repo.putTodo({ ...sampleTodo, id: 'closed', done: true });
    const list = await repo.listTodos({ done: false });
    expect(list.map((t) => t.id)).toEqual(['open']);
  });

  it('deletes a todo', async () => {
    await repo.putTodo(sampleTodo);
    await repo.deleteTodo(sampleTodo.id);
    expect(await repo.getTodo(sampleTodo.id)).toBeUndefined();
  });
});

describe('InMemoryRepository — labels', () => {
  let repo: InMemoryRepository;
  beforeEach(() => {
    repo = new InMemoryRepository();
  });

  it('puts and gets a label', async () => {
    await repo.putLabel(sampleLabel);
    expect(await repo.getLabel('01J_LABEL_1')).toEqual(sampleLabel);
  });

  it('lists all labels alphabetically by name', async () => {
    await repo.putLabel({ ...sampleLabel, id: 'a', name: 'work' });
    await repo.putLabel({ ...sampleLabel, id: 'b', name: 'errands' });
    await repo.putLabel({ ...sampleLabel, id: 'c', name: 'home' });
    const list = await repo.listLabels();
    expect(list.map((l) => l.name)).toEqual(['errands', 'home', 'work']);
  });

  it('finds a label by name', async () => {
    await repo.putLabel(sampleLabel);
    expect(await repo.findLabelByName('home')).toEqual(sampleLabel);
    expect(await repo.findLabelByName('Home')).toEqual(sampleLabel);
    expect(await repo.findLabelByName('missing')).toBeUndefined();
  });

  it('deletes a label', async () => {
    await repo.putLabel(sampleLabel);
    await repo.deleteLabel(sampleLabel.id);
    expect(await repo.getLabel(sampleLabel.id)).toBeUndefined();
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `pnpm --filter @cairn/domain test`
Expected: FAIL — modules don't exist.

- [ ] **Step 3: Write the `Repository` interface**

```ts
// packages/domain/src/repository.ts
import type { Todo } from './schemas/todo.js';
import type { Label } from './schemas/label.js';

export interface ListTodosFilter {
  done?: boolean;
}

export interface Repository {
  // Todos
  getTodo(id: string): Promise<Todo | undefined>;
  putTodo(todo: Todo): Promise<void>;
  listTodos(filter?: ListTodosFilter): Promise<Todo[]>;
  deleteTodo(id: string): Promise<void>;

  // Labels
  getLabel(id: string): Promise<Label | undefined>;
  putLabel(label: Label): Promise<void>;
  listLabels(): Promise<Label[]>;
  findLabelByName(name: string): Promise<Label | undefined>;
  deleteLabel(id: string): Promise<void>;
}
```

- [ ] **Step 4: Write the `InMemoryRepository`**

```ts
// packages/domain/test-support/InMemoryRepository.ts
import type { Repository, ListTodosFilter } from '../src/repository.js';
import type { Todo } from '../src/schemas/todo.js';
import type { Label } from '../src/schemas/label.js';

export class InMemoryRepository implements Repository {
  private readonly todos = new Map<string, Todo>();
  private readonly labels = new Map<string, Label>();

  async getTodo(id: string): Promise<Todo | undefined> {
    return this.todos.get(id);
  }

  async putTodo(todo: Todo): Promise<void> {
    this.todos.set(todo.id, todo);
  }

  async listTodos(filter?: ListTodosFilter): Promise<Todo[]> {
    const all = [...this.todos.values()];
    const filtered = filter?.done === undefined ? all : all.filter((t) => t.done === filter.done);
    return filtered.sort((a, b) => b.createdAt.localeCompare(a.createdAt));
  }

  async deleteTodo(id: string): Promise<void> {
    this.todos.delete(id);
  }

  async getLabel(id: string): Promise<Label | undefined> {
    return this.labels.get(id);
  }

  async putLabel(label: Label): Promise<void> {
    this.labels.set(label.id, label);
  }

  async listLabels(): Promise<Label[]> {
    return [...this.labels.values()].sort((a, b) => a.name.localeCompare(b.name));
  }

  async findLabelByName(name: string): Promise<Label | undefined> {
    const lower = name.toLowerCase();
    return [...this.labels.values()].find((l) => l.name.toLowerCase() === lower);
  }

  async deleteLabel(id: string): Promise<void> {
    this.labels.delete(id);
  }
}
```

- [ ] **Step 5: Run test to verify it passes**

Run: `pnpm --filter @cairn/domain test`
Expected: all tests pass.

- [ ] **Step 6: Commit**

```bash
git add packages/domain/src/repository.ts packages/domain/test-support/InMemoryRepository.ts packages/domain/test/repository.contract.test.ts
git commit -m "feat(domain): add Repository interface and InMemoryRepository"
```

---

### Task 6: `createTodo`

`createTodo` validates input, generates id + timestamps, persists, and returns the new `Todo`. Pure function over an injected `Repository`, `Clock`, and `IdGenerator`.

**Files:**
- Create: `packages/domain/src/todos/createTodo.ts`
- Create: `packages/domain/test/todos/createTodo.test.ts`

- [ ] **Step 1: Write the failing test**

```ts
// packages/domain/test/todos/createTodo.test.ts
import { describe, it, expect, beforeEach } from 'vitest';
import { createTodo } from '../../src/todos/createTodo.js';
import { fixedClock, sequentialIdGenerator } from '../../src/ids.js';
import { InMemoryRepository } from '../../test-support/InMemoryRepository.js';

describe('createTodo', () => {
  const clock = fixedClock(new Date('2026-05-22T10:00:00.000Z'));
  let repo: InMemoryRepository;
  let ids: ReturnType<typeof sequentialIdGenerator>;
  beforeEach(() => {
    repo = new InMemoryRepository();
    ids = sequentialIdGenerator('todo');
  });

  it('creates a manual todo with defaults', async () => {
    const todo = await createTodo(
      { repo, clock, ids },
      { title: 'Buy milk', source: 'manual' },
    );
    expect(todo).toEqual({
      id: 'todo_0001',
      title: 'Buy milk',
      labels: [],
      done: false,
      createdAt: '2026-05-22T10:00:00.000Z',
      updatedAt: '2026-05-22T10:00:00.000Z',
      source: 'manual',
    });
    expect(await repo.getTodo('todo_0001')).toEqual(todo);
  });

  it('persists optional fields when supplied', async () => {
    const todo = await createTodo(
      { repo, clock, ids },
      {
        title: 'Renew passport',
        notes: 'check expiry',
        labels: ['l1'],
        dueDate: '2026-06-01',
        source: 'manual',
      },
    );
    expect(todo.notes).toBe('check expiry');
    expect(todo.labels).toEqual(['l1']);
    expect(todo.dueDate).toBe('2026-06-01');
  });

  it('rejects invalid input', async () => {
    await expect(
      createTodo({ repo, clock, ids }, { title: '', source: 'manual' } as never),
    ).rejects.toThrow();
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `pnpm --filter @cairn/domain test`
Expected: FAIL — `createTodo` not exported.

- [ ] **Step 3: Write the implementation**

```ts
// packages/domain/src/todos/createTodo.ts
import type { Repository } from '../repository.js';
import type { Clock, IdGenerator } from '../ids.js';
import { NewTodoInput, Todo } from '../schemas/todo.js';

export interface CreateTodoDeps {
  repo: Repository;
  clock: Clock;
  ids: IdGenerator;
}

export const createTodo = async (
  deps: CreateTodoDeps,
  input: unknown,
): Promise<Todo> => {
  const parsed = NewTodoInput.parse(input);
  const now = deps.clock.now().toISOString();
  const todo: Todo = Todo.parse({
    id: deps.ids.next(),
    title: parsed.title,
    notes: parsed.notes,
    labels: parsed.labels,
    dueDate: parsed.dueDate,
    done: false,
    createdAt: now,
    updatedAt: now,
    source: parsed.source,
  });
  await deps.repo.putTodo(todo);
  return todo;
};
```

- [ ] **Step 4: Run test to verify it passes**

Run: `pnpm --filter @cairn/domain test`
Expected: all tests pass.

- [ ] **Step 5: Commit**

```bash
git add packages/domain/src/todos/createTodo.ts packages/domain/test/todos/createTodo.test.ts
git commit -m "feat(domain): add createTodo"
```

---

### Task 7: `listTodos`

Lists todos with optional `done` filter. Sorting is delegated to the repository (newest-first). Pure function — only the `Repository` is needed.

**Files:**
- Create: `packages/domain/src/todos/listTodos.ts`
- Create: `packages/domain/test/todos/listTodos.test.ts`

- [ ] **Step 1: Write the failing test**

```ts
// packages/domain/test/todos/listTodos.test.ts
import { describe, it, expect, beforeEach } from 'vitest';
import { listTodos } from '../../src/todos/listTodos.js';
import { InMemoryRepository } from '../../test-support/InMemoryRepository.js';
import type { Todo } from '../../src/schemas/todo.js';

const base: Todo = {
  id: '',
  title: 'x',
  labels: [],
  done: false,
  createdAt: '2026-05-22T10:00:00.000Z',
  updatedAt: '2026-05-22T10:00:00.000Z',
  source: 'manual',
};

describe('listTodos', () => {
  let repo: InMemoryRepository;
  beforeEach(() => {
    repo = new InMemoryRepository();
  });

  it('returns all todos when no filter', async () => {
    await repo.putTodo({ ...base, id: 'a' });
    await repo.putTodo({ ...base, id: 'b', done: true });
    const list = await listTodos({ repo });
    expect(list.map((t) => t.id).sort()).toEqual(['a', 'b']);
  });

  it('filters by done=false', async () => {
    await repo.putTodo({ ...base, id: 'open' });
    await repo.putTodo({ ...base, id: 'closed', done: true });
    const list = await listTodos({ repo }, { done: false });
    expect(list.map((t) => t.id)).toEqual(['open']);
  });

  it('filters by done=true', async () => {
    await repo.putTodo({ ...base, id: 'open' });
    await repo.putTodo({ ...base, id: 'closed', done: true });
    const list = await listTodos({ repo }, { done: true });
    expect(list.map((t) => t.id)).toEqual(['closed']);
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `pnpm --filter @cairn/domain test`
Expected: FAIL — `listTodos` not exported.

- [ ] **Step 3: Write the implementation**

```ts
// packages/domain/src/todos/listTodos.ts
import type { Repository, ListTodosFilter } from '../repository.js';
import type { Todo } from '../schemas/todo.js';

export interface ListTodosDeps {
  repo: Repository;
}

export const listTodos = async (
  deps: ListTodosDeps,
  filter?: ListTodosFilter,
): Promise<Todo[]> => {
  return deps.repo.listTodos(filter);
};
```

- [ ] **Step 4: Run test to verify it passes**

Run: `pnpm --filter @cairn/domain test`
Expected: all tests pass.

- [ ] **Step 5: Commit**

```bash
git add packages/domain/src/todos/listTodos.ts packages/domain/test/todos/listTodos.test.ts
git commit -m "feat(domain): add listTodos"
```

---

### Task 8: `updateTodo`

Validates partial input, applies the patch, bumps `updatedAt`, persists, returns the updated `Todo`. Throws if the todo does not exist.

**Files:**
- Create: `packages/domain/src/todos/updateTodo.ts`
- Create: `packages/domain/test/todos/updateTodo.test.ts`

- [ ] **Step 1: Write the failing test**

```ts
// packages/domain/test/todos/updateTodo.test.ts
import { describe, it, expect, beforeEach } from 'vitest';
import { updateTodo } from '../../src/todos/updateTodo.js';
import { fixedClock } from '../../src/ids.js';
import { InMemoryRepository } from '../../test-support/InMemoryRepository.js';
import type { Todo } from '../../src/schemas/todo.js';

const existing: Todo = {
  id: 't1',
  title: 'old',
  labels: [],
  done: false,
  createdAt: '2026-05-22T10:00:00.000Z',
  updatedAt: '2026-05-22T10:00:00.000Z',
  source: 'manual',
};

describe('updateTodo', () => {
  const clock = fixedClock(new Date('2026-05-22T11:00:00.000Z'));
  let repo: InMemoryRepository;
  beforeEach(async () => {
    repo = new InMemoryRepository();
    await repo.putTodo(existing);
  });

  it('updates the title and bumps updatedAt', async () => {
    const updated = await updateTodo({ repo, clock }, 't1', { title: 'new' });
    expect(updated.title).toBe('new');
    expect(updated.updatedAt).toBe('2026-05-22T11:00:00.000Z');
    expect(updated.createdAt).toBe(existing.createdAt);
  });

  it('marks done', async () => {
    const updated = await updateTodo({ repo, clock }, 't1', { done: true });
    expect(updated.done).toBe(true);
  });

  it('clears dueDate when null is supplied', async () => {
    await repo.putTodo({ ...existing, dueDate: '2026-06-01' });
    const updated = await updateTodo({ repo, clock }, 't1', { dueDate: null });
    expect(updated.dueDate).toBeUndefined();
  });

  it('throws when todo does not exist', async () => {
    await expect(updateTodo({ repo, clock }, 'missing', { done: true })).rejects.toThrow(
      /not found/i,
    );
  });

  it('rejects empty update', async () => {
    await expect(
      updateTodo({ repo, clock }, 't1', {} as never),
    ).rejects.toThrow();
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `pnpm --filter @cairn/domain test`
Expected: FAIL — `updateTodo` not exported.

- [ ] **Step 3: Write the implementation**

```ts
// packages/domain/src/todos/updateTodo.ts
import type { Repository } from '../repository.js';
import type { Clock } from '../ids.js';
import { Todo, UpdateTodoInput } from '../schemas/todo.js';

export interface UpdateTodoDeps {
  repo: Repository;
  clock: Clock;
}

export class TodoNotFoundError extends Error {
  constructor(public readonly id: string) {
    super(`Todo not found: ${id}`);
    this.name = 'TodoNotFoundError';
  }
}

export const updateTodo = async (
  deps: UpdateTodoDeps,
  id: string,
  input: unknown,
): Promise<Todo> => {
  const patch = UpdateTodoInput.parse(input);
  const current = await deps.repo.getTodo(id);
  if (!current) throw new TodoNotFoundError(id);

  const next: Todo = Todo.parse({
    ...current,
    ...(patch.title !== undefined && { title: patch.title }),
    ...(patch.notes !== undefined && { notes: patch.notes }),
    ...(patch.labels !== undefined && { labels: patch.labels }),
    ...(patch.dueDate !== undefined && {
      dueDate: patch.dueDate ?? undefined,
    }),
    ...(patch.done !== undefined && { done: patch.done }),
    updatedAt: deps.clock.now().toISOString(),
  });
  await deps.repo.putTodo(next);
  return next;
};
```

- [ ] **Step 4: Run test to verify it passes**

Run: `pnpm --filter @cairn/domain test`
Expected: all tests pass.

- [ ] **Step 5: Commit**

```bash
git add packages/domain/src/todos/updateTodo.ts packages/domain/test/todos/updateTodo.test.ts
git commit -m "feat(domain): add updateTodo"
```

---

### Task 9: `deleteTodo`

Idempotent delete. Returns `true` if a todo was removed, `false` if it did not exist (callers can decide whether to 404).

**Files:**
- Create: `packages/domain/src/todos/deleteTodo.ts`
- Create: `packages/domain/test/todos/deleteTodo.test.ts`

- [ ] **Step 1: Write the failing test**

```ts
// packages/domain/test/todos/deleteTodo.test.ts
import { describe, it, expect, beforeEach } from 'vitest';
import { deleteTodo } from '../../src/todos/deleteTodo.js';
import { InMemoryRepository } from '../../test-support/InMemoryRepository.js';
import type { Todo } from '../../src/schemas/todo.js';

const sample: Todo = {
  id: 't1',
  title: 'x',
  labels: [],
  done: false,
  createdAt: '2026-05-22T10:00:00.000Z',
  updatedAt: '2026-05-22T10:00:00.000Z',
  source: 'manual',
};

describe('deleteTodo', () => {
  let repo: InMemoryRepository;
  beforeEach(() => {
    repo = new InMemoryRepository();
  });

  it('returns true and removes when todo exists', async () => {
    await repo.putTodo(sample);
    expect(await deleteTodo({ repo }, 't1')).toBe(true);
    expect(await repo.getTodo('t1')).toBeUndefined();
  });

  it('returns false when todo does not exist', async () => {
    expect(await deleteTodo({ repo }, 'missing')).toBe(false);
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `pnpm --filter @cairn/domain test`
Expected: FAIL — `deleteTodo` not exported.

- [ ] **Step 3: Write the implementation**

```ts
// packages/domain/src/todos/deleteTodo.ts
import type { Repository } from '../repository.js';

export interface DeleteTodoDeps {
  repo: Repository;
}

export const deleteTodo = async (
  deps: DeleteTodoDeps,
  id: string,
): Promise<boolean> => {
  const existing = await deps.repo.getTodo(id);
  if (!existing) return false;
  await deps.repo.deleteTodo(id);
  return true;
};
```

- [ ] **Step 4: Run test to verify it passes**

Run: `pnpm --filter @cairn/domain test`
Expected: all tests pass.

- [ ] **Step 5: Commit**

```bash
git add packages/domain/src/todos/deleteTodo.ts packages/domain/test/todos/deleteTodo.test.ts
git commit -m "feat(domain): add deleteTodo"
```

---

### Task 10: `createLabel`

Validates input, generates id + createdAt, persists. Rejects duplicate names (case-insensitive).

**Files:**
- Create: `packages/domain/src/labels/createLabel.ts`
- Create: `packages/domain/test/labels/createLabel.test.ts`

- [ ] **Step 1: Write the failing test**

```ts
// packages/domain/test/labels/createLabel.test.ts
import { describe, it, expect, beforeEach } from 'vitest';
import { createLabel, DuplicateLabelNameError } from '../../src/labels/createLabel.js';
import { fixedClock, sequentialIdGenerator } from '../../src/ids.js';
import { InMemoryRepository } from '../../test-support/InMemoryRepository.js';

describe('createLabel', () => {
  const clock = fixedClock(new Date('2026-05-22T10:00:00.000Z'));
  let repo: InMemoryRepository;
  let ids: ReturnType<typeof sequentialIdGenerator>;
  beforeEach(() => {
    repo = new InMemoryRepository();
    ids = sequentialIdGenerator('label');
  });

  it('creates a label', async () => {
    const label = await createLabel(
      { repo, clock, ids },
      { name: 'home', colour: '#3366ff' },
    );
    expect(label).toEqual({
      id: 'label_0001',
      name: 'home',
      colour: '#3366ff',
      createdAt: '2026-05-22T10:00:00.000Z',
    });
    expect(await repo.getLabel('label_0001')).toEqual(label);
  });

  it('rejects duplicate name (case-insensitive)', async () => {
    await createLabel({ repo, clock, ids }, { name: 'Home', colour: '#3366ff' });
    await expect(
      createLabel({ repo, clock, ids }, { name: 'home', colour: '#000000' }),
    ).rejects.toBeInstanceOf(DuplicateLabelNameError);
  });

  it('rejects invalid input', async () => {
    await expect(
      createLabel({ repo, clock, ids }, { name: '', colour: '#3366ff' } as never),
    ).rejects.toThrow();
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `pnpm --filter @cairn/domain test`
Expected: FAIL.

- [ ] **Step 3: Write the implementation**

```ts
// packages/domain/src/labels/createLabel.ts
import type { Repository } from '../repository.js';
import type { Clock, IdGenerator } from '../ids.js';
import { Label, NewLabelInput } from '../schemas/label.js';

export interface CreateLabelDeps {
  repo: Repository;
  clock: Clock;
  ids: IdGenerator;
}

export class DuplicateLabelNameError extends Error {
  constructor(public readonly name: string) {
    super(`Label name already exists: ${name}`);
    this.name = 'DuplicateLabelNameError';
  }
}

export const createLabel = async (
  deps: CreateLabelDeps,
  input: unknown,
): Promise<Label> => {
  const parsed = NewLabelInput.parse(input);
  const existing = await deps.repo.findLabelByName(parsed.name);
  if (existing) throw new DuplicateLabelNameError(parsed.name);

  const label: Label = Label.parse({
    id: deps.ids.next(),
    name: parsed.name,
    colour: parsed.colour,
    createdAt: deps.clock.now().toISOString(),
  });
  await deps.repo.putLabel(label);
  return label;
};
```

- [ ] **Step 4: Run test to verify it passes**

Run: `pnpm --filter @cairn/domain test`
Expected: all tests pass.

- [ ] **Step 5: Commit**

```bash
git add packages/domain/src/labels/createLabel.ts packages/domain/test/labels/createLabel.test.ts
git commit -m "feat(domain): add createLabel"
```

---

### Task 11: `listLabels`

Thin pass-through to the repository (which sorts alphabetically by name).

**Files:**
- Create: `packages/domain/src/labels/listLabels.ts`
- Create: `packages/domain/test/labels/listLabels.test.ts`

- [ ] **Step 1: Write the failing test**

```ts
// packages/domain/test/labels/listLabels.test.ts
import { describe, it, expect, beforeEach } from 'vitest';
import { listLabels } from '../../src/labels/listLabels.js';
import { InMemoryRepository } from '../../test-support/InMemoryRepository.js';
import type { Label } from '../../src/schemas/label.js';

const base: Label = {
  id: '',
  name: '',
  colour: '#3366ff',
  createdAt: '2026-05-22T10:00:00.000Z',
};

describe('listLabels', () => {
  let repo: InMemoryRepository;
  beforeEach(() => {
    repo = new InMemoryRepository();
  });

  it('returns labels sorted by name', async () => {
    await repo.putLabel({ ...base, id: 'a', name: 'work' });
    await repo.putLabel({ ...base, id: 'b', name: 'errands' });
    await repo.putLabel({ ...base, id: 'c', name: 'home' });
    const list = await listLabels({ repo });
    expect(list.map((l) => l.name)).toEqual(['errands', 'home', 'work']);
  });

  it('returns empty when none', async () => {
    expect(await listLabels({ repo })).toEqual([]);
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `pnpm --filter @cairn/domain test`
Expected: FAIL.

- [ ] **Step 3: Write the implementation**

```ts
// packages/domain/src/labels/listLabels.ts
import type { Repository } from '../repository.js';
import type { Label } from '../schemas/label.js';

export interface ListLabelsDeps {
  repo: Repository;
}

export const listLabels = async (deps: ListLabelsDeps): Promise<Label[]> => {
  return deps.repo.listLabels();
};
```

- [ ] **Step 4: Run test to verify it passes**

Run: `pnpm --filter @cairn/domain test`
Expected: all tests pass.

- [ ] **Step 5: Commit**

```bash
git add packages/domain/src/labels/listLabels.ts packages/domain/test/labels/listLabels.test.ts
git commit -m "feat(domain): add listLabels"
```

---

### Task 12: `updateLabel`

Validates partial input, applies the patch, persists. Rejects rename to an existing name (case-insensitive). Throws if the label does not exist.

**Files:**
- Create: `packages/domain/src/labels/updateLabel.ts`
- Create: `packages/domain/test/labels/updateLabel.test.ts`

- [ ] **Step 1: Write the failing test**

```ts
// packages/domain/test/labels/updateLabel.test.ts
import { describe, it, expect, beforeEach } from 'vitest';
import { updateLabel, LabelNotFoundError } from '../../src/labels/updateLabel.js';
import { DuplicateLabelNameError } from '../../src/labels/createLabel.js';
import { InMemoryRepository } from '../../test-support/InMemoryRepository.js';
import type { Label } from '../../src/schemas/label.js';

const home: Label = {
  id: 'l1',
  name: 'home',
  colour: '#3366ff',
  createdAt: '2026-05-22T10:00:00.000Z',
};
const work: Label = {
  id: 'l2',
  name: 'work',
  colour: '#aa0000',
  createdAt: '2026-05-22T10:00:00.000Z',
};

describe('updateLabel', () => {
  let repo: InMemoryRepository;
  beforeEach(async () => {
    repo = new InMemoryRepository();
    await repo.putLabel(home);
    await repo.putLabel(work);
  });

  it('updates colour', async () => {
    const updated = await updateLabel({ repo }, 'l1', { colour: '#000000' });
    expect(updated.colour).toBe('#000000');
    expect(updated.name).toBe('home');
  });

  it('renames', async () => {
    const updated = await updateLabel({ repo }, 'l1', { name: 'house' });
    expect(updated.name).toBe('house');
  });

  it('rejects rename to an existing name (case-insensitive)', async () => {
    await expect(
      updateLabel({ repo }, 'l1', { name: 'Work' }),
    ).rejects.toBeInstanceOf(DuplicateLabelNameError);
  });

  it('allows rename to same name (no-op)', async () => {
    const updated = await updateLabel({ repo }, 'l1', { name: 'Home' });
    expect(updated.name).toBe('Home');
  });

  it('throws when label does not exist', async () => {
    await expect(
      updateLabel({ repo }, 'missing', { colour: '#000000' }),
    ).rejects.toBeInstanceOf(LabelNotFoundError);
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `pnpm --filter @cairn/domain test`
Expected: FAIL.

- [ ] **Step 3: Write the implementation**

```ts
// packages/domain/src/labels/updateLabel.ts
import type { Repository } from '../repository.js';
import { Label, UpdateLabelInput } from '../schemas/label.js';
import { DuplicateLabelNameError } from './createLabel.js';

export interface UpdateLabelDeps {
  repo: Repository;
}

export class LabelNotFoundError extends Error {
  constructor(public readonly id: string) {
    super(`Label not found: ${id}`);
    this.name = 'LabelNotFoundError';
  }
}

export const updateLabel = async (
  deps: UpdateLabelDeps,
  id: string,
  input: unknown,
): Promise<Label> => {
  const patch = UpdateLabelInput.parse(input);
  const current = await deps.repo.getLabel(id);
  if (!current) throw new LabelNotFoundError(id);

  if (patch.name !== undefined && patch.name.toLowerCase() !== current.name.toLowerCase()) {
    const clash = await deps.repo.findLabelByName(patch.name);
    if (clash && clash.id !== id) throw new DuplicateLabelNameError(patch.name);
  }

  const next: Label = Label.parse({
    ...current,
    ...(patch.name !== undefined && { name: patch.name }),
    ...(patch.colour !== undefined && { colour: patch.colour }),
  });
  await deps.repo.putLabel(next);
  return next;
};
```

- [ ] **Step 4: Run test to verify it passes**

Run: `pnpm --filter @cairn/domain test`
Expected: all tests pass.

- [ ] **Step 5: Commit**

```bash
git add packages/domain/src/labels/updateLabel.ts packages/domain/test/labels/updateLabel.test.ts
git commit -m "feat(domain): add updateLabel"
```

---

### Task 13: `deleteLabel`

Idempotent delete. Also strips the deleted label id from any todos that reference it (so the UI never shows a dangling label). Returns `true` if a label was removed, `false` otherwise.

**Files:**
- Create: `packages/domain/src/labels/deleteLabel.ts`
- Create: `packages/domain/test/labels/deleteLabel.test.ts`

- [ ] **Step 1: Write the failing test**

```ts
// packages/domain/test/labels/deleteLabel.test.ts
import { describe, it, expect, beforeEach } from 'vitest';
import { deleteLabel } from '../../src/labels/deleteLabel.js';
import { fixedClock } from '../../src/ids.js';
import { InMemoryRepository } from '../../test-support/InMemoryRepository.js';
import type { Label } from '../../src/schemas/label.js';
import type { Todo } from '../../src/schemas/todo.js';

const label: Label = {
  id: 'l1',
  name: 'home',
  colour: '#3366ff',
  createdAt: '2026-05-22T10:00:00.000Z',
};
const todoBase: Todo = {
  id: '',
  title: 'x',
  labels: [],
  done: false,
  createdAt: '2026-05-22T10:00:00.000Z',
  updatedAt: '2026-05-22T10:00:00.000Z',
  source: 'manual',
};

describe('deleteLabel', () => {
  const clock = fixedClock(new Date('2026-05-22T11:00:00.000Z'));
  let repo: InMemoryRepository;
  beforeEach(() => {
    repo = new InMemoryRepository();
  });

  it('returns true and removes when label exists', async () => {
    await repo.putLabel(label);
    expect(await deleteLabel({ repo, clock }, 'l1')).toBe(true);
    expect(await repo.getLabel('l1')).toBeUndefined();
  });

  it('strips the label from todos that reference it', async () => {
    await repo.putLabel(label);
    await repo.putTodo({ ...todoBase, id: 't1', labels: ['l1', 'l2'] });
    await repo.putTodo({ ...todoBase, id: 't2', labels: ['l2'] });

    await deleteLabel({ repo, clock }, 'l1');

    expect((await repo.getTodo('t1'))?.labels).toEqual(['l2']);
    expect((await repo.getTodo('t1'))?.updatedAt).toBe('2026-05-22T11:00:00.000Z');
    expect((await repo.getTodo('t2'))?.labels).toEqual(['l2']);
    expect((await repo.getTodo('t2'))?.updatedAt).toBe(todoBase.updatedAt);
  });

  it('returns false when label does not exist', async () => {
    expect(await deleteLabel({ repo, clock }, 'missing')).toBe(false);
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `pnpm --filter @cairn/domain test`
Expected: FAIL.

- [ ] **Step 3: Write the implementation**

```ts
// packages/domain/src/labels/deleteLabel.ts
import type { Repository } from '../repository.js';
import type { Clock } from '../ids.js';

export interface DeleteLabelDeps {
  repo: Repository;
  clock: Clock;
}

export const deleteLabel = async (
  deps: DeleteLabelDeps,
  id: string,
): Promise<boolean> => {
  const existing = await deps.repo.getLabel(id);
  if (!existing) return false;

  const todos = await deps.repo.listTodos();
  const now = deps.clock.now().toISOString();
  for (const todo of todos) {
    if (todo.labels.includes(id)) {
      await deps.repo.putTodo({
        ...todo,
        labels: todo.labels.filter((l) => l !== id),
        updatedAt: now,
      });
    }
  }

  await deps.repo.deleteLabel(id);
  return true;
};
```

- [ ] **Step 4: Run test to verify it passes**

Run: `pnpm --filter @cairn/domain test`
Expected: all tests pass.

- [ ] **Step 5: Commit**

```bash
git add packages/domain/src/labels/deleteLabel.ts packages/domain/test/labels/deleteLabel.test.ts
git commit -m "feat(domain): add deleteLabel with cascade strip from todos"
```

---

### Task 14: Public exports

Pull everything visible into `src/index.ts` so consumers (later plans: API Lambda, email-ingest Lambda) can `import { createTodo, ... } from '@cairn/domain'`.

**Files:**
- Modify: `packages/domain/src/index.ts`

- [ ] **Step 1: Replace the placeholder index**

```ts
// packages/domain/src/index.ts
export * from './ids.js';
export * from './repository.js';

export * from './schemas/label.js';
export * from './schemas/todo.js';

export * from './todos/createTodo.js';
export * from './todos/listTodos.js';
export * from './todos/updateTodo.js';
export * from './todos/deleteTodo.js';

export * from './labels/createLabel.js';
export * from './labels/listLabels.js';
export * from './labels/updateLabel.js';
export * from './labels/deleteLabel.js';
```

- [ ] **Step 2: Verify the package builds**

Run: `pnpm --filter @cairn/domain build`
Expected: `dist/` produced, no errors.

- [ ] **Step 3: Verify the full test suite still passes**

Run: `pnpm --filter @cairn/domain test`
Expected: all tests pass.

- [ ] **Step 4: Verify lint and typecheck**

Run: `pnpm --filter @cairn/domain lint && pnpm --filter @cairn/domain typecheck`
Expected: no errors.

- [ ] **Step 5: Commit**

```bash
git add packages/domain/src/index.ts
git commit -m "feat(domain): export public API from index"
```

---

## Done — what you have at this point

After Task 14 the repo contains:

- A working pnpm monorepo with strict TS, ESLint, Prettier.
- `@cairn/domain` package: schemas, ids, repository interface, in-memory
  repository, and pure functions for the full CRUD over todos and labels.
- A test suite that runs with `pnpm test` — no Docker, no AWS, no HTTP.
- Nothing is mocked except, transitively, time and ULIDs (via the `Clock` and
  `IdGenerator` interfaces — those are real implementations, just deterministic
  ones).

This is the foundation everything else (API Lambda, email-ingest Lambda,
frontend, infra) will build on.

## Next plan

Plan 2 covers `services/api` (API Lambda + Terraform for API Gateway, Lambda,
DynamoDB) and stands the service up end-to-end for manual TODOs over HTTP.
Write it once Plan 1 is merged so it can reflect anything we learn during
implementation.

