# MailForge

**A distributed, full-stack email service built to learn how real email systems work.**

MailForge is a learning project to build an email platform incrementally: first a reliable internal mail system, then external email interoperability, and finally production-oriented scaling, observability, and operations.

> **Important scope decision:** The first milestone supports mail between MailForge users. External SMTP delivery and inbound email from other providers are later milestones. This keeps the first version testable while preserving a path toward real email infrastructure.

## Project goals

- Build a complete email client and backend rather than a CRUD-only demo.
- Learn the path an email takes from a sender to a recipient.
- Implement asynchronous delivery with retries and idempotent processing.
- Store mailbox data and attachments safely.
- Add search and real-time inbox updates.
- Measure performance, test failure scenarios, and document trade-offs.
- Evolve from a modular monolith into separately scalable services only when justified by load or ownership boundaries.

## Product scope

### Planned features

- User registration, login, sessions, and mailbox addresses.
- Compose, send, receive, reply, forward, and delete messages.
- Inbox, Sent, Drafts, Trash, Spam, labels, and threads.
- File attachments with size and type limits.
- Search by sender, recipient, subject, body, and date.
- Real-time inbox notifications.
- Internal delivery between MailForge users.
- Later: external SMTP sending and receiving, domain authentication, abuse controls, and deliverability monitoring.

### Non-goals for the first release

- Replacing Gmail or operating a public mail provider immediately.
- Guaranteed inbox placement at external providers.
- Building a custom cryptographic or spam-detection algorithm.
- Starting with dozens of microservices or Kubernetes.
- Claiming exactly-once network delivery. The design instead aims for durable processing and idempotent business effects.

## Proposed technology stack

| Area | Initial choice | Why |
|---|---|---|
| Web client | Next.js, React, TypeScript | Mailbox UI and browser application |
| Backend | Node.js, NestJS, TypeScript | Modular APIs and application logic |
| Primary database | PostgreSQL | Users, messages, folders, delivery state |
| Cache / ephemeral coordination | Redis | Rate limits, cache, short-lived state, pub/sub if needed |
| Job broker | RabbitMQ | Durable asynchronous delivery jobs |
| Object storage | MinIO locally; S3-compatible in deployment | Attachments and raw message files |
| Search | PostgreSQL search initially; OpenSearch later | Avoid operating a search cluster before needed |
| Real-time | WebSockets | Notify connected clients of mailbox changes |
| Email protocols | SMTP first; IMAP investigation/integration later | External email interoperability |
| Reverse proxy | NGINX | TLS termination, routing, proxying |
| Local infrastructure | Docker Compose | Repeatable development environment |
| CI | GitHub Actions | Automated checks |
| Observability | OpenTelemetry, Prometheus, Grafana; centralized logs later | Traces, metrics, diagnosis |
| Testing | Jest, Supertest, Playwright, k6 | Unit, API, browser, and load tests |

Versions and exact deployment choices will be selected when implementation begins. Do not add a technology unless a concrete requirement needs it.

## High-level architecture

The first implementation is a **modular monolith**. The modules have clear boundaries but are deployed together. The delivery worker is a separate process so it can be scaled independently.

```mermaid
flowchart TB
    Browser["Next.js Web Client"]
    Proxy["NGINX / Reverse Proxy"]
    API["NestJS API"]
    Auth["Auth Module"]
    Mail["Mailbox & Message Module"]
    Compose["Compose / Attachment Module"]
    SearchAPI["Search Module"]
    Notify["Realtime Gateway"]
    DB[("PostgreSQL")]
    Redis[("Redis")]
    Object[("MinIO / S3")]
    Outbox["Outbox Publisher"]
    Broker[("RabbitMQ")]
    Worker["Delivery Worker"]
    SMTP["SMTP Adapter (later)"]
    SearchIndex[("OpenSearch (later)")]

    Browser -->|"HTTPS REST"| Proxy
    Browser <-->|"WebSocket"| Proxy
    Proxy --> API
    Proxy --> Notify
    API --> Auth
    API --> Mail
    API --> Compose
    API --> SearchAPI
    Auth --> DB
    Mail --> DB
    Compose --> DB
    Compose --> Object
    API --> Redis
    Mail -->|"write delivery intent in same DB transaction"| DB
    DB --> Outbox
    Outbox -->|"publish pending event"| Broker
    Broker --> Worker
    Worker -->|"update delivery state"| DB
    Worker -->|"load/store attachment"| Object
    Worker -.->|"external delivery phase"| SMTP
    Mail -.->|"indexing event"| SearchIndex
    Worker -->|"delivery result event"| Notify
    Notify --> Browser
```

