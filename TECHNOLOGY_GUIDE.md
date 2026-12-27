# Technology Guide — How Email Systems and MailForge Work

This guide assumes you are new to email infrastructure. It explains what happens when someone sends an email, what the protocols and infrastructure components do, and how the technologies in MailForge cooperate.

## 1. First: what is an email system?

An email system is not just a web page with a text box. It is a collection of clients, mail servers, storage systems, and network protocols.

A simplified picture:

```mermaid
flowchart LR
    A["Sender's mail app"] --> B["Sender's mail server"]
    B -->|"SMTP"| C["Recipient's mail server"]
    C --> D["Recipient's mailbox storage"]
    E["Recipient's mail app"] -->|"IMAP or web API"| D
```

- **Mail user agent (MUA):** The app a person uses to read and write email. MailForge's Next.js website is an MUA.
- **Mail transfer agent (MTA):** Software that transfers email between mail servers using SMTP.
- **Mailbox storage / delivery agent:** Stores an incoming message in the recipient's mailbox.
- **Mail access protocol:** Lets a client retrieve and manage mailbox messages. IMAP is a common standard.
- **DNS:** Helps the sending server discover which mail server receives mail for a domain.

MailForge initially implements its own web client and internal delivery path. It will add external SMTP interoperability later.

## 2. What actually happens when you send an email?

Suppose Alice at `alice@mailforge.test` sends a message to Bob at `bob@mailforge.test`.

### Internal MailForge delivery

1. Alice writes the message in the browser.
2. The browser sends an HTTPS request to the MailForge API.
3. The API authenticates Alice and checks that she can send from her mailbox.
4. The backend validates recipients and message content.
5. PostgreSQL stores the message and a delivery intent in one transaction.
6. An outbox publisher forwards the delivery event to RabbitMQ.
7. A delivery worker consumes the job.
8. The worker checks whether it has already processed the event.
9. The worker creates Bob's mailbox item in PostgreSQL.
10. The worker commits the database transaction and acknowledges the RabbitMQ message.
11. A WebSocket notification tells Bob's browser that his inbox changed.
12. Bob's browser fetches the new message from the API.

This first version does not need public SMTP because both mailboxes are hosted by MailForge.

### External email delivery (later)

If Alice sends to `bob@example.com`, MailForge must communicate with the recipient's mail server.

1. The sender's server extracts the recipient domain, `example.com`.
2. It asks DNS for that domain's MX records.
3. It connects to the selected mail server using SMTP over TCP.
4. The servers exchange SMTP commands and responses.
5. The receiving server may accept or reject the message.
6. MailForge records the remote server's response and schedules retries for temporary failures.

An SMTP server accepting a message means it accepted responsibility for further handling. It does **not** prove that the message reached the inbox, avoided spam, or was read.

## 3. The protocols: what each one does

### HTTP and HTTPS

- HTTP is the request/response protocol used by the web client and API.
- HTTPS is HTTP protected by TLS.
- The browser uses HTTPS to log in, list messages, send mail, and upload attachments.
- HTTP is not the protocol used to transfer email between independent mail servers; SMTP does that.

### SMTP — Simple Mail Transfer Protocol

SMTP transfers outgoing email between clients and mail servers, and between mail servers.

Think of SMTP as a conversation between two servers. A simplified session may look like:

```text
S: 220 mail.example.net ESMTP ready
C: EHLO sender.example.org
S: 250-mail.example.net
C: MAIL FROM:<alice@sender.example.org>
S: 250 OK
C: RCPT TO:<bob@example.net>
S: 250 OK
C: DATA
S: 354 End data with <CRLF>.<CRLF>
C: Subject: Hello
C:
C: Hi Bob.
C: .
S: 250 Message accepted
C: QUIT
S: 221 Bye
```

This is illustrative; real sessions may negotiate extensions and STARTTLS, authenticate, and exchange more responses.

Important distinction:

