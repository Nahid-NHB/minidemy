# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Minidemy — "an awesome horse platform" — a course platform (courses, modules, lessons, quizzes, enrollments, purchases, teams/coupons) built with React Router v7 (SSR). This repo is the working project for the AI Hero cohort course on Claude Code; `pnpm reset`/`pnpm cherry-pick`/`pnpm pull` sync it against lesson checkpoints from an upstream repo and are not typical app scripts.

## Commands

```bash
pnpm dev                # start dev server at http://localhost:5173
pnpm build               # production build
pnpm start               # run the production build
pnpm typecheck           # react-router typegen + tsc (no emit)
pnpm test                # run all tests once (vitest)
pnpm test:watch          # vitest watch mode
pnpm db:migrate          # apply drizzle migrations to data.db
pnpm db:seed             # seed data.db via scripts/seed.ts
pnpm db:generate         # generate a new drizzle migration from schema.ts changes
```

Run a single test file: `pnpm vitest run app/services/courseService.test.ts`
Run tests matching a name: `pnpm vitest run -t "creates a course"`

No lint script is configured. Formatting is via Prettier (`.prettierrc`).

## Architecture

**Stack:** React Router v7 (SSR, file-based-ish routing declared in `app/routes.ts`), TypeScript, SQLite via `better-sqlite3` + Drizzle ORM, Tailwind CSS v4 + shadcn/ui (Radix), Vitest.

**Layered structure**, strictly in this direction — routes call services, services call the db, never the reverse:

- `app/db/schema.ts` — single source of truth for all tables (Drizzle `sqliteTable`) and shared enums (`UserRole`, `CourseStatus`, `LessonProgressStatus`, `QuestionType`, `TeamMemberRole`). Changing the schema requires `pnpm db:generate` to produce a new migration in `drizzle/`.
- `app/db/index.ts` — the single `db` export (better-sqlite3 + WAL + foreign keys on). Every service imports `db` from `~/db`.
- `app/services/*.ts` — all business logic and every query lives here, one file per domain concept (`courseService`, `enrollmentService`, `progressService`, `quizService`, `quizScoringService`, `purchaseService`, `couponService`, `teamService`, `lessonService`, `moduleService`, `categoryService`, `userService`, `videoTrackingService`). Functions take **positional parameters**, not options objects — follow this convention for new service functions. Routes should not construct Drizzle queries directly; add/extend a service function instead.
- `app/routes/*.tsx` / `*.ts` — one file per route, wired up explicitly in `app/routes.ts` (not filesystem-convention routing). Route modules export `loader`/`action` (calling services, never `db` directly), a default component, and often `meta`, `HydrateFallback`, and `ErrorBoundary`. Dot-separated filenames encode nesting (e.g. `courses.$slug.lessons.$lessonId.tsx`); `$param` denotes a dynamic segment.
- `app/components/` — shared UI; `app/components/ui/` is the shadcn/ui primitives layer (button, card, input, tabs, etc.) — extend via `components.json`/shadcn CLI conventions rather than hand-rolling new primitives.
- `app/lib/` — cross-cutting helpers: `session.ts` (cookie-session auth: `getCurrentUserId`, `setCurrentUserId`, plus a dev-only country override for testing PPP pricing), `country.server.ts` / `ppp.ts` (purchasing-power-parity pricing tiers by country), `markdown.server.ts`, `validation.ts`, `utils.ts` (incl. `cn` for class merging).

**Auth model:** there is no real login system — `session.ts` stores a `userId` in a signed cookie session, and `DevUI` (`app/components/dev-ui.tsx`, mounted globally) lets you switch between seeded users of different roles (`student`/`instructor`/`admin`) via `POST /api/switch-user`. Role-gating in routes/services is done by checking the current user's `role` from `userService`, not by a middleware/guard layer.

**Testing:** service-layer tests (`*.test.ts` beside each service) use `app/test/setup.ts`'s `createTestDb()` — an in-memory SQLite db built by running the real Drizzle migrations (so test and prod schema can't drift) — plus `seedBaseData()` for common fixtures. Tests `vi.mock("~/db")` to redirect the service's `db` import at the top of the file, before importing the service functions under test. Follow this pattern for any new service test.

**PPP pricing:** `app/lib/ppp.ts` / `country.server.ts` compute per-country discount tiers; `courses.pppEnabled` toggles it per course, and `purchases.country` records what was applied. The DevUI country override exists specifically to exercise these tiers without geo-IP.

**Quizzes:** structured as `quizzes` → `quizQuestions` → `quizOptions`, with attempts recorded in `quizAttempts` → `quizAnswers`; scoring logic lives in `quizScoringService.ts` separate from `quizService.ts` (CRUD/authoring).

**Teams/coupons:** `teams`/`teamMembers` group users; `coupons` are tied to a `team`, a `course`, and the `purchase` that funded them, and get redeemed by a user (`redeemedByUserId`/`redeemedAt`) via `routes/redeem.$code.tsx`.

**Path alias:** `~/*` maps to `app/*` (see `tsconfig.json`, applied via `vite-tsconfig-paths` in both `vite.config.ts` and `vitest.config.ts`).

## Project-local skills

- `.claude/skills/better-sqlite3-rebuild` — if you hit a `better-sqlite3` native module / `NODE_MODULE_VERSION` mismatch, run `pnpm rebuild` proactively without asking.
- `.claude/skills/pnpm-not-found` — if `pnpm` isn't found, run `corepack enable` proactively without asking.
