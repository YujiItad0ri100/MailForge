# Week 1 — Setup and Auth

**Goal:** Go from an empty repo to a reproducible local environment where a new user can register and log in from a clean clone.

**Time budget:** ~20 hours, solo (about 3 hours/day across 6–7 days).

## Exit Criteria

- [ ] `docker compose up -d` starts PostgreSQL, RabbitMQ, and Mailpit cleanly.
- [ ] Database migrations run cleanly from scratch and create the `users` table.
- [ ] `POST /auth/register` creates a user with an Argon2 password hash and rejects duplicate emails.
- [ ] `POST /auth/login` verifies credentials and returns a session/token.
- [ ] `GET /auth/me` (or a protected health/profile route) confirms authentication works.
- [ ] A fresh clone follows the README commands and passes all Week 1 tests.

> **Intentionally out of scope:** Kubernetes, IMAP, OpenSearch, attachments (MinIO), and Redis. Also skip external SMTP until Week 3. Keep Week 1 focused on the foundation and authentication.

---

## Daily Workflow

Repeat this loop for every task:

1. Pick one task and write its expected behaviour in two lines.
2. Write a failing test.
3. Write the minimal code to pass it.
4. Break it on purpose (bad input, duplicate email, stopped DB, etc.).
5. Commit, and note any trade-off or decision in `docs/adr/`.

---

## Day-by-Day Plan

### Day 1 — Environment, Repository Structure and Tooling (~3 hours)

**Tasks:**

- [ ] Verify prerequisites: Node.js LTS, npm/pnpm, Docker and Docker Compose, Git.
- [ ] Initialize the monorepo workspace (pnpm workspaces or npm workspaces) with a TypeScript base config (`tsconfig.base.json`).
- [ ] Create the folder structure:

```text
apps/
  web/            # Next.js client (placeholder in Week 1; optional basic login UI on Day 6)
  api/            # NestJS API
  smtp-inbound/   # placeholder for Week 3
  outbox-relay/   # placeholder for Week 4
  worker/         # placeholder for Week 4
packages/
  db/             # migrations, DB client, queries
  core/           # shared types, state machine (later)
chaos/            # fault scripts (Week 5)
docs/adr/         # architecture decision records
```

- [ ] Add `.gitignore`, `.env.example`, and linting/formatting (ESLint + Prettier).
- [ ] Write `docs/adr/0001-week1-stack.md` noting why you chose PostgreSQL, RabbitMQ, Mailpit, NestJS, and Next.js, and what you're intentionally skipping.

**Done when:** `git status` is clean, the workspace installs without errors, and the folder structure is committed.

### Day 2 — Docker Compose and Local Infrastructure (~2.5 hours)

**Tasks:**

- [ ] Create `docker-compose.yml` with:
  - **PostgreSQL** (persistent volume and health check).
  - **RabbitMQ** (management UI enabled on port `15672` and health check).
  - **Mailpit** (SMTP on `1025`, web UI on `8025`).
- [ ] Add a `GET /health` endpoint in `apps/api` (scaffold the NestJS app if not done yet).
- [ ] Add environment variable validation (e.g. `zod` or NestJS `ConfigModule` + Joi) so the app fails fast if `DATABASE_URL` or auth secrets are missing.
- [ ] Wire a simple database connectivity check into `GET /health`.

**Done when:** `docker compose up -d` shows all services healthy, and `GET /health` returns `200 OK` with the database connected.

### Day 3 — Database Package and First Migration (~3 hours)

**Tasks:**

- [ ] Set up `packages/db` with a PostgreSQL driver (`pg` or Drizzle/Prisma — choose plain `pg` + SQL migrations if you want to learn without ORM abstraction).
- [ ] Add a migration runner (e.g. `node-pg-migrate` or a small SQL runner script) with `migrate:up` and `migrate:down` scripts.
- [ ] Write the first migration for `users`:

```sql
CREATE TABLE users (
  id uuid PRIMARY KEY,
  email text UNIQUE NOT NULL,
  password_hash text NOT NULL,
  created_at timestamptz NOT NULL DEFAULT now()
);
```

- [ ] Add a simple seed/test helper to clean tables between integration tests.
- [ ] Write a database integration test (using the Compose database or Testcontainers) verifying:
  - Migration applies cleanly on an empty database.
  - Duplicate `email` violates the `UNIQUE` constraint.

