# Week 1 — Day 1: Infrastructure Choices

This document records the three infrastructure services selected for MailForge, what each one does, why it is included, and how its Docker Compose configuration works.

## 1. PostgreSQL — Primary database

### Responsibility

PostgreSQL is the system of record for MailForge. It will persist application data such as users, email messages, outbox events, and delivery state.

### Why PostgreSQL?

- It is a relational database with transactions and strong consistency guarantees.
- Constraints can enforce data integrity, such as unique user email addresses.
- It supports indexes and SQL queries for the initial application search needs.
- Its transaction support is important for implementing the transactional outbox pattern later.

### Compose configuration

```yaml
postgres:
  image: postgres:17-alpine
  container_name: mailforge-postgres
  environment:
    POSTGRES_USER: mailforge
    POSTGRES_PASSWORD: mailforge_dev_password
    POSTGRES_DB: mailforge
  ports:
    - "5432:5432"
  volumes:
    - postgres_data:/var/lib/postgresql/data
```

### What the fields mean

- `image`: use PostgreSQL 17 on the lightweight Alpine base image.
- `container_name`: gives the container a predictable local name.
- `environment`: configures the initial database, user, and password when the data directory is initialized for the first time.
- `ports`: publishes PostgreSQL's container port 5432 on host port 5432.
- `volumes`: stores database files in a Docker-managed named volume so they survive container replacement.

**Important:** These credentials are only for local development. Do not use them in production. Changing the environment variables after the volume has already been initialized does not automatically update the existing database credentials.

## 2. RabbitMQ — Message broker

### Responsibility

RabbitMQ transports asynchronous work between MailForge components. For example, an API or outbox relay can publish a message, and a worker can consume it later.

### Why RabbitMQ?

- It decouples request handling from background work.
- It buffers work when workers are temporarily slower than producers.
- Producers and consumers can be scaled independently.
- It supports acknowledgements, durable queues, and message persistence when configured appropriately.

RabbitMQ does not by itself guarantee that MailForge never loses or duplicates work. We must configure durable queues and persistent messages, acknowledge messages only after successful processing, retry failures safely, and make consumers idempotent.

### Compose configuration

```yaml
rabbitmq:
  image: rabbitmq:4-management-alpine
  container_name: mailforge-rabbitmq
  environment:
    RABBITMQ_DEFAULT_USER: mailforge
    RABBITMQ_DEFAULT_PASS: mailforge_dev_password
  ports:
    - "5672:5672"
    - "15672:15672"
  volumes:
    - rabbitmq_data:/var/lib/rabbitmq
```

### What the fields mean

- `image`: use RabbitMQ 4 with the management plugin included.
- `container_name`: gives the container a predictable local name.
- `environment`: creates the default local RabbitMQ username and password on initial setup.
- `5672:5672`: exposes the AMQP port used by application clients.
- `15672:15672`: exposes the browser-based management interface.
- `rabbitmq_data`: persists RabbitMQ data across container replacement.

Management UI: http://localhost:15672

**Important:** The configured credentials are development-only. Protect the management interface and never expose it publicly without appropriate security controls.

## 3. Mailpit — Local email testing

### Responsibility

Mailpit acts as a local SMTP sink. MailForge can send test emails to it, and developers can inspect the captured messages in a browser instead of delivering them to real recipients.

### Why Mailpit?

- It makes email development safe: test messages do not reach real users.
- It provides a browser inbox for inspecting message content and headers.
- It lets us test SMTP integration locally without depending on an external email provider.

Mailpit is a development/testing tool, not the production email delivery provider.

### Compose configuration

```yaml
mailpit:
  image: axllent/mailpit:latest
  container_name: mailforge-mailpit
  restart: unless-stopped
  ports:
    - "1025:1025"
    - "8025:8025"
```

### What the fields mean

- `image`: use the Mailpit image.
- `container_name`: gives the container a predictable local name.
- `restart: unless-stopped`: Docker restarts the container after an unexpected exit unless it was explicitly stopped.
- `1025:1025`: publishes Mailpit's SMTP endpoint.
- `8025:8025`: publishes its web inbox/API.

Mailpit UI: http://localhost:8025

## 4. How these services fit together

The intended high-level flow is:

1. The NestJS API receives an application request.
2. PostgreSQL stores the durable application state.
3. An outbox relay publishes committed background work to RabbitMQ.
4. A worker consumes the job and performs the required processing.
5. During local development, outgoing test email is sent to Mailpit.

At the end of Day 1, only PostgreSQL, RabbitMQ, and Mailpit are running as infrastructure containers. The API, outbox relay, worker, SMTP inbound server, and web application are planned components that will be implemented in later steps.

## 5. Interview questions

### Q1. Why use PostgreSQL and RabbitMQ together?

PostgreSQL stores durable business state and supports transactions. RabbitMQ transports asynchronous work between services. They solve different problems: the database is the source of truth, while the broker distributes work.

### Q2. Does RabbitMQ guarantee exactly-once processing?

No. A message can be delivered again, for example if a consumer processes it but crashes before acknowledging it. We design for at-least-once delivery and use idempotent consumers to prevent duplicate side effects.

### Q3. Why not send email directly inside the API request?

SMTP delivery can be slow or fail temporarily. A background worker lets the API persist the request and return without waiting for the external delivery attempt. It also enables retries and independent worker scaling.

### Q4. Why use Mailpit instead of a real SMTP provider during development?

Mailpit captures messages locally. This avoids accidentally emailing real people while we develop and test message generation and SMTP integration.

### Q5. What is the purpose of the PostgreSQL named volume?

It persists database files independently of the container lifecycle. Recreating the container should not erase the database as long as the named volume is retained.

### Q6. What does the RabbitMQ management port do?

Port 5672 is used by application clients for AMQP messaging. Port 15672 serves the management interface, where developers can inspect queues, connections, exchanges, and message rates.

### Q7. What happens if a worker crashes after processing a message but before acknowledging it?

RabbitMQ may redeliver the unacknowledged message. The worker must therefore be idempotent or use a durable deduplication mechanism so redelivery does not repeat an unsafe side effect.

### Q8. Does `restart: unless-stopped` make a service reliable?

No. It only controls container restart behavior. Application reliability also requires health-aware connections, retries, timeouts, durable state, monitoring, and correct failure handling.

## Key takeaway

PostgreSQL persists state, RabbitMQ transports asynchronous work, and Mailpit safely captures development emails. Keeping these responsibilities separate gives MailForge a clear foundation, but the delivery guarantees must be implemented by the application and its message-processing design.
