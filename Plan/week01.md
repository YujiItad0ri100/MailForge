# Week 1: Foundation and authentication

**Exit check:** From a clean clone a user registers, gets an address, logs in and logs out.

## Day 1: Tools and repository
- **Build:** Install Node.js LTS, pnpm, Docker, Git. Create a pnpm workspace: `apps/{web,api,smtp-inbound,outbox-relay,worker}`, `packages/{db,core}`, `chaos/`, `sim/`, `model/`, `load/`, `deploy/`, `docs/{adr,reports,runbooks}`.
- **How:** Add `tsconfig.base.json` with `strict`, ESLint, Prettier, Vitest and root scripts `lint`, `typecheck`, `test`, `migrate`.
- **Test:** A trivial test runs in every package.
- **Done when:** `pnpm install && pnpm lint && pnpm test` passes.

## Day 2: Infrastructure and API skeleton
- **Build:** Start Compose. Create the NestJS API with `/health/live` and `/health/ready`.
- **How:** Validate environment variables with zod and exit on missing values. In `packages/core` define a `Clock` and an `IdGenerator` interface; use them instead of `new Date()` and random UUIDs.
- **Test:** Stop PostgreSQL: ready returns 503, live 200.
- **Done when:** Both health checks behave as described.

## Day 3: Database and migrations
- **Build:** `users(id, password_hash, created_at)`, `mailboxes(id, user_id UNIQUE, address UNIQUE, created_at)`, `sessions(token_hash PK, user_id, expires_at)`.
- **How:** Plain `pg` with `node-pg-migrate`. Pass timestamps from the `Clock` as query parameters; no `now()` in application queries. This makes week 6 possible.
- **Test:** Testcontainers: up, down, up; duplicate address rejected.
- **Done when:** Migration tests pass.

## Day 4: Registration
- **Build:** `POST /auth/register {username,password}` creates `username@mailforge.local`.
- **How:** Lowercase and validate the username, reserve `admin`, `postmaster`, `abuse`, hash with argon2id, insert user and mailbox in one transaction.
- **Test:** 201, 409 on duplicate, 400 on weak input, two simultaneous requests give one account.
- **Done when:** Hash is never returned or logged.

## Day 5: Sessions
- **Build:** Login, logout, `GET /auth/me`, auth guard.
- **How:** Random 32-byte token, SHA-256 in the database, `HttpOnly` `SameSite=Lax` cookie (`Secure` in production). Check `Origin` on writes. Rate limit by IP and username.
- **Test:** Same 401 for wrong password and unknown user; expired session fails; repeated bad logins get 429.
- **Done when:** All auth tests pass.

## Day 6: Web client
- **Build:** Next.js pages: register, login, home with address and logout.
- **How:** Proxy `/api/*` through a Next rewrite so cookies are same-origin. Show field errors.
- **Test:** One Playwright test of the whole flow.
- **Done when:** The flow works in a browser.

## Day 7: CI and clean clone
- **Build:** GitHub Actions: install, lint, typecheck, test.
- **How:** Write a quickstart in README and `docs/adr/0001-stack.md`.
- **Test:** Clone into an empty folder and follow only the README.
- **Done when:** CI is green.
