# Cairn — Design

**Status**: Approved
**Date**: 2026-05-22
**Owner**: Paul Grenyer

## Summary

Cairn is a personal, single-user TODO service. TODOs can be created from a
Next.js UI or by sending an email to a dedicated address. TODOs support
predefined coloured labels, optional due dates, a done flag, and audit
timestamps. Filtering is by label and by done state.

The service is a small AWS serverless backend (API Gateway HTTP API + Lambda +
DynamoDB) deployed via Terraform to `eu-west-2`, with the frontend hosted on
Vercel.

## Goals & non-goals

**Goals**
- Manage TODOs from a UI or by email.
- Predefined coloured labels, managed in the UI.
- Filter by label and done state.
- Cheap (≈ £0.50–£1/month, dominated by Route 53).
- Production-shape architecture (a real testbed for the Haven marketplace).

**Non-goals**
- Multi-user, multi-tenancy, sign-up flow.
- Mobile app.
- Reminders / push notifications.
- Sub-tasks, recurring tasks, attachments.
- Complex search (full-text, fuzzy).

## Users & auth

Single user (Paul). No sign-up.

- **Frontend → backend**: a single shared API key, stored as a Vercel server
  env var, sent in `x-api-key` and validated by API Gateway. The browser never
  sees the key — Next.js server actions / route handlers act as a BFF.
- **Email**: only emails from an allow-listed `From` address with a passing
  DKIM signature are accepted. All other mail is dropped silently (no bounce,
  no reply).

## High-level architecture

```
                          ┌────────────────────────┐
   You ─── HTTPS ────▶    │  Next.js (Vercel)      │
                          │  - UI                  │
                          │  - server actions /    │
                          │    BFF route handlers  │
                          └──────────┬─────────────┘
                                     │ HTTPS, x-api-key header
                                     ▼
                          ┌────────────────────────┐
                          │ API Gateway (HTTP API)  │
                          │ eu-west-2               │
                          └──────────┬─────────────┘
                                     │
                                     ▼
                          ┌────────────────────────┐
                          │ Lambda: api             │
                          │  TS, tiny router        │
                          │  routes:                │
                          │   GET/POST/PATCH/DELETE │
                          │   /todos, /labels       │
                          └──────────┬─────────────┘
                                     │ AWS SDK
                                     ▼
                          ┌────────────────────────┐
                          │ DynamoDB: Todos, Labels │
                          └────────────────────────┘

   you@yourdomain ──MX──▶ SES Inbound (eu-west-2)
                          │
                          ├── store raw email ──▶ S3 bucket (lifecycle: 30d)
                          │
                          └── trigger ─────────▶ Lambda: emailIngest
                                                   │ verifies sender + DKIM
                                                   │ parses subject/body
                                                   ▼
                                                 DynamoDB: Todos
```

## Data model

DynamoDB on-demand, two tables.

### `todos`

| Attribute   | Type             | Notes                                   |
|-------------|------------------|-----------------------------------------|
| `id` (PK)   | String           | ULID — sortable by creation time        |
| `title`     | String           | required                                |
| `notes`     | String           | optional, capped at ~32 KB              |
| `labels`    | String Set       | label IDs                               |
| `dueDate`   | String (ISO date)| optional, date-only                     |
| `done`      | Boolean          | default `false`                         |
| `createdAt` | String (ISO 8601)|                                         |
| `updatedAt` | String (ISO 8601)|                                         |
| `source`    | String           | `"manual"` or `"email"`                 |

GSI `byStatus` on `done` (string `"open"`/`"done"`, derived from the boolean
when writing) as partition key + `createdAt` as sort key, so "open todos,
newest first" is a single Query. Filtering by label is done client-side after
fetch.

### `labels`

| Attribute   | Type   | Notes                                    |
|-------------|--------|------------------------------------------|
| `id` (PK)   | String | ULID                                     |
| `name`      | String | unique (enforced in app)                 |
| `colour`    | String | hex like `#3366ff`                       |
| `createdAt` | String |                                          |

No `userId` — single-tenant.

DynamoDB point-in-time recovery is enabled on both tables.

## Components

Three deployable units in a single repo, plus shared packages and infra.

### `apps/web` — Next.js on Vercel

- UI: list view, filter chips per label, create/edit form, label settings page.
- Server actions / route handlers form a thin BFF — they hold the API key in a
  Vercel server env var and forward to API Gateway. The browser never sees the
  key.
- No business logic — the BFF only forwards and shapes responses.

### `services/api` — API Lambda

- HTTP routes:
  - `GET /todos` (optional `?done=false&label=<id>`)
  - `POST /todos`
  - `PATCH /todos/:id`
  - `DELETE /todos/:id`
  - `GET /labels`, `POST /labels`, `PATCH /labels/:id`, `DELETE /labels/:id`
- API Gateway authoriser checks `x-api-key`. The Lambda assumes the request is
  authenticated.
- Validation with `zod`. Domain layer (pure functions) is separated from the
  DynamoDB adapter so it can be tested without AWS.

### `services/email-ingest` — SES Lambda

- Triggered by SES with the S3 object key of the raw email.
- Loads the raw MIME from S3 and parses with `mailparser`.
- Verifies: DKIM passed, From address is on the allow-list (env var),
  Return-Path matches.
