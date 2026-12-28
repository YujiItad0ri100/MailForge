# Week 11 — Deployment, CI/CD, and Operations

**Goal:** Make MailForge deployable and operable on a Linux host or cloud environment using reproducible containers, a reverse proxy, automated checks, and documented recovery procedures.

**Time budget:** ~20 hours, solo.

## Exit Criteria
- Production-oriented Docker images build reproducibly and run as non-root where practical.
- NGINX routes HTTPS/API and WebSocket traffic correctly.
- Runtime configuration and secrets are supplied outside the repository.
- GitHub Actions runs lint, formatting, typecheck, unit, integration, and build checks.
- Liveness/readiness checks distinguish process health from dependency readiness.
- Deployment and rollback procedures are reproducible.
- PostgreSQL backup and restore are exercised in a non-production environment.
- Logs, metrics, traces, and health endpoints support basic diagnosis.

## Intentionally Out of Scope
- Kubernetes, multi-region deployment, and automatic horizontal scaling.
- Claiming high availability from a single-host deployment.
- Storing production secrets in source files or Docker images.
- Treating a successful backup command as proof of recoverability without a restore test.

## Day-by-Day Plan

### Day 1 — Deployment Design (~3 hours)
- Choose a target Linux host/cloud environment and document resource assumptions.
- Separate development Compose configuration from production runtime configuration.
- Define process boundaries for web, API, SMTP inbound, relay, worker, PostgreSQL, RabbitMQ, and MinIO.
- Define persistent volumes, network exposure, dependencies, and restart policies.
- Create a deployment diagram and threat-model exposed ports.
**Done when:** Target topology and assumptions are documented before infrastructure changes.

### Day 2 — Production Docker Images (~3 hours)
- Create multi-stage builds for applicable Node.js services.
- Install only runtime dependencies in final images.
- Run processes as non-root where feasible.
- Add .dockerignore, deterministic build inputs, and explicit health checks.
- Avoid embedding env files, credentials, or local data in images.
- Verify clean build and startup behavior.
**Done when:** Images build reproducibly without development secrets or unnecessary build artifacts.

### Day 3 — NGINX, TLS, and Network Boundaries (~3.5 hours)
- Configure NGINX as reverse proxy for web app and API.
- Configure WebSocket upgrade headers and proxy timeouts.
- Configure TLS using a certificate workflow appropriate to the host.
- Expose only required public ports; keep PostgreSQL, RabbitMQ, and MinIO private.
- Set request body limits, forwarding headers, and conservative timeouts.
- Test HTTPS, API routing, WebSocket upgrade, and invalid-host behavior.
**Done when:** Public traffic reaches intended endpoints and internal infrastructure is not publicly exposed.

### Day 4 — GitHub Actions CI (~3 hours)
- Add workflows for dependency installation, formatting, lint, typecheck, unit tests, and builds.
- Add PostgreSQL/RabbitMQ/MinIO integration services or Testcontainers where appropriate.
- Cache dependencies safely without caching secrets or mutable test state.
- Prevent deployment of unverified commits.
- Document local commands that match CI checks.
**Done when:** Pull requests/pushes trigger reproducible checks and failures block the pipeline.

### Day 5 — Health and Observability (~3 hours)
- Add liveness/readiness endpoints to long-running services.
- Check dependency readiness without causing health-check storms.
- Validate required environment variables at startup.
- Redact credentials, message bodies, and tokens from structured logs.
- Expose metrics for request latency, errors, queue depth/age, worker outcomes, and SMTP results.
- Verify trace propagation across API, relay, worker, and SMTP boundaries where supported.
**Done when:** Operators can distinguish a crashed process from an unavailable dependency and inspect basic service health.

### Day 6 — Deployment, Secrets, Backup, and Restore (~3 hours)
- Deploy a test/staging environment using documented steps.
- Configure secrets through the host's secret mechanism or protected deployment environment.
- Define PostgreSQL backup schedule, retention, encryption, and access control.
- Restore into an isolated database and verify schema plus representative application data.
- Document migration and rollback procedures, including incompatible schema-change risks.
- Test recovery from a failed deployment without deleting persistent data.
**Done when:** A deployment and database restore are completed and recorded with evidence.

### Day 7 — Runbooks and Release Check (~1.5 hours)
- Write runbooks for API, worker, RabbitMQ, PostgreSQL, MinIO, and deployment failures.
- Verify firewall rules, exposed ports, secret handling, and restart behavior.
- Run deployment smoke tests and full CI suite.
- Record host size, versions, limitations, and manual operational steps.
- Commit deployment configuration and runbooks without secrets.
**Done when:** Another developer can deploy, inspect, and recover the test environment using repository documentation.

## Deliverables
- [ ] Production-oriented Dockerfiles and image build checks.
- [ ] NGINX reverse proxy and WebSocket configuration.
- [ ] TLS and network exposure documentation.
- [ ] GitHub Actions CI pipeline.
- [ ] Health/readiness endpoints and configuration validation.
- [ ] Staging deployment procedure.
- [ ] PostgreSQL backup and verified restore procedure.
- [ ] Deployment, rollback, and incident runbooks.

## Week 12 Preview
Harden controlled external email interoperability with domain authentication, bounce processing, abuse controls, security review, and final end-to-end acceptance tests.