- **Envelope sender/recipient** are used by SMTP for routing and bounce handling.
- **Message headers** such as From, To, Subject, and Date are part of the message content.
- The visible To header is not necessarily the complete SMTP recipient list (especially with BCC).

### IMAP — Internet Message Access Protocol

IMAP lets an email client access and manage messages stored on a mail server. It supports operations such as listing folders, fetching message content, and changing flags.

MailForge's own web client can initially use its application API instead of implementing a public IMAP server. IMAP is a later interoperability or protocol-learning milestone.

### DNS — Domain Name System

DNS maps names to records.

For email, the key record is **MX (Mail Exchange)**. It identifies the mail servers responsible for receiving email for a domain.

Example concept:

```text
example.com.  MX  10  mx1.example.com.
example.com.  MX  20  mx2.example.com.
```

The number is the preference value; lower values are preferred. The sender resolves the mail server's hostname to an IP address before connecting.

Other useful DNS records:

- **A / AAAA:** Map hostnames to IPv4 / IPv6 addresses.
- **TXT:** Carries text-based policy and verification data, including SPF and domain-verification records.
- **PTR:** Reverse DNS, mapping an IP address to a hostname; relevant to mail-server reputation and configuration.

### TLS

TLS encrypts a network connection and authenticates the server when correctly configured.

It protects credentials and message transfer against passive observation and certain network attacks. SMTP can negotiate TLS using STARTTLS, or use an implicit-TLS service configuration. HTTPS also uses TLS.

### MIME

MIME describes how email content is structured when it includes more than simple plain text.

It enables:
- Plain-text and HTML alternatives.
- File attachments.
- Different character sets.
- Multipart message bodies.

An attachment is commonly represented as a MIME part with metadata and encoded content. MailForge should parse and validate MIME carefully rather than trusting filenames or claimed content types.

## 4. Email authentication: SPF, DKIM, and DMARC

These mechanisms help receiving providers assess whether a domain's email is authorized and authentic.

- **SPF:** A domain publishes which sending hosts are authorized to send mail for it.
- **DKIM:** The sending system adds a cryptographic signature to selected message headers and body content. The receiver retrieves the public key from DNS and verifies the signature.
- **DMARC:** A domain publishes a policy and alignment rules that tell receivers how to handle messages that fail SPF/DKIM checks and where reports may be sent.

These records do not guarantee inbox placement. Reputation, content, recipient behavior, and provider-specific filtering also matter.

## 5. How the MailForge technologies work together

### Next.js and React — the email client

The frontend renders inboxes, message views, compose forms, folders, and search.

It:
- Calls the backend over HTTPS.
- Uploads attachments through controlled API or presigned object-storage flows.
- Opens a WebSocket for live notifications.
- Refetches authoritative data after reconnecting.

The frontend must not be trusted to decide mailbox permissions. The backend enforces authorization.

### NestJS and Node.js — the application backend

NestJS organizes the backend into modules such as Auth, Mailbox, Messages, Attachments, Search, and Realtime.

Node.js runs JavaScript/TypeScript on the server. Its event loop is well suited to many I/O operations, such as database queries and network requests. CPU-heavy work should be bounded or moved to separate workers/processes.

The backend:
- Validates requests.
- Authenticates users.
- Applies authorization rules.
- Coordinates database transactions.
- Writes delivery intents.
- Exposes APIs to the browser.

### PostgreSQL — the source of truth

PostgreSQL stores durable structured data:
- Users and mailboxes.
- Messages and recipients.
- Folders, labels, and threads.
- Delivery state and attempts.
- Outbox events and deduplication records.
- Attachment metadata.

A database transaction groups related writes so they either commit together or roll back together.

For example, saving a message and its outbox event in the same transaction avoids this dangerous situation: the message is saved, but the process crashes before it tells the queue to deliver it.

### RabbitMQ — the delivery work coordinator

RabbitMQ is a message broker. It accepts jobs from publishers and makes them available to consumers.

