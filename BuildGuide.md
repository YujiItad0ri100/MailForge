# MailForge Build Guide

A crash-tested email delivery engine. Plan: 8 weeks, solo, about 20 hours a week.

## 1. Goal and guarantees

Build a small email service and prove how it behaves when parts of it fail.

| Guarantee | Meaning |
|---|---|
| No lost mail | Once the API or SMTP server accepts a message, it is stored and ends up delivered, bounced, dead-lettered or still queued |
| No internal duplicates | Retries never create a second copy in a MailForge mailbox |
| Honest external delivery | External mail is **at-least-once**. A crash at the wrong moment can cause a duplicate |

These assume the database disk survives. Disk loss needs backups or replication, which are out of scope.

## 2. Stack

| Part | Choice |
|---|---|
| Web | Next.js, TypeScript |
| API and workers | NestJS, TypeScript |
| Database | PostgreSQL (also used for search at first) |
| Queue | RabbitMQ |
| SMTP | `smtp-server` (inbound), `nodemailer` (outbound), `mailparser` |
| Test mail sink | Mailpit |
| Network faults | Toxiproxy |
| Tests | Vitest or Jest, Testcontainers, k6 |
| Tracing | OpenTelemetry, Jaeger |

Skip for now: Kubernetes, IMAP, OpenSearch, attachments, Redis. Add one only when you have a reason you can explain.

## 3. Architecture

```mermaid
flowchart LR
  Web --> API
  SMTPIn[SMTP inbound] --> DB[(PostgreSQL)]
  API --> DB
  DB --> Relay[Outbox relay]
  Relay --> MQ[RabbitMQ]
  MQ --> Worker
  Worker --> DB
  Worker --> Remote[Remote SMTP]
```

The database is the source of truth. The queue only says "there is work to do".

## 4. Folder structure

```
mailforge/
  apps/
    web/
    api/
    smtp-inbound/
    outbox-relay/
    worker/
  packages/
    db/          # migrations, queries
    core/        # state machine, shared types
  chaos/         # fault scripts and checker
  docs/adr/      # decision records
  docker-compose.yml
```

## 5. Core schema

```sql
CREATE TABLE users (
  id uuid PRIMARY KEY,
  email text UNIQUE NOT NULL,
  password_hash text NOT NULL
);

CREATE TABLE messages (
  id uuid PRIMARY KEY,
  sender_user_id uuid REFERENCES users(id),
  idempotency_key text,
  message_id_header text NOT NULL,
  subject text,
  body_text text,
  created_at timestamptz NOT NULL DEFAULT now(),
  UNIQUE (sender_user_id, idempotency_key)
);

CREATE TABLE mailbox_entries (
  user_id uuid NOT NULL REFERENCES users(id),
  message_id uuid NOT NULL REFERENCES messages(id),
  folder text NOT NULL,
  is_read boolean NOT NULL DEFAULT false,
  -- one received copy and one sent copy at most
  is_sent_copy boolean NOT NULL,
  PRIMARY KEY (user_id, message_id, is_sent_copy)
);

CREATE TABLE deliveries (
  id uuid PRIMARY KEY,
  message_id uuid NOT NULL REFERENCES messages(id),
  recipient text NOT NULL,
  state text NOT NULL,       -- queued, sending, delivered, bounced, dead
  attempts int NOT NULL DEFAULT 0,
  next_attempt_at timestamptz,
  lease_owner text,
  lease_expires_at timestamptz,
  UNIQUE (message_id, recipient)
);

CREATE TABLE delivery_events (   -- the flight recorder
  id bigserial PRIMARY KEY,
  delivery_id uuid NOT NULL REFERENCES deliveries(id),
  type text NOT NULL,
  detail jsonb,
  at timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE outbox (
  id bigserial PRIMARY KEY,
  delivery_id uuid NOT NULL REFERENCES deliveries(id),
  published_at timestamptz
);
```

## 6. The four rules that matter

**Accepting mail**
1. In one transaction, insert the message, mailbox entries, deliveries and outbox rows.
2. Only after commit, return `202` (API) or `250` (SMTP).
3. If a client repeats an idempotency key, return the original message.

**Outbox relay**
1. Read unpublished rows with `FOR UPDATE SKIP LOCKED`.
2. Publish a persistent message to a durable queue, using publisher confirms.
3. Set `published_at` only after the confirm. A crash here causes a repeat publish, which is safe.

**Worker**
1. Claim the delivery with one `UPDATE`, only if it is due and `queued`, or its lease has expired.
2. Record an `attempt_started` event, then send. Reuse the same `Message-ID` on every retry.
3. Save the result only if you still own the lease.
4. Acknowledge the queue message after the database commit.

Keep the SMTP timeout shorter than the lease. A lease alone cannot stop a slow old worker from sending.

**Retries**
- `4xx` or network error: set `queued` with exponential backoff and jitter.
- `5xx`: set `bounced`.
- Too many attempts: set `dead` and keep it for manual replay.
- A scheduler creates new outbox rows for due retries and expired leases.
- If an attempt started but has no result, log it as `outcome_unknown`, then retry.

Internal recipients need no SMTP: create their inbox entry in the accept transaction and mark them `delivered`.

## 7. Weekly plan

| Week | What to do | How | Done when |
|---|---|---|---|
| 1 | Setup and auth | Compose, migrations, register, login, argon2 password hashing | A new user can log in from a clean clone |
| 2 | Internal mail | Send, inbox, sent, drafts, trash, cursor pagination | A sends to B, and a repeated request creates no copy |
| 3 | SMTP both ways | Inbound server, outbound to Mailpit, reject unknown recipients and relaying | Mail goes in and out over SMTP |
| 4 | Reliable delivery | Implement section 6, plus a dead-letter queue | Killing a worker loses nothing |
| 5 | Chaos lab | Fault scripts and checker (section 8) | 20 seeded runs pass |
| 6 | Flight recorder | Event timeline page, OpenTelemetry traces | You can explain any message's history |
| 7 | Scale and search | 3 workers, k6 load tests, Postgres full-text search with a GIN index | Throughput and P95 latency are written down |
| 8 | Present it | README, diagrams, demo video, limitations | A stranger can run the demo |

Do external delivery (MX lookup, TLS, SPF, DKIM, DMARC) only after week 8, or through a relay provider.

## 8. Chaos lab

Faults to inject, one at a time first and then combined:

- Kill the worker before sending, and after sending but before saving.
- Kill the relay after publishing but before marking the row.
- Restart RabbitMQ and PostgreSQL.
- Use Toxiproxy to add delay or cut connections.
- Make a fake SMTP server return `451` or `550`.

Trigger exact crash points with an environment variable such as `CRASH_AT=after_send`. Disable it outside tests.

After faults stop, the checker compares the sender's log of accepted IDs with the database and the mail sink:

- Every accepted ID exists.
- Every delivery reaches `delivered`, `bounced` or `dead` within a time limit.
- Every `delivered` external message appears in the sink.
- No mailbox has duplicates.
- Duplicates in the sink are counted and reported, not hidden.

## 9. How to work each day

1. Pick one task and write its expected behaviour in two lines.
2. Write a failing test.
3. Write the code.
4. Break it on purpose.
5. Commit, and note any bug or trade-off in `docs/`.

## 10. Start now

1. Install Node.js LTS, Docker and Git.
2. Create the folders in section 4.
3. Add PostgreSQL, RabbitMQ and Mailpit to `docker-compose.yml`.
4. Write the first migration (`users`).
5. Build `POST /auth/register` with a test.
