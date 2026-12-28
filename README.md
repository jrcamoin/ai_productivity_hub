# Orbit — AI Productivity Hub

A polished SaaS foundation for one workspace that brings together email, calendar,
notes, tasks, documents, meeting summaries, search, AI chat, and billing.

## Stack

- Next.js App Router + TypeScript
- Prisma with SQLite for local development and PostgreSQL for production
- Auth.js with Google OAuth
- OpenAI Responses API
- Stripe subscriptions
- Provider-ready Gmail, Calendar, file storage, and vector search boundaries

## Run locally

Use Node.js 22, the version used by CI. From a fresh checkout, run:

```bash
npm ci
cp .env.example .env
```

Replace the placeholder `AUTH_SECRET` in `.env` with the output of
`openssl rand -base64 32`. Keep the sample SQLite database URL for local development.

```bash
npm run db:generate
npm run db:push
npm run dev
```

Open [the local dashboard](http://localhost:3000) after the server starts.
SQLite is initialized at `prisma/dev.db`. The sample environment enables the
local demo workspace, so you can try tasks and notes before configuring external
providers. Features that use Google, OpenAI, or Stripe require their respective
credentials.

To check the local setup, open [the health endpoint](http://localhost:3000/api/health)
and confirm that `services.database` is `true`. Provider flags can remain `false`
when those services are intentionally unconfigured.

## Implemented workflows

- Workspace-scoped task and note CRUD
- PDF, DOCX, TXT, and Markdown uploads (10 MB limit)
- Text extraction, chunking, embeddings, and citation-aware document chat
- Unified search across tasks, notes, documents, and meetings
- Meeting transcript summaries and automatic action-item tasks
- Auth.js Google login with offline Gmail and Calendar scopes
- Gmail and Calendar sync boundary
- Stripe subscription checkout and signed webhook handling
- Responsive dashboard, searchable command bar, uploads, and AI drawer
- Security headers, input validation, ownership filters, and health checks

## Provider setup

### Google

Create a Google OAuth web application. Add this redirect URI:

```text
http://localhost:3000/api/auth/callback/google
```

Set `AUTH_GOOGLE_ID` and `AUTH_GOOGLE_SECRET`. For production, enable the Gmail
and Calendar APIs, configure the OAuth consent screen, and replace the origin.

### OpenAI

Set `OPENAI_API_KEY`. `OPENAI_MODEL` and `OPENAI_EMBEDDING_MODEL` remain
configurable. Existing files uploaded without a key should be re-uploaded to
generate embeddings.

### Stripe

Create a recurring price and set `NEXT_PUBLIC_STRIPE_PRICE_PRO`. Forward local
events with the Stripe CLI:

```bash
stripe listen --forward-to localhost:3000/api/billing/webhook
```

Set the returned `STRIPE_WEBHOOK_SECRET` and your `STRIPE_SECRET_KEY`.

### Production storage and database

Local files are stored under `uploads/`; swap the storage implementation for R2
or S3 before serverless deployment. For production, use the generated PostgreSQL schema and follow
[the deployment guide](docs/DEPLOYMENT.md) to apply the database setup, including
`pgvector`.

## API routes

| Route | Purpose |
| --- | --- |
| `/api/tasks`, `/api/tasks/:id` | Task CRUD |
| `/api/notes`, `/api/notes/:id` | Note CRUD |
| `/api/files` | Upload, extract, chunk, and embed files |
| `/api/search?q=` | Unified workspace search |
| `/api/chat` | Retrieval-assisted AI chat |
| `/api/meetings` | Summaries and task extraction |
| `/api/integrations/google/sync` | Gmail/Calendar sync |
| `/api/billing/checkout` | Stripe subscription checkout |
| `/api/billing/portal` | Stripe customer billing portal |
| `/api/billing/webhook` | Verified Stripe subscription events |
| `/api/health` | Environment readiness |
| `/api/account/export` | Download signed-in account data |
| `/api/account` | Delete the signed-in account |

## Product architecture

The app is organized around a unified `Workspace`. Notes, tasks, files, calendar
events, messages, meetings, and AI conversations all belong to it. This keeps
authorization and search filters simple and makes team workspaces possible later.

Server-side integration boundaries live in `src/lib`. UI features live in
`src/components`, and API routes are under `src/app/api`.

## Recommended production services

- Postgres: Neon, Supabase, or Railway
- File storage: Cloudflare R2 or AWS S3
- Search: Postgres full-text + pgvector initially
- Async jobs: Inngest or Trigger.dev
- Email/calendar: Google OAuth with offline access
- Hosting: Vercel

## Production readiness

The repository includes a generated PostgreSQL schema workflow, S3-compatible
storage, an authenticated document worker, Upstash-backed distributed rate
limits, JSON error logs, database-aware health checks, replay-safe Stripe
webhooks, browser smoke tests, and account storage cleanup.

External launch work remains: provision the managed services, configure provider
credentials and Stripe products, complete Google OAuth verification, connect the
durable job delivery endpoint, and execute the release gate in
`docs/DEPLOYMENT.md`.