### Component responsibilities and call paths

1. **Browser → NGINX → NestJS API:** The browser calls authenticated HTTPS endpoints. NGINX forwards requests to the API. WebSocket upgrade requests are routed to the realtime gateway.
2. **API → Auth module:** The API validates the session and checks mailbox-level authorization before accessing data.
3. **API → Mailbox module → PostgreSQL:** Message metadata, mailbox membership, folders, labels, and thread relationships are stored transactionally.
4. **Compose module → Object storage:** Attachment bytes are stored in MinIO/S3. PostgreSQL stores object keys, sizes, MIME types, and ownership metadata—not large binary payloads.
5. **Mail module → Outbox table:** When a message is sent, the database transaction stores the message and an outbox event together. This prevents a committed message from losing its delivery intent if the process crashes before publishing to RabbitMQ.
6. **Outbox publisher → RabbitMQ → Delivery worker:** A publisher reads unpublished outbox records and publishes durable jobs. Workers consume jobs, validate them, apply idempotency checks, and update delivery state.
7. **Delivery worker → PostgreSQL / Object storage:** The worker records attempts and outcomes and reads attachment objects when needed.
8. **Delivery worker → SMTP adapter (later):** For external recipients, the adapter resolves the destination domain's MX records and attempts SMTP delivery. This is not part of the initial internal-only milestone.
9. **Search module → Search index (later):** Message changes produce indexing events. Search indexing is asynchronous, so search results may briefly lag behind the primary database.
10. **Delivery result → Realtime gateway → Browser:** The gateway notifies connected clients that a message arrived or a delivery state changed. PostgreSQL remains the source of truth; WebSocket events are notifications, not durable mail storage.

## Core email lifecycle

The initial internal-delivery flow:

```mermaid
sequenceDiagram
    participant S as Sender Browser
    participant A as API
    participant DB as PostgreSQL
    participant O as Outbox Publisher
    participant Q as RabbitMQ
    participant W as Delivery Worker
    participant R as Recipient Mailbox
    participant WS as WebSocket Gateway

    S->>A: POST /messages (recipients, body, attachments)
    A->>DB: Transaction: save message + recipients + outbox event
    DB-->>A: Commit
    A-->>S: Accepted (message ID)
    O->>DB: Read unpublished outbox events
    O->>Q: Publish durable delivery job
    Q-->>O: Publisher confirmation
    O->>DB: Mark outbox event published
    Q->>W: Deliver job
    W->>DB: Check idempotency and recipient mailbox
    W->>DB: Create recipient mailbox item / update state
    W->>Q: ACK after durable database commit
    W->>WS: Notify recipient mailbox changed
    WS-->>R: New-mail notification
```

The worker must be safe if RabbitMQ redelivers a job. Use a stable event/message identifier and a database uniqueness constraint or processed-event record. Acknowledge only after the durable database operation succeeds.

## Delivery state model

A simplified initial state machine:

```mermaid
stateDiagram-v2
    [*] --> Queued
    Queued --> Processing
    Processing --> Delivered: recipient mailbox commit succeeds
    Processing --> RetryScheduled: transient failure
    RetryScheduled --> Processing: retry becomes due
    Processing --> Failed: permanent failure / retry limit reached
    Processing --> Queued: worker lease expires / job redelivered
    Delivered --> [*]
    Failed --> [*]
```

For external SMTP, distinguish **accepted by the remote SMTP server** from **delivered to the recipient's inbox**. SMTP acceptance does not prove inbox placement or that a human read the email.

## Data model (first-pass entities)