In MailForge:
- The outbox publisher sends a delivery job.
- RabbitMQ stores/routes the job according to queue durability and message-persistence configuration.
- A worker consumes it.
- The worker acknowledges only after the durable work is complete.

A queue is not the mailbox. RabbitMQ holds work to be processed; PostgreSQL holds the durable mail records and mailbox state.

### Delivery workers — background processing

A worker is a separate backend process that performs work outside the user's HTTP request.

Workers:
- Consume delivery jobs.
- Check idempotency.
- Find recipient mailboxes.
- Create mailbox items.
- Update delivery status.
- Publish result/notification events.
- Later, call the SMTP adapter for external recipients.

Multiple workers can run at once. Database constraints and idempotency logic protect against duplicate processing.

### Transactional outbox — bridging database and broker safely

PostgreSQL and RabbitMQ do not share one ordinary atomic transaction in this design.

The outbox pattern solves the dual-write problem:

1. Save business data and an event in one PostgreSQL transaction.
2. A separate publisher reads pending outbox rows.
3. It publishes the event to RabbitMQ.
4. After broker confirmation, it marks the row as published.

A crash can cause an event to be published more than once. That is expected; consumers must be idempotent.

### Redis — fast, temporary data and coordination

Redis is an in-memory data store. It can help with:
- Rate-limit counters.
- Short-lived caches.
- Temporary session or coordination data.
- Pub/Sub for transient notifications, if needed.

Redis should not be the only place where a message or delivery intent exists. MailForge must preserve core correctness if Redis is unavailable.

### MinIO / S3 — attachment object storage

Object storage holds large binary files separately from relational metadata.

The database stores an object key and metadata. MinIO/S3 stores the bytes.

A typical upload:
1. API authorizes the user and creates an upload record or presigned URL.
2. Browser uploads the bytes to object storage.
3. Backend validates/records completion and metadata.
4. Download requires authorization before returning bytes or a short-lived signed URL.

### OpenSearch — search index

OpenSearch is a separate search engine optimized for searching text and structured fields.

The database remains the source of truth. A background indexing process copies searchable fields into OpenSearch.

Because indexing is asynchronous, a newly sent message may appear in the mailbox before it appears in search. This is an example of eventual consistency.

Start with PostgreSQL search. Add OpenSearch only after measuring a need for it.

### WebSockets — live notifications

WebSockets keep a bidirectional connection open between browser and server.

When a recipient gets new mail:
1. Delivery worker commits the mailbox update.
2. A notification event is emitted.
3. Realtime gateway sends a small event to connected clients.
4. Browser refreshes or updates the relevant mailbox view.

WebSockets are not a durable event log. If the browser disconnects, it reconnects and fetches current mailbox state from the API.

### NGINX — reverse proxy

NGINX sits in front of application processes.

It can:
- Accept public HTTP/HTTPS traffic.
- Terminate TLS.
- Route API requests to NestJS.
- Proxy WebSocket connections.
- Distribute traffic across multiple API instances.
- Apply basic request and connection limits.

### Docker and Docker Compose — repeatable environments

Docker packages an application and its runtime dependencies into containers.

Docker Compose starts local dependencies together, such as:
- API.
- Web client.
- PostgreSQL.
- Redis.
- RabbitMQ.
- MinIO.

Containers are not virtual machines, and Compose is not a production orchestrator. It is a convenient way to reproduce a development environment.

### Kubernetes — orchestration at a later stage

Kubernetes manages containerized workloads across a cluster. It can restart failed containers, scale deployments, provide service discovery, and manage rollout behavior.

Do not start with Kubernetes. First understand processes, containers, networking, health checks, persistent data, and deployment failure modes using Docker Compose and a Linux host.

### Observability — understanding what happened

Use three complementary signals:

- **Logs:** Individual structured events, such as a delivery attempt failing.
- **Metrics:** Aggregated measurements, such as queue depth, error rate, and P95 latency.
- **Traces:** A connected view of one operation across API, database, broker, and worker boundaries.

