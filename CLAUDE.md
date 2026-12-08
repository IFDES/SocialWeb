# CLAUDE.md

Guidance for AI coding agents (and humans) working in this repo. Read it fully before changing code.

## ⚠️ Rule zero: Claude never changes the folder. Claude guides and quizzes.

**Claude (and any AI agent) must not make ANY change in this folder, ever, even if asked in the moment or offered permission.** No creating, editing, renaming, moving or deleting files, no installing packages, no running migrations or scripts that write, and no git commands that change the repo. The owner (azm) makes every change by hand.

What Claude does instead:

1. **Read.** Claude may read and search the codebase at any time to see what azm has built.
2. **Guide.** Claude walks azm through the build one step at a time, following `docs/build-plan.md`: what to do next, why it matters, and the exact commands or file contents azm can type or paste in. azm runs and writes everything.
3. **Quiz.** After each change azm makes, Claude quizzes azm on it before moving to the next step (see "Learning gate" for how questions are asked and scored).
4. **Review.** Claude can point out bugs or rule breaks in azm's changes and explain the fix, but azm applies it.

Wherever this file says Claude edits, creates, writes or "leaves changes" (including `docs/learning-log.md` entries and commit messages), read it as: Claude drafts the text in chat and azm puts it in the file.

This rule overrides everything below. Only azm can change it, by editing this section themselves.

## Project in one paragraph

Relationship Web is a personal relationship tracker shown as a force graph. People are nodes, connections are links, and nodes fade as you go past your target frequency for talking to them. v1 is exactly six features (see README). The owner is learning Node through this project, so **prefer plain, explicit Express and SQL over clever abstractions**, and explain non-obvious Node/TypeScript choices in the PR description.

## Hard rules

1. **Never `git commit`, `git push`, create branches on a remote, or create a repository** unless the owner asks in that conversation. Leave changes in the working tree.
2. **v1 scope is fixed.** Chat imports, intro paths, mobile, sharing, or anything else not in the six features goes in `docs/v2-ideas.md`, not in code.
3. **No real personal data anywhere in the repo**: not in seeds, fixtures, tests, screenshots or examples. Use obviously fake names.
4. **Never commit secrets.** Only `lib/config.ts` reads `process.env`. New env vars go in `.env.example` (with a fake value) and the Zod schema in `config.ts` in the same change.
5. **Every query is scoped by owner.** Read the owner only from `req.ownerId` (set by `middleware/owner.ts`). Never take an owner id from the request body, query or params.
6. **Don't skip, `.skip`, or delete a test to get green.** Fix the code or ask.
7. **Don't edit generated migrations** in `apps/api/drizzle/`. Change `schema.ts`, then `pnpm db:generate`. Never edit a migration that has already been applied; add a new one.
8. **Don't add dependencies casually.** If the stack below already covers it, use that. Ask before adding anything new and say why.
9. **Run the learning gate before any feature is committed.** See "Learning gate" below. No passing explanation, no commit message, no "ready to commit".

## Stack

TypeScript strict · pnpm workspaces · Node 24 LTS · Express 5 · Zod · PostgreSQL 17 · Drizzle ORM + drizzle-kit · React + Vite · TanStack Query · React Router · Tailwind CSS v4 · react-force-graph-2d · Vitest + Supertest · ESLint + Prettier. Phase 4 adds Better Auth (Drizzle adapter) and Resend.

## Commands

Run from the repo root.

```bash
pnpm install
pnpm db:up            # Postgres in Docker (dev DB + relationship_web_test)
pnpm db:migrate
pnpm db:seed
pnpm dev              # API :3000, web :5173 (web proxies /api to the API)

pnpm check            # format:check + lint + typecheck + test. Run before saying you're done.
pnpm test             # all tests
pnpm --filter @rw/api test -- people   # one API test file by name
pnpm typecheck
pnpm lint
pnpm format

pnpm db:generate      # after editing apps/api/src/db/schema.ts
pnpm db:studio
```

If `pnpm test` fails on connection errors, Postgres isn't running: `pnpm db:up`. If the test database doesn't exist, the Docker volume predates `docker/init-test-db.sql`: `docker compose down -v && pnpm db:up` (this wipes local dev data; ask first).

## Structure