- **User:** account identity and security metadata.
- **Mailbox:** email address and owner.
- **Message:** sender, subject, body representation, timestamps, message identifiers.
- **MailboxItem:** per-mailbox view of a message, folder, read/starred state. This separation supports one message appearing in multiple mailbox views.
- **Recipient:** recipient address, role (to/cc/bcc), and delivery status.
- **Thread:** conversation grouping.
- **Attachment:** object key, filename, MIME type, size, checksum.
- **Label / MessageLabel:** user-defined organization.
- **OutboxEvent:** durable event awaiting publication.
- **ProcessedEvent:** idempotency/deduplication record.
- **DeliveryAttempt:** attempt number, timestamps, result, and retry schedule.

This is a conceptual model; exact columns, constraints, and indexes will be designed before implementation.

## API surface (initial proposal)

| Method | Endpoint | Purpose |
|---|---|---|
| POST | /auth/register | Create account |
| POST | /auth/login | Start session |
| POST | /auth/logout | End session |
| GET | /mailboxes/me | Current mailbox |
| GET | /messages | List mailbox messages with cursor pagination |
| POST | /messages | Create/send a message |
| GET | /messages/:id | Read message |
| POST | /messages/:id/reply | Reply to a message |
| POST | /messages/:id/forward | Forward a message |
| PATCH | /messages/:id | Update read/starred state |
| DELETE | /messages/:id | Move to trash / delete according to policy |
| POST | /messages/:id/attachments | Upload attachment |
| GET | /search | Search messages |
| GET | /threads/:id | Read conversation thread |

API details, validation rules, authorization, error formats, and cursor semantics will be specified before each endpoint is implemented.

## Eight-week implementation plan

The weeks are **milestones, not promises**. Each week ends with a demonstrable, tested result. If a milestone is not stable, extend it rather than piling on features.

### Week 1 — Requirements, architecture, and foundation
- Write functional and non-functional requirements.
- Draw component, sequence, and data-model diagrams.
- Define module boundaries and API conventions.
- Set up repository structure, TypeScript, Next.js, NestJS, PostgreSQL, and Docker Compose.
- Add configuration validation, migrations, linting, formatting, and basic CI.
- Implement registration, login, and mailbox creation.

**Exit criteria:** A user can register, log in, and obtain a mailbox; the environment starts reproducibly.

### Week 2 — Internal mailbox and message model
- Design and migrate users, mailboxes, messages, recipients, mailbox items, and threads.
- Implement inbox, sent, drafts, trash, read/unread, and starred state.
- Implement compose, reply, and forward for internal users.
- Add cursor pagination and authorization checks.
- Build the basic email client UI.

**Exit criteria:** Two test users can exchange internal messages and see correct mailbox views.

### Week 3 — Attachments and real-time updates
- Add MinIO and attachment metadata.
- Implement safe upload/download flows, size limits, MIME validation, and access control.
- Add WebSocket authentication and mailbox subscription.
- Notify recipients after a committed message arrives.
- Handle reconnects by refetching authoritative mailbox state.

**Exit criteria:** Attachments are stored outside PostgreSQL and a recipient's open inbox updates without manual refresh.

### Week 4 — Durable asynchronous delivery
- Add RabbitMQ and a separate worker process.
- Add the transactional outbox and publisher confirmation flow.
- Implement durable queues, acknowledgments, retry scheduling, and dead-letter handling.
- Add idempotency and duplicate-delivery tests.
- Track queued, processing, delivered, retrying, and failed states.

**Exit criteria:** Killing a worker does not silently lose accepted internal messages; redelivery does not create duplicate mailbox items.

### Week 5 — Search and database performance
- Add practical PostgreSQL indexes and inspect query plans.
- Benchmark mailbox pagination and common reads.
- Add Redis only for measured cache/rate-limit needs.
- Build search first with PostgreSQL full-text search.
- Introduce OpenSearch only when the search requirements justify a separate index.
- Make indexing asynchronous and rebuildable.

**Exit criteria:** Search and mailbox queries have documented behavior and benchmark baselines.

### Week 6 — External email interoperability
- Learn SMTP commands, response codes, message envelope versus headers, MIME, DNS, MX, and TLS.
- Build an SMTP outbound adapter with timeouts and bounded retries.
- Add inbound SMTP only after defining recipient/domain validation and abuse controls.
- Configure a controlled test domain/environment before public sending.
- Investigate SPF, DKIM, DMARC, reverse DNS, bounce handling, and reputation.

