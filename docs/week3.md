# Week 3 — SMTP Inbound and Outbound

**Goal:** Connect MailForge's internal message model to the SMTP protocol in a controlled local environment. Accept inbound SMTP mail for known MailForge recipients and send outbound mail to Mailpit without opening an unrestricted relay.

**Time budget:** ~20 hours, solo (about 3 hours/day across 6–7 days).

## Exit Criteria

- A separate inbound SMTP application starts locally and accepts mail only for configured MailForge domains and known recipients.
- Inbound message bytes are parsed using `mailparser`; envelope sender/recipient data is kept distinct from RFC message headers.
- The inbound service persists accepted messages and recipient mailbox entries durably before acknowledging acceptance with a successful SMTP response.
- Unknown recipients are rejected with an appropriate SMTP response.
- Outbound messages can be sent through Nodemailer to the local Mailpit SMTP sink.
- MailForge cannot be used as an open relay by unauthenticated external clients.
- SMTP response codes, timeouts, parsing errors, and message-size limits are covered by tests.
- Local end-to-end tests prove inbound and outbound mail paths using Mailpit.

## Intentionally Out of Scope

- Public production sending, MX-based routing, domain reputation, and guaranteed inbox placement.
- SPF, DKIM, DMARC, reverse DNS, and automated bounce processing beyond documenting what is required.
- RabbitMQ delivery orchestration and full retry/outbox behavior (Week 4).
- IMAP, Kubernetes, Redis, and OpenSearch.

## Daily Workflow

For each protocol behavior, define the expected SMTP response first, test it with a local SMTP client or fake server, implement it, and verify the persisted database state. Do not return success before durable acceptance.

## Day-by-Day Plan

### Day 1 — SMTP Fundamentals and Protocol Design (~3 hours)

**Tasks:**
- Study SMTP roles, commands, envelope addresses, message headers, and response classes (2xx, 3xx, 4xx, 5xx).
- Map the SMTP transaction lifecycle: connection, EHLO, MAIL FROM, RCPT TO, DATA, final response, QUIT.
- Decide the local MailForge domain and recipient acceptance policy.
- Define message-size, connection, and command timeouts.
- Write an ADR covering inbound/outbound boundaries and anti-open-relay rules.

**Done when:** The protocol flow, supported commands, acceptance policy, and failure responses are documented before implementation.

### Day 2 — Inbound SMTP Server Skeleton (~3 hours)

**Tasks:**
- Scaffold `apps/smtp-inbound` as a separately runnable process.
- Configure `smtp-server` with explicit host/port, logging, maximum message size, and timeouts.
- Implement EHLO/connection handling and recipient validation hooks.
- Reject unsupported domains and unknown recipients.
- Add protocol-level tests with a test SMTP client or a fake SMTP session.

**Done when:** The server accepts only intended local recipients and rejects unknown or out-of-domain recipients without storing mail.

### Day 3 — Parse and Normalize Inbound MIME (~3 hours)

**Tasks:**
- Integrate `mailparser` to parse headers, text, HTML, addresses, and MIME metadata.
- Keep SMTP envelope values separate from parsed header values; do not trust the From header for routing.
- Normalize sender/recipient addresses and handle malformed or missing fields safely.
- Define behavior for malformed MIME and oversized messages.
- Add parser tests for multipart mail, encoded subjects, non-ASCII content, missing headers, and malformed payloads.

**Done when:** Inbound messages are parsed into a validated internal representation without confusing envelope recipients with header recipients.

### Day 4 — Durable Inbound Acceptance (~3.5 hours)

**Tasks:**
- Persist inbound message content/metadata and recipient mailbox entries using a database transaction.
- Ensure all recipients are validated before the server acknowledges the DATA transaction.
- Return SMTP success only after the database commit succeeds.
- Return a temporary SMTP failure when PostgreSQL is unavailable; never acknowledge data that was not durably stored.
- Add tests for database failure before commit, multi-recipient partial validation, and duplicate SMTP transaction handling where supported.

**Done when:** A successful SMTP acceptance response implies the inbound message and mailbox changes were committed.

### Day 5 — Outbound SMTP Adapter with Nodemailer (~3 hours)

**Tasks:**
- Implement a small outbound SMTP adapter using Nodemailer.
- Configure Mailpit as the local SMTP target using environment variables.
- Map message envelope recipients separately from display headers.
- Set connection, greeting, and socket timeouts; capture the SMTP response and message identifier.
- Add tests using a fake SMTP server for success, temporary failure, permanent failure, timeout, and connection refusal.
- Ensure the adapter never silently treats a network timeout as confirmed delivery.

**Done when:** MailForge can submit a message to Mailpit and record the SMTP response accurately.

### Day 6 — API Integration and Abuse Boundaries (~3 hours)

**Tasks:**
- Connect internal compose/send flows to the outbound adapter for controlled external test addresses, while preserving internal delivery behavior.
- Add authentication and authorization requirements for outbound submission.
- Add basic per-user limits and message-size limits; fail closed when required configuration is absent.
- Ensure inbound SMTP is not an open relay and cannot route arbitrary external recipients.
- Document trust boundaries, secrets, and local-only test configuration.

**Done when:** Authenticated application flows can use the SMTP adapter while inbound SMTP remains restricted to configured local recipients.

### Day 7 — End-to-End SMTP Verification (~1.5 hours)

**Tasks:**
- Test inbound mail with a local SMTP client and verify the recipient's MailForge inbox.
- Send outbound mail to Mailpit and inspect headers, body, and envelope information.
- Stop PostgreSQL and verify inbound SMTP does not return a false success response.
- Run all tests and update README commands for starting services and inspecting Mailpit.
- Record known gaps before Week 4 reliability work.

**Done when:** Both SMTP directions work in local integration tests and no success response is sent before durable inbound acceptance.

## Week 3 Deliverables Checklist

- [ ] Runnable inbound SMTP application.
- [ ] Explicit local domain and recipient validation.
- [ ] MIME parsing with `mailparser`.
- [ ] Durable inbound persistence before SMTP acceptance.
- [ ] Outbound Nodemailer adapter.
- [ ] Mailpit integration configuration.
- [ ] SMTP response/timeout/size-limit tests.
- [ ] Anti-open-relay protections.
- [ ] End-to-end inbound and outbound test documentation.

## What Comes Next — Week 4 Preview

Week 4 makes asynchronous delivery reliable using the transactional outbox, durable RabbitMQ queues, publisher confirms, worker acknowledgements, leases, idempotency, retries, and dead-letter handling.