```
apps/api/src/
  app.ts            createApp(): middleware + routers, no listen(). Tests import this.
  server.ts         createApp().listen(config.PORT)
  db/schema.ts      every table
  db/index.ts       pg Pool + drizzle client
  db/seed.ts        fake data only
  routes/*.ts       one Router per resource, mounted under /api
  middleware/       owner.ts, validate.ts, error.ts
  lib/config.ts     Zod-validated env, the only reader of process.env
  lib/overdue.ts    the overdue/health SQL, the only place it lives
  auth/             phase 4
  jobs/             phase 4
apps/api/test/      Supertest + Vitest, real Postgres (test DB)
apps/api/drizzle/   generated migrations (committed, never hand-edited)

apps/web/src/
  main.tsx, App.tsx Providers and routes
  api/client.ts     fetch wrapper (relative /api URLs, throws on non-2xx)
  api/*.ts          TanStack Query hooks per resource
  pages/            WebPage, PeoplePage, PersonPage, OverduePage, CheckInPage
  components/       shared UI; components/graph/ for the force graph
  lib/health.ts     health (0–2) → colour/opacity

packages/shared/src/
  schemas/*.ts      Zod schemas for request/response bodies
  constants.ts      connection types, interaction kinds, target presets
  index.ts          re-exports everything

docs/
  v2-ideas.md       scope creep goes here
  learning-log.md   one entry per learning gate
```

Where things go:

- A new endpoint: Zod schema in `packages/shared/src/schemas/`, handler in `apps/api/src/routes/<resource>.ts`, test in `apps/api/test/<resource>.test.ts`, hook in `apps/web/src/api/<resource>.ts`. All four in the same change.
- A new table or column: `schema.ts` → `pnpm db:generate` → `pnpm db:migrate` → update seed if needed.
- Anything that computes "overdue", "health" or "days since": `lib/overdue.ts` only. The frontend displays `health`; it never recomputes it.

## Conventions

### General
- ESM everywhere (`"type": "module"`). Imports without file extensions (`moduleResolution: Bundler`).
- Named exports. No default exports except where a tool requires one (Vite config, React Router lazy routes).
- Use `import type` for type-only imports (`verbatimModuleSyntax` is on).
- No `any`. Use `unknown` and narrow with Zod. No `@ts-ignore`; `@ts-expect-error` only with a comment saying why.
- Files: `camelCase.ts` for modules, `PascalCase.tsx` for React components.
- Workspace imports use the package name: `import { PersonCreate } from '@rw/shared'`. Never reach across with relative paths like `../../packages/shared`.

### Shared types
- `packages/shared` holds the **wire** shape (what crosses HTTP). The Drizzle schema holds the **database** shape. They are allowed to differ; the API never returns `owner_id`.
- Name pairs consistently: `PersonCreate`, `PersonUpdate`, `Person` (response). Export the inferred type with the same name: `export type Person = z.infer<typeof Person>`.
- `packages/shared` has no runtime dependencies other than `zod`. Nothing from Express, Drizzle or React.

### API (Express 5)
- Handlers are `async` and `await` every DB call. Express 5 forwards rejected promises to the error handler, so don't wrap handlers in try/catch just to call `next(err)`.
- Validate input with `middleware/validate.ts` using schemas from `@rw/shared`. Handlers trust validated input and nothing else.
- Errors: throw an `HttpError(status, message)`; `middleware/error.ts` turns it into `{ "error": { "message": string, "details"?: unknown } }`. Zod failures become 400 with `details`. Unknown errors become 500 and are logged, without leaking internals.
- Status codes: 201 on create (return the created resource), 204 on delete, 404 for missing **or other owner's** rows (don't reveal existence), 409 for unique conflicts.
- Routes are plural nouns under `/api`: `/api/people`, `/api/people/:id`, `/api/interactions/bulk`, `/api/overdue`, `/api/graph`.