**Done when:** Running `migrate:up` twice is safe and the database test passes.

### Day 4 — Registration (`POST /auth/register`) (~3.5 hours)

**Tasks:**

- [ ] Install `argon2` for password hashing.
- [ ] Add request validation (email format, normalize to lowercase + trim, minimum password length).
- [ ] Implement `POST /auth/register`:
  1. Validate input (`400` on invalid email or weak password).
  2. Hash the password with Argon2.
  3. Insert the user with a generated UUID.
  4. Return `201` with `{ id, email }` — **never** return `password_hash`.
  5. Map PostgreSQL unique violation (`23505`) to `409 Conflict`.
- [ ] Write API tests:
  - Valid registration returns `201` and omits `password_hash`.
  - Duplicate email (including different casing, e.g. `Alice@test.com` vs `alice@test.com`) returns `409`.
  - Invalid email or short password returns `400`.
- [ ] Break it on purpose: confirm the password stored in PostgreSQL is an Argon2 hash, not plaintext.

**Done when:** All registration tests pass and `POST /auth/register` handles duplicates cleanly.

### Day 5 — Login, Session/Token and Protected Route (~3.5 hours)

**Tasks:**

- [ ] Implement `POST /auth/login`:
  1. Normalize the email and look up the user.
  2. Verify the password with `argon2.verify`.
  3. Return `401 Unauthorized` with a generic error message (do not reveal whether the email or password was wrong).
  4. Issue an auth credential (signed JWT in an `HttpOnly` cookie or an `Authorization: Bearer` token — choose one and record it in an ADR).
- [ ] Add an auth guard/middleware for protected routes.
- [ ] Implement `GET /auth/me` returning `{ id, email }` for the logged-in user (and `401` otherwise).
- [ ] Implement `POST /auth/logout` (clear the cookie if using cookies).
- [ ] Write API tests:
  - Correct credentials log in and allow access to `GET /auth/me`.
  - Wrong password or unknown email returns `401` with the same message.
  - Missing, invalid, or expired token returns `401` on `GET /auth/me`.

**Done when:** The full register → login → `GET /auth/me` → logout flow passes end-to-end in tests.

### Day 6 — Minimal Web Client Auth Flow and Clean-Clone Check (~3 hours)

**Tasks:**

- [ ] Scaffold `apps/web` with Next.js + TypeScript.
- [ ] Build two minimal pages:
  - `/register` — form calling `POST /auth/register`.
  - `/login` — form calling `POST /auth/login`, redirecting to `/`.
  - `/` — shows the logged-in user's email (via `GET /auth/me`) and a Logout button.
- [ ] Add a basic GitHub Actions CI workflow (`.github/workflows/ci.yml`) that runs lint, typecheck, and tests.
- [ ] Do a **clean-clone test**:
  1. Copy `.env.example` to `.env`.
  2. Run `docker compose up -d`.
  3. Run migrations.
  4. Run tests.
  5. Register and log in as a new user in the browser (or via `curl`).
- [ ] Update `README.md` (or add a short Quickstart section) with the exact commands that worked.

**Done when:** You can register and log in from a fresh clone using only the documented commands.

---

## Week 1 Deliverables Checklist

- [ ] Monorepo folder structure created (`apps/`, `packages/`, `chaos/`, `docs/adr/`).
- [ ] `docker-compose.yml` with PostgreSQL, RabbitMQ, and Mailpit.
- [ ] `.env.example` + startup environment validation.
- [ ] `packages/db` with migration runner and `users` table migration.
- [ ] `POST /auth/register` with Argon2 hashing and duplicate handling.
- [ ] `POST /auth/login`, `GET /auth/me`, and `POST /auth/logout`.
- [ ] Automated unit/API/database tests passing.
- [ ] Minimal Next.js `/register` and `/login` pages (optional but recommended).
- [ ] At least one ADR in `docs/adr/`.
- [ ] Verified from a clean clone.

## What Comes Next — Week 2 Preview

Once Week 1 is green, Week 2 is **Internal Mail**: add `messages`, `mailbox_entries`, and `deliveries` migrations; implement send/inbox/sent/drafts/trash with cursor pagination; and enforce idempotency so a repeated send request creates no duplicate copy.
