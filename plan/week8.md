# Week 8 — Finalization, Demo, and Engineering Review

**Goal:** Turn MailForge into a reproducible, well-documented engineering project that another developer can run, inspect, test, and understand. Demonstrate the architecture and its failure behavior with evidence rather than unsupported guarantees.

**Time budget:** ~20 hours, solo (about 3 hours/day across 6–7 days).

## Exit Criteria

- A fresh clone can start the documented local environment and run migrations, tests, and the application using the README.
- The project has current architecture, data-flow, message-lifecycle, and deployment diagrams.
- A short demo demonstrates registration, internal mail, SMTP testing, asynchronous delivery, retries, and the message event timeline.
- At least one failure scenario is demonstrated and its recovery is explained using database state, queue behavior, and logs/traces.
- Security review covers authentication, authorization, validation, secrets, SMTP relay restrictions, and sensitive-data logging.
- Benchmark and chaos-test reports include methodology, environment, outcomes, and limitations.
- Known limitations and future work are documented.
- The repository has a clear setup path, useful scripts, and clean project status.

## Reliability Claims to State Precisely

- **Database durability:** Accepted work is durable once the required PostgreSQL transaction commits, assuming the database storage survives.
- **Broker durability:** RabbitMQ helps transport work but is not the source of truth; unpublished intent remains in PostgreSQL outbox rows.
- **Internal idempotency:** Duplicate jobs should not create duplicate mailbox entries or repeat internal business effects.
- **External delivery:** SMTP sending is at-least-once from MailForge's perspective. A crash or timeout after the remote server accepts a message but before MailForge records the result can lead to a duplicate retry.
- **No exactly-once claim:** Do not claim exactly-once external email delivery or guaranteed inbox placement.

## Intentionally Out of Scope

- Adding major new product features during the finalization week.
- Kubernetes, public multi-tenant email hosting, production deliverability guarantees, and multi-region disaster recovery.
- Hiding benchmark failures or known reliability limitations.

## Day-by-Day Plan

### Day 1 — Fresh-Clone Reproducibility (~3 hours)

**Tasks:**
- Clone the repository into a clean directory or temporary environment.
- Follow only the documented README commands.
- Verify environment setup, Docker Compose services, migrations, seed/test setup, and application startup.
- Identify undocumented manual steps and remove them or document them explicitly.
- Verify no secrets or machine-specific paths are required.

**Done when:** A clean clone can start the core system and run the documented tests without relying on hidden local state.

### Day 2 — Architecture and Data-Flow Documentation (~3 hours)

**Tasks:**
- Update the high-level component diagram to match the implementation.
- Document API, SMTP inbound, outbox relay, RabbitMQ, worker, PostgreSQL, and Mailpit boundaries.
- Add sequence diagrams for internal sending, inbound SMTP acceptance, outbound SMTP submission, retries, and recovery.
- Update schema/entity documentation and key constraints.
- Ensure diagrams describe current behavior rather than future aspirations.

**Done when:** The architecture documentation accurately matches the running code.

### Day 3 — Demo Scenario and Walkthrough (~3 hours)

**Tasks:**
- Prepare two test users and a deterministic sample message flow.
- Demonstrate registration/login, internal send, inbox/sent views, and read state.
- Demonstrate inbound/outbound SMTP using Mailpit where configured.
- Demonstrate delivery attempts and message event timeline.
- Record a concise demo or prepare a repeatable live demo script.
- Remove secrets, tokens, and personal data from all demo material.

**Done when:** The complete happy path can be demonstrated from a clean environment.

### Day 4 — Failure Demonstration and Reliability Evidence (~3.5 hours)

**Tasks:**
- Select a reproducible relay or worker crash scenario from the chaos lab.
- Demonstrate what is committed in PostgreSQL before the crash and what remains pending.
- Restart the failed component and show recovery.
- Show how duplicate queue publication/redelivery is handled internally.
- Demonstrate or explain the external SMTP outcome-unknown window and at-least-once semantics.
- Link the demonstration to test output, event history, and logs/traces.

**Done when:** At least one important failure and recovery path is demonstrated with evidence and no overstated guarantee.

### Day 5 — Security and Operational Review (~3 hours)

**Tasks:**
- Review authentication/session handling and password hashing.
- Review mailbox and attachment authorization boundaries (attachments only if implemented).
- Check input validation, SQL parameterization, rate limits, SMTP recipient restrictions, and open-relay prevention.
- Search logs and repository history for accidental secrets or sensitive data.
- Review dependency vulnerabilities and container/runtime configuration.
- Document backup, restore, migration, and rollback expectations.

**Done when:** A security checklist is completed and important findings are fixed or documented as blockers.

### Day 6 — Final Tests, Benchmarks, and Documentation Polish (~3 hours)

**Tasks:**
- Run lint, formatting checks, typecheck, unit tests, API tests, database tests, integration tests, and chaos tests.
- Re-run the documented performance workload and verify report values.
- Update known limitations, trade-offs, and future work.
- Verify all examples and commands in documentation are current.
- Ensure no test depends on execution order or undocumented local state.

**Done when:** The documented verification suite passes or every remaining failure is clearly recorded with its impact.

### Day 7 — Release Review and Project Handoff (~1.5 hours)

**Tasks:**
- Review the repository structure and remove only confirmed dead scaffolding.
- Ensure README links to setup, architecture, ADRs, benchmark results, and demo material.
- Prepare a concise project summary describing the problem, architecture, engineering challenges, and measured outcomes.
- Review commit history and ensure changes are committed.
- Tag a milestone release if the repository is ready; do not tag an unstable state.
- Write a final retrospective covering what worked, what failed, and what should be improved next.

**Done when:** A stranger can clone, run, test, demo, and understand MailForge's guarantees and limitations.

## Week 8 Deliverables Checklist

- [ ] Verified clean-clone quickstart.
- [ ] Accurate architecture and sequence diagrams.
- [ ] Updated schema/API documentation.
- [ ] Repeatable happy-path demo.
- [ ] Reproducible failure/recovery demonstration.
- [ ] Security and operational review.
- [ ] Final benchmark and chaos reports.
- [ ] Known limitations and future-work document.
- [ ] Clean repository and reviewed commit history.
- [ ] Final project summary and retrospective.

## Project Completion

At the end of Week 8, MailForge should be a demonstrable email platform prototype with a clear internal-mail path, controlled SMTP interoperability, durable asynchronous processing, tested recovery behavior, an observable delivery lifecycle, and measured performance. Its claims must remain bounded by the tests and infrastructure assumptions actually verified.