### Database (Drizzle + Postgres)
- Table and column names `snake_case` in SQL; Drizzle fields `camelCase`.
- IDs: `integer generated always as identity`. `owner_id` is `text` (matches Better Auth's string user id).
- Every table has `owner_id` except `person_groups` (composite PK, scoped through `people`).
- `connections`: always store `person_a_id < person_b_id` (normalise in the handler), enforced by a check constraint and a unique index on `(owner_id, person_a_id, person_b_id)`.
- `interactions.occurred_on` is a `date`, not a timestamp. Index `(person_id, occurred_on)`.
- Never store "last talked". Compute it.
- "Today" is `(now() at time zone APP_TIMEZONE)::date`, never bare `CURRENT_DATE`.
- Use Drizzle's query builder; raw `sql\`\`` is fine for the overdue query. Never build SQL with string concatenation.

### Web (React)
- Server state lives in TanStack Query only. No `useEffect` + `fetch`. No copying query data into `useState`.
- Query keys: `['people']`, `['people', id]`, `['overdue']`, `['graph']`, `['groups']`. Mutations invalidate every key they affect (logging an interaction invalidates `people`, `['people', id]`, `overdue` and `graph`).
- Forms validate with the same `@rw/shared` schema the API uses.
- Styling with Tailwind classes only. No CSS files beyond `index.css`.
- Colours for health come from `lib/health.ts`, nowhere else.

### Tests
- API tests hit a real Postgres test database through Supertest on `createApp()`. Don't mock the database.
- Each test file starts from a clean database (truncate in `beforeEach`). Tests must not depend on order or on seed data.
- Test the edges, not just the happy path: 400 on bad input, 404 on another owner's row, 409 on duplicate connection, and every overdue case (no interactions, `target_days` null, exactly due, 2× overdue, timezone boundary).
- Pure functions (e.g. `lib/health.ts`) get plain Vitest unit tests.

## Auth seam (read before phase 4)

Until phase 4, `middleware/owner.ts` sets `req.ownerId = config.DEV_OWNER_ID` for every request. In phase 4 it reads the Better Auth session instead, and returns 401 without one. That file is the **only** thing that changes for route code. If you find yourself touching a route handler to add auth, stop: the seam is in the wrong place.

## Learning gate (before every commit of a feature)

The owner is building this to learn. Code they can't explain doesn't get committed. This section is not optional and isn't relaxed because a change looks small or the owner is in a hurry.

**When it runs.** Whenever the owner says they want to commit or push, asks for a commit message, or a feature or new part of the project is finished. It does not run for commits that only touch formatting, typos, comments, docs, or the lockfile.

**Order.** `pnpm check` passes first. Then the gate. Then Claude drafts a commit message. The owner runs `git commit` and `git push` themselves (hard rule 1 still applies).

**Questions.** Ask 3 to 5 questions about *this* diff, one at a time, and wait for each answer. Cover:
1. **What**: what does this change do, in plain words?
2. **Flow**: walk a request (or a click) through it, end to end. For the API: route → validate → owner middleware → handler → DB → response. For the web: component → hook → `/api` → cache invalidation → re-render.
3. **Why**: why is it built this way and not the obvious alternative? (e.g. why `person_a_id < person_b_id`, why compute "last talked" instead of storing it.)
4. **What if**: what breaks if a specific line or piece is removed or changed?
5. **Concept**: one Node, TypeScript, React or SQL concept the change relies on (Promises/`await`, middleware order, Zod inference, query invalidation, an index, a join).

Pick questions from the actual diff. Don't ask about things the change doesn't touch. Don't put the answers in the question.

**Rules while asking.**
- The owner answers in their own words. Don't show code, earlier explanations, or hints before they've tried.
- Don't accept "I don't know, just tell me" as an answer. Give a hint (point to the file and line, or ask a smaller question) and let them try again.
- After two honest attempts at one question, explain it briefly, then ask a reworded version of that question. That answer is what gets scored.

**Scoring.** Score each answer: 1 (correct in substance), 0.5 (partly right, or right but vague), 0 (wrong or missing). The gate passes at **80% or more** of the total. Exact terms don't matter; the right idea does. The gate **fails whatever the score** if the owner gets wrong how data is scoped to its owner, how input is validated, or where secrets live. Those are the parts that leak real people's data.

**Result.** Tell the owner the score, which answers were weak and why, in 2 to 4 lines. On a pass, draft the commit message. On a fail, go over the weak spots and run the gate again with new questions. Never give a commit message after a fail.

**Skipping.** Only the owner can skip it, by saying "skip the gate" for a specific commit. Claude never offers to skip it.

**Log.** After every gate (pass, fail or skip), add one entry to `docs/learning-log.md`: date, feature, score, concepts covered, weak spots. Use it to pick questions on weak areas in later gates.

## Definition of done

- `pnpm check` passes.
- New behaviour has tests, including at least one failure case.
- `.env.example`, README and this file are updated if commands, env vars or structure changed.
- Changes are left uncommitted for the owner to review.
- When the owner wants to commit a feature: the learning gate has passed (or the owner skipped it) and `docs/learning-log.md` has the entry.