- Maps subject → title, plain-text body → notes, no labels, `source: "email"`.
- Writes to the same `todos` table via the same domain layer used by `api`.

### `packages/domain` — shared TypeScript package

- `Todo`, `Label` types (zod schemas).
- `createTodo`, `listTodos`, `updateTodo`, `deleteTodo` etc. as pure functions
  over an injected repository interface.
- Both Lambdas depend on this; tests exercise it through an in-memory
  implementation of the repository.

### `infra` — Terraform

- Modules: `dynamodb`, `lambda-api`, `lambda-email-ingest`, `ses-inbound`,
  `route53`, `s3-email-bucket`, `api-gateway`, `email-ingest-dlq` (SQS).
- Single root stack — no multi-environment for now.
- State stored in S3 with DynamoDB lock table (the usual Terraform pattern).

## Data flow

### Manual create (UI)

1. Browser → Next.js server action (`POST /todos` on the BFF).
2. BFF attaches `x-api-key`, calls API Gateway.
3. API Lambda: zod-validates → calls `createTodo` in the domain layer →
   DynamoDB `PutItem` → returns the created todo.
4. BFF returns to client; UI optimistically updates and revalidates.

**Errors**

- Validation failure → `400` with the zod issue list. UI surfaces the field
  error.
- DynamoDB throttle / transient failure → API Gateway retries are off (it's a
  write); Lambda returns `503`, BFF shows a toast and the optimistic write
  rolls back.
- Bad / missing API key → API Gateway rejects with `401` before the Lambda
  runs.

### Email ingest

1. Email arrives at `todo@<domain>` → SES.
2. SES rule set: verify DKIM, store raw MIME in S3, then invoke `email-ingest`
   Lambda.
3. Lambda fetches the object, parses MIME, runs the allow-list + DKIM check,
   calls `createTodo`.
4. **Success**: write a small ingest-log line at INFO with the SES message-id
   and the new todo id.
5. **Rejection** (sender not on allow-list, DKIM fail): WARN log with reason,
   drop silently — no bounce, no reply.
6. **Parse / store error**: ERROR log via `handleException`-shape (per the
   global checkout logging guidelines), then **rethrow** so Lambda goes to its
   DLQ (an SQS queue) for later inspection.

**Retention**

- S3 bucket lifecycle: raw emails deleted after 30 days.
- DLQ messages kept 14 days.

## Logging

Per the global Haven logging guidelines:

- Service runs at INFO. WARN and ERROR are surfaced for ops attention.
- Every log line carries `correlationId` (API Gateway request id, or SES
  `messageId` for ingest), `source` (`api` or `email-ingest`), function name,
  and any business id (`todoId`).
- No email addresses, no message bodies, no API key — even masked.
- Caught errors are normalised through `handleException` from
  `@havenengineering/module-haven-http-client` and the decomposed fields are
  logged, not the raw error.

## Testing

Per `.claude/rules/haven-testing.md`:

- **Domain layer** (`packages/domain`) — Vitest unit tests over the pure
  functions. The repository interface is exercised through a small in-memory
  implementation in `packages/domain/test-support/` (real code behind the same
  interface, not a mock).
- **API Lambda** — Vitest tests run the handler in-process. DynamoDB calls are
  intercepted with `aws-sdk-client-mock`. Real validation, real routing, real
  domain logic.
- **Email-ingest Lambda** — fixture-driven tests using real `.eml` files in
  `services/email-ingest/test/fixtures/`. S3 fetch is intercepted with
  `aws-sdk-client-mock`. Cases: valid/allowed sender, unknown sender (dropped
  + WARN), DKIM fail (dropped + WARN), malformed MIME (ERROR + rethrow path).
- **Frontend** — Playwright against `next dev`. Outbound calls from the BFF to
  API Gateway are intercepted with `nock`. Two flows: create-and-complete a
  TODO, filter by label.
- **Infra** — `terraform validate` + `terraform plan` in CI. No live apply.
- **No Docker** — tests run on a clean machine with only Node + the project
  toolchain.

## CI / deploy

- GitHub Actions: `lint → unit → integration → playwright → terraform plan`.
- Deploy is manual `terraform apply` from a workstation. No deploy pipeline
  yet — single-user project, not worth the complexity.
- Vercel deploys via its standard GitHub integration on push to `main`.

## Cost (rough)

For realistic personal use (handful of TODOs / day, < 100 emails / month):

| Item                      | Estimate          |
|---------------------------|-------------------|
| API Gateway HTTP API      | ≈ £0              |
| Lambda invocations        | ≈ £0              |
| DynamoDB on-demand        | ≈ £0              |
| S3 (raw emails, 30d ttl)  | ≈ £0              |
| SES inbound               | first 1k free, then $0.10 per 1k |
| Route 53 hosted zone      | $0.50 / month     |
| **Total**                 | **≈ £0.50–£1 / month** |

## Out of scope (explicitly)

- Multi-user / sharing / permissions.
- Mobile push notifications, reminders, recurring tasks.
- Full-text search.
- Migrating between regions (London is the chosen home).
- Bouncing or replying to rejected emails.
