# Relationship Web

A personal relationship tracker drawn as a web. People are nodes, lines show how they know each other, and each node fades the longer you go without talking to that person past their target. The point is to see at a glance who you've lost touch with, and fix it.

> Status: **phase 0, setup.** Nothing is deployed. The database will hold personal notes about real people, so nothing goes online until auth works (phase 4).

## What v1 does

1. Add people with groups, closeness (1–5) and a target frequency (every 2 weeks, monthly, quarterly, whenever).
2. Connect people to each other with a type (friends, coworkers, siblings, classmates).
3. Log a conversation in one tap, plus a weekly bulk check-in.
4. Show the web: you in the centre, closer people nearer, overdue people faded or cold-coloured.
5. Show an overdue list, sorted by how far past target each person is.
6. Filter by group and click a person to focus on their neighbourhood.

Not in v1: chat imports, intro-path finding, mobile app, sharing. Ideas for those go in [`docs/v2-ideas.md`](docs/v2-ideas.md), not into code.

## Stack

TypeScript (strict) end to end, in a pnpm workspaces monorepo.

| Part | Tech |
|---|---|
| Frontend | React, Vite, TanStack Query, Tailwind CSS, React Router, react-force-graph-2d |
| API | Node 24 LTS, Express 5, Zod |
| Database | PostgreSQL 17, Drizzle ORM + drizzle-kit |
| Shared | Zod schemas and inferred types in `packages/shared` |
| Tests | Vitest, Supertest |
| Later | Better Auth (phase 4), Resend weekly email (phase 4) |

The API is a separate Express app on purpose, not Next.js: the project is also a way to learn Node directly.

## Repo layout

```
apps/
  api/        Express 5 + Drizzle  (@rw/api)
  web/        React + Vite         (@rw/web)
packages/
  shared/     Zod schemas + types  (@rw/shared)
docker/       Postgres init scripts
```

See [CLAUDE.md](CLAUDE.md) for the full tree and the conventions each folder follows.

## Getting started

### Prerequisites

- Node 24 LTS (`nvm use` or `fnm use` reads `.nvmrc`)
- pnpm 11 or newer (`npm install -g pnpm`)
- Docker Desktop

### First run

```bash
pnpm install
cp .env.example .env
pnpm db:up          # Postgres on localhost:5432 (dev + test databases)
pnpm db:migrate     # apply migrations
pnpm db:seed        # ~40 fake people in 4 groups
pnpm dev            # API on :3000, web on :5173
```

Open http://localhost:5173. The web app calls the API through Vite's `/api` proxy, so there is no CORS setup in development.

Check the API on its own:

```bash
curl localhost:3000/api/health
```

## Scripts

All run from the repo root.

| Command | What it does |
|---|---|
| `pnpm dev` | Start API (tsx watch) and web (Vite) together |
| `pnpm build` | Build every package |
| `pnpm test` | Run all tests (API tests use the `relationship_web_test` database) |
| `pnpm typecheck` | `tsc --noEmit` in every package |
| `pnpm lint` | ESLint |
| `pnpm format` | Prettier, write |
| `pnpm check` | Format check, lint, typecheck, test: run before every commit |
| `pnpm db:up` / `db:down` | Start / stop Postgres |
| `pnpm db:generate` | Generate a migration from `apps/api/src/db/schema.ts` |
| `pnpm db:migrate` | Apply migrations |
| `pnpm db:studio` | Open Drizzle Studio (the "Django admin" of this stack) |
| `pnpm db:seed` | Load fake seed data |

## How "overdue" works

"Last talked" is never stored. It's computed from the latest interaction, so it can't drift out of sync.

```
days_since = today - max(interactions.occurred_on)
overdue_by = days_since - target_days
health     = clamp(days_since / target_days, 0, 2)   -- 0 fresh, 1 due, 2 cold
```

- No interactions yet: counts as due.
- `target_days` null ("whenever"): never overdue.
- "today" is computed in `APP_TIMEZONE`, not UTC.

## Roadmap

| Phase | Weeks | Ships |
|---|---|---|
| 0 · Setup | 1 | Monorepo, Postgres in Docker, `/health`, both apps running |
| 1 · API core | 2–3 | Drizzle schema, CRUD for people, groups, connections, interactions, overdue, tests |
| 2 · Screens and logging | 4–5 | People list, person page, one-tap log, weekly check-in, overdue list |
| 3 · The web | 6–7 | Force graph, fade by overdue, group filters, focus mode. **v1 works locally** |
| 4 · Auth and reminders | 8–9 | Better Auth sign-in, weekly overdue email via Resend |
| 5 · Deploy and polish | 10 | Hosting, export, delete-all, demo GIF. **v1 live** |

## Privacy

This app stores notes about real people who didn't sign up for it.

- Seed and test data are fake. Real data never goes in the repo.
- Secrets live in `.env` locally and in the host's settings in production, never in Git.
- No deploy before auth. No public sharing in v1. Export and delete-all ship before launch.

## License

TBD.
