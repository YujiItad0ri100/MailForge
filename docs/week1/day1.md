# Week 1 — Day 1: Infrastructure Foundation

## Goal

Set up the local infrastructure that MailForge depends on and understand why each service exists.

By the end of this task, PostgreSQL, RabbitMQ, and Mailpit should run locally through Docker Compose and be independently verifiable.

## 1. Why Docker Compose?

MailForge depends on multiple services:

- **PostgreSQL** stores application data such as users, messages, and delivery state.
- **RabbitMQ** transports asynchronous jobs between application components.
- **Mailpit** acts as a local SMTP sink so we can test outgoing email without sending real messages.

Installing and starting each dependency manually would require repeating setup and configuration on every developer machine. Docker Compose lets us describe these services in one YAML file and start them together.

**What Docker Compose does:** it reads a Compose configuration, creates the required containers, networks, and volumes, and manages the lifecycle of those services.

**What it does not do:** it does not implement MailForge's business logic. The NestJS API, SMTP server, relay, worker, and Next.js frontend will be application components that we build separately.

## 2. Image vs. container

A Docker **image** is a packaged, read-only template containing an application and the files needed to run it. A **container** is a running (or stopped) instance created from an image.

For example, `postgres:17-alpine` identifies the PostgreSQL image used by our Compose service. Compose creates a container from that image.

One image can be used to create multiple containers.

## 3. Services and container networking

A Compose file has a top-level `services` section. Each entry describes a service and how its container should run.

Compose normally creates a project network for the services. Containers on that network can discover each other through service names.

For example:

- From the laptop, a locally running API connects to PostgreSQL at `localhost:5432`.
- From another container on the same Compose network, the API should connect to `postgres:5432`.

The service name `postgres` is resolved by Docker's internal DNS. Inside a container, `localhost` refers to that same container, not to another service.

## 4. Port mapping

A mapping such as:

```yaml
ports:
  - "5432:5432"
```

has the form:

```text
HOST_PORT:CONTAINER_PORT
```

It publishes the container port on the host, allowing software outside the container to connect.

| Service | Host port | Purpose |
|---|---:|---|
| PostgreSQL | 5432 | Database connections |
| RabbitMQ | 5672 | AMQP messaging |
| RabbitMQ management | 15672 | Browser-based management UI |
| Mailpit SMTP | 1025 | Local SMTP test endpoint |
| Mailpit UI | 8025 | Browser-based email inbox |

Port publishing is not the same as container-to-container networking. Services on the Compose network can communicate using service names and container ports without relying on host-published ports.

## 5. Environment variables

The PostgreSQL service uses variables such as:

```yaml
environment:
  POSTGRES_USER: mailforge
  POSTGRES_PASSWORD: mailforge_dev_password
  POSTGRES_DB: mailforge
```

The official PostgreSQL image uses these values when initializing a new, empty data directory. They configure the initial database user, password, and database.

Important: changing these variables after the database volume has already been initialized does not automatically change the existing database user's password or recreate the database. Database state lives in the volume.

These credentials are for local development only. Do not reuse them in production or commit real secrets to Git. Production secrets should be supplied through an appropriate secret-management mechanism.

## 6. Volumes and data persistence

The PostgreSQL service mounts a named volume:

```yaml
volumes:
  - postgres_data:/var/lib/postgresql/data
```

A container's writable layer is tied to that container. Removing the container can remove data stored only in that layer.

A named volume is managed separately by Docker. PostgreSQL writes its database files to the mounted path, so the data can survive container replacement.

This is why:

- `docker compose down` removes containers and the Compose network but normally preserves named volumes.
- `docker compose down -v` also removes the Compose-managed named volumes and can permanently delete local database data.

Do not run `down -v` unless you intentionally want to reset the local data and have checked that nothing needs to be preserved.

A **bind mount** maps a specific host path into a container. A **named volume** is managed by Docker and is generally a better default for persistent database data.

## 7. Health checks and readiness

A container can be running while the application inside it is not ready to accept requests.

The PostgreSQL health check runs:

```bash
pg_isready -U mailforge -d mailforge
```

It checks whether PostgreSQL is accepting connections for the specified database endpoint.

In Compose, `interval` controls how often the check runs, `timeout` limits how long a check can take, and `retries` controls how many consecutive failures are allowed before the container is marked unhealthy.

A health check reports status; it does not by itself guarantee that every dependent application has successfully connected. When startup ordering matters, Compose can use `depends_on` with `condition: service_healthy`. Applications still need retry and reconnection logic for failures that occur after startup.

Mailpit in our initial Compose file does not have an explicit health check, so we verify its HTTP API/UI separately.

## 8. Restart policy

The services use:

```yaml
restart: unless-stopped
```

Docker will restart a container when it exits, unless it was explicitly stopped. This helps local development services recover from process exits.

A restart policy is not a complete reliability strategy. It does not guarantee that messages are processed correctly, that dependencies are ready, or that an application can recover from network interruptions. MailForge components must handle reconnects, retries, idempotency, and failure states themselves.

## 9. Commands used on Day 1