OpenTelemetry provides instrumentation and context propagation. Prometheus collects metrics; Grafana visualizes them. Centralized log storage can be added when needed.

## 6. Important distributed-systems ideas in this project

### At-least-once processing

A broker may redeliver a job if a worker crashes before acknowledging it. Therefore, a job can be processed more than once.

### Idempotency

An operation is idempotent when repeating it has the same intended business effect as doing it once.

For delivery, use a stable event ID and a database uniqueness constraint or processed-event table so repeated jobs do not create duplicate mailbox items.

### Retry and dead-letter queues

Temporary failures (for example, a service is unavailable) may be retried with increasing delays. Permanent failures or jobs that exceed a retry limit should be moved to a dead-letter queue for inspection.

Do not retry every error forever. Classify failures and bound retries.

### Eventual consistency

Different views of the system may update at different times. For example, the PostgreSQL mailbox record may commit before the OpenSearch index updates. The system should make that delay understandable and recoverable.

### Backpressure

If incoming work is faster than workers can process it, queue depth grows. Backpressure and bounded concurrency prevent the system from exhausting memory, connections, or downstream services.

### Why "exactly once" is not a simple guarantee

A worker can perform an external side effect and crash before recording success. The system may not know whether the remote server accepted the operation. For external SMTP, use stable identifiers, careful state transitions, and reconciliation where possible—but do not claim that every remote delivery is exactly once.

## 7. Suggested beginner learning order

1. Understand the journey of an email and the roles of MUA, MTA, mailbox, and DNS.
2. Learn HTTP/HTTPS, TCP connections, ports, and TLS.
3. Learn PostgreSQL tables, transactions, constraints, and indexes.
4. Build a basic internal mailbox API and UI.
5. Learn SMTP commands and DNS MX lookup.
6. Learn RabbitMQ producers, consumers, acknowledgments, and retries.
7. Learn the transactional outbox and idempotency.
8. Add object storage and attachment handling.
9. Add WebSockets and search.
10. Learn Docker, Linux deployment, metrics, logs, and tracing.
11. Add external email interoperability only after internal delivery is reliable.

## 8. Glossary

| Term | Simple meaning |
|---|---|
| MUA | App a person uses to read and write email |
| MTA | Server that transfers email between servers |
| SMTP | Protocol for sending/transferring email |
| IMAP | Protocol for accessing stored mailbox messages |
| MX record | DNS record identifying a domain's receiving mail server |
| MIME | Format for email bodies, HTML, and attachments |
| SPF | DNS policy identifying authorized sending hosts |
| DKIM | Cryptographic signature used to verify message authenticity |
| DMARC | Domain policy and alignment rules for email authentication |
| Broker | System that routes and stores asynchronous work |
| Consumer / worker | Process that handles queued work |
| ACK | Acknowledgment that a broker message was processed |
| Outbox | Database table holding events that still need publishing |
| Idempotency | Repeating an operation does not repeat its business effect |
| Dead-letter queue | Holding area for messages that cannot be processed normally |
| P95 | Value below which 95 percent of measured observations fall |
| Reverse proxy | Server that receives traffic and forwards it to application services |

## 9. What to remember

- The browser talks to MailForge using HTTPS and WebSockets.
- MailForge stores messages and mailbox state in PostgreSQL.
- RabbitMQ coordinates asynchronous delivery work; it is not the mailbox.
- Workers perform delivery and must tolerate duplicate jobs and crashes.
- MinIO/S3 stores attachment bytes.
- SMTP transfers mail between independent mail servers.
- DNS MX records help find a recipient domain's mail server.
- IMAP is one standard way to access a server-side mailbox.
- OpenSearch is a rebuildable search index, not the source of truth.
- Metrics, logs, and traces help operators understand system behavior.

**Build internal delivery first. Understand every step. Then introduce external SMTP, scaling, and operational complexity one layer at a time.**