**Exit criteria:** A controlled external test can send or receive mail where domain and hosting prerequisites permit. Do not claim production deliverability from a successful SMTP test.

### Week 7 — Deployment and operations
- Harden Docker images and runtime configuration.
- Deploy to a Linux host or cloud environment.
- Put NGINX in front of the API and WebSocket gateway.
- Add GitHub Actions build, test, and deployment checks.
- Add health/readiness checks, structured logs, metrics, traces, and dashboards.
- Document secrets, backups, migrations, and rollback procedures.
- Explore Kubernetes only if deployment/scaling needs justify it.

**Exit criteria:** A repeatable deployment exists and the system can be diagnosed using logs, metrics, and traces.

### Week 8 — Reliability, load testing, and documentation
- Use k6 to load-test APIs and delivery throughput.
- Measure P50, P95, P99, throughput, error rate, and queue age.
- Test broker outage, worker crash, database restart, duplicate events, and object-storage failure.
- Verify retry limits, dead-letter inspection, recovery, and backup restore.
- Review security boundaries and dependency vulnerabilities.
- Write architecture decision records and publish benchmark results.

**Exit criteria:** The project has reproducible tests, measured limits, documented failure behavior, and a clear list of known limitations.

## Quality attributes and initial targets

These are hypotheses to measure, not claims:

- Mailbox read API: target P95 below 200 ms under a documented test workload.
- Accepted internal messages: durable message and outbox event committed in one database transaction.
- Duplicate job delivery: no duplicate recipient mailbox item or repeated business effect.
- Worker recovery: unacknowledged jobs become eligible for redelivery.
- Search: indexing lag and query latency measured separately.
- Security: users can access only mailboxes and attachments they are authorized to access.

Every benchmark must state machine size, dataset size, concurrency, duration, and test method.

## Key failure scenarios to test

| Failure | Expected behavior |
|---|---|
| API crashes before DB commit | No accepted message and no outbox event |
| API crashes after DB commit | Outbox publisher eventually publishes event |
| Publisher crashes after broker confirmation | Event may be published again; worker idempotency handles duplicate |
| Worker crashes before ACK | Broker redelivers; worker safely reprocesses |
| PostgreSQL unavailable | Do not ACK work that has not been durably committed |
| RabbitMQ unavailable | Outbox events remain pending for later publication |
| Redis unavailable | Core mailbox correctness must remain in PostgreSQL; degrade cache/rate-limit behavior safely |
| Object storage unavailable | Attachment operation fails safely; do not claim attachment stored |
| Search index unavailable | Mail remains stored; indexing can be retried/rebuilt |
| WebSocket disconnect | Client reconnects and refetches mailbox state |

## Repository documentation plan

- `README.md` — project vision, architecture, roadmap, and milestones.
- `TECHNOLOGY_GUIDE.md` — beginner-friendly explanation of email systems and how the stack interacts.
- Later: `docs/requirements.md`, `docs/data-model.md`, `docs/api.md`, `docs/adr/`, `docs/runbooks/`, and benchmark reports.

## Learning resources

- SMTP: [RFC 5321](https://www.rfc-editor.org/rfc/rfc5321)
- Internet Message Format: [RFC 5322](https://www.rfc-editor.org/rfc/rfc5322)
- MIME: [RFC 2045](https://www.rfc-editor.org/rfc/rfc2045)
- IMAP: [RFC 9051](https://www.rfc-editor.org/rfc/rfc9051)
- DNS concepts: [RFC 1034](https://www.rfc-editor.org/rfc/rfc1034) and [RFC 1035](https://www.rfc-editor.org/rfc/rfc1035)
- SPF: [RFC 7208](https://www.rfc-editor.org/rfc/rfc7208)
- DKIM: [RFC 6376](https://www.rfc-editor.org/rfc/rfc6376)
- DMARC: [RFC 7489](https://www.rfc-editor.org/rfc/rfc7489)
- RabbitMQ: [Official tutorials](https://www.rabbitmq.com/tutorials)
- PostgreSQL: [Official documentation](https://www.postgresql.org/docs/)
- OpenTelemetry: [Documentation](https://opentelemetry.io/docs/)

---

**Guiding principle:** Build the smallest correct system first. Add distribution, complexity, and infrastructure only when you can explain the problem each addition solves.