Run these from the directory containing `docker-compose.yml`.

| Command | Meaning |
|---|---|
| `docker compose config` | Parses and validates the Compose configuration and prints the normalized model. |
| `docker compose up -d` | Creates and starts the services in detached/background mode. |
| `docker compose ps` | Shows the Compose containers and their current state. |
| `docker compose logs` | Displays service logs. |
| `docker compose stop` | Stops containers without removing them. |
| `docker compose start` | Starts previously created, stopped containers. |
| `docker compose down` | Stops and removes containers and the Compose network; named volumes are preserved by default. |
| `docker compose down -v` | Also removes Compose-managed named volumes. This can delete local database data. |

Useful verification commands:

```bash
docker compose ps
docker compose logs --tail=30 postgres
docker compose logs --tail=30 rabbitmq
docker compose logs --tail=30 mailpit

docker exec mailforge-postgres pg_isready -U mailforge -d mailforge
docker exec mailforge-rabbitmq rabbitmq-diagnostics -q ping
curl -s http://localhost:8025/api/v1/info
```

The PostgreSQL check verifies that the server is accepting connections. The RabbitMQ diagnostic checks that the broker responds. The Mailpit API request verifies that its HTTP endpoint responds.

## 10. How the services fit into MailForge

| Component | Responsibility |
|---|---|
| NestJS API | Handles application requests and authentication. |
| PostgreSQL | Persists users, messages, outbox records, and delivery state. |
| RabbitMQ | Carries asynchronous work between components. |
| Outbox relay | Publishes committed outbox events to RabbitMQ. |
| Worker | Consumes jobs and performs background processing, including outbound delivery. |
| SMTP inbound | Accepts incoming SMTP messages. |
| Next.js web app | Provides the user-facing interface. |
| Mailpit | Captures test emails locally instead of delivering them to real recipients. |

At this stage, only PostgreSQL, RabbitMQ, and Mailpit are defined in Docker Compose. The other components are planned application services, not yet implemented by this Day 1 task.

## 11. Interview questions and concise answers

### Q1. Why did you use Docker Compose instead of installing PostgreSQL and RabbitMQ directly?

Docker Compose gives the project a repeatable, declarative local environment. The required dependency versions, ports, environment, volumes, and health checks are recorded in one file, so developers can start the same supporting services with a small number of commands.

### Q2. What is the difference between a Docker image and a container?

An image is the packaged template. A container is an instance created from that image, with its own runtime process and isolated filesystem/network context.

### Q3. How do containers communicate with each other?

Compose creates a network and provides service-name DNS resolution. For example, an API container can connect to PostgreSQL using `postgres:5432`. It should not use `localhost:5432`, because localhost inside the API container refers to the API container itself.

### Q4. Does `depends_on` guarantee that PostgreSQL is ready?

Basic `depends_on` controls startup order, not application readiness. A health check combined with `depends_on: condition: service_healthy` can wait for the dependency's health check to pass. The application should still implement connection retries and recovery.

### Q5. What happens to PostgreSQL data when its container is removed?

If PostgreSQL data is stored in a named volume, removing the container does not normally remove that volume. A replacement container can mount the same volume and use the persisted database files. Removing the volume, for example with `docker compose down -v`, deletes that stored data.

### Q6. What happens if RabbitMQ crashes?

Docker may restart the container according to its restart policy. The application must also tolerate broker disconnections, reconnect, handle messages safely, and use durable queues/messages and appropriate acknowledgements for the delivery guarantees it requires. A restart policy alone does not guarantee no message loss.

### Q7. Is Docker Compose suitable for production?

It can be used to run production workloads in some environments, but it is not a full container orchestration platform. Larger distributed deployments may need scheduling, automated placement, scaling, service recovery, and rollout capabilities from an orchestrator such as Kubernetes.

### Q8. What is the difference between a named volume and a bind mount?

A named volume is managed by Docker and is well suited to persistent service data. A bind mount maps a specific host filesystem path into a container and is useful when the host needs direct access to files, such as source code during development.

### Q9. Does a running container mean the service is healthy?

No. Running describes the container's process state. Healthy means its configured health check is passing. A process can be running but unable to serve requests.

### Q10. Why use Mailpit?

Mailpit provides a local SMTP endpoint and inbox for development. We can test email generation and delivery flows without sending test messages to real external recipients.

## 12. Day 1 completion checklist

- [ ] Install and verify Git, Node.js, npm, Docker, and Docker Compose.
- [ ] Clone the MailForge repository.
- [ ] Create the planned monorepo directories.
- [ ] Add and validate `docker-compose.yml`.
- [ ] Start PostgreSQL, RabbitMQ, and Mailpit.
- [ ] Verify PostgreSQL accepts connections.
- [ ] Verify RabbitMQ responds to diagnostics and its management UI is accessible.
- [ ] Verify Mailpit's API/UI is accessible.
- [ ] Commit and push the infrastructure setup.

## Key takeaway

Docker Compose defines and manages MailForge's local infrastructure dependencies. It makes the development environment reproducible, but application-level reliability still has to be designed and implemented in MailForge itself.
