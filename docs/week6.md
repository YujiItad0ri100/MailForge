# Week 6 — Flight Recorder and Observability

**Goal:** Make every message's journey diagnosable. Persist a durable delivery event history and connect application logs and traces so a developer can explain what happened to a message and why.

**Time budget:** ~20 hours, solo (about 3 hours/day across 6–7 days).

## Exit Criteria

- Delivery state transitions and important attempt events are persisted in an append-oriented event history.
- Events include stable message/delivery identifiers, event type, timestamp, and safe diagnostic metadata.
- A message detail/timeline view shows acceptance, queue publication, attempts, retries, and final outcomes.
- Structured logs include correlation identifiers without logging passwords, tokens, or sensitive message bodies.
- OpenTelemetry instrumentation connects API, relay, broker/worker processing where propagation is supported.
- Traces can be inspected locally in Jaeger or another chosen trace viewer.
- Observability failures do not break core mail persistence or delivery correctness.
- Documentation explains how to trace a message from API acceptance to final delivery state.

## Intentionally Out of Scope

- A full SIEM, enterprise log analytics platform, or complex alert-management system.
- Logging complete email bodies or secrets.
- Treating traces or WebSocket notifications as the source of truth; PostgreSQL remains authoritative.
- Adding Prometheus/Grafana unless the chosen minimal metrics workflow requires them.

## Day-by-Day Plan

### Day 1 — Event Taxonomy and Correlation Model (~3 hours)

**Tasks:**
- Define event types such as message_accepted, outbox_published, attempt_started, attempt_failed, retry_scheduled, outcome_unknown, delivered, bounced, and dead.
- Define required identifiers and timestamp semantics.
- Decide which metadata is safe to persist and which fields must be redacted.
- Add or refine database schema and indexes for message/delivery timeline queries.
- Document event ordering and how to interpret missing events after a crash.

**Done when:** The event taxonomy and correlation contract are documented and migration tests pass.

### Day 2 — Durable Delivery Event Recording (~3 hours)

**Tasks:**
- Record events in the same transaction as relevant state changes when possible.
- Ensure events are appended rather than silently overwritten.
- Add tests that state changes and corresponding events commit or roll back together.
- Make event creation idempotent where a retried operation could otherwise append duplicate business events.
- Define retention and pagination expectations for event history.

**Done when:** Important delivery transitions produce durable, queryable event records.

### Day 3 — Structured Logging Across Processes (~3 hours)

**Tasks:**
- Standardize JSON log fields across API, relay, SMTP adapter, and worker.
- Include request ID, message ID, delivery ID, attempt number, and worker/instance ID where relevant.
- Redact credentials, authorization headers, and message content.
- Ensure errors include useful context without exposing secrets or personal data unnecessarily.
- Add tests or checks for required fields and redaction.

**Done when:** A developer can correlate logs for one delivery across processes without searching by arbitrary text.

### Day 4 — OpenTelemetry Instrumentation (~3.5 hours)

**Tasks:**
- Add OpenTelemetry SDK and instrumentation to the relevant Node.js applications.
- Create spans around API acceptance, database operations, outbox publication, worker processing, and SMTP submission.
- Propagate trace context through message headers/properties where possible.
- Record useful attributes while avoiding personal or secret values.
- Add graceful shutdown and bounded exporter behavior.

**Done when:** A trace can be followed across the supported application boundaries.

### Day 5 — Local Trace Viewer and Failure Analysis (~3 hours)

**Tasks:**
- Add Jaeger or the selected trace backend to a local development profile.
- Configure the applications to export traces to it.
- Generate successful, retried, and failed deliveries.
- Inspect trace duration, error status, span relationships, and gaps.
- Verify tracing/exporter outage does not block message acceptance or worker progress.

**Done when:** Traces can be inspected locally and observability outages do not change mail correctness.

### Day 6 — Message Event Timeline UI/API (~3 hours)

**Tasks:**
- Implement a protected endpoint to query events for a message/delivery.
- Enforce mailbox ownership and hide sensitive metadata from unauthorized users.
- Build a simple timeline page showing timestamps, state, attempt count, and safe error summaries.
- Clearly distinguish remote SMTP acceptance from recipient inbox placement.
- Add authorization and event-order tests.

**Done when:** An authorized user/developer can inspect a message's lifecycle and understand its current state.

### Day 7 — Operational Documentation and Review (~1.5 hours)

**Tasks:**
- Write a troubleshooting guide for common delivery states and failure patterns.
- Document how to find a message by ID and correlate logs/traces/events.
- Add example traces/screenshots only when they contain no secrets or personal data.
- Run tests with tracing enabled and disabled.
- Record known observability gaps and commit the documentation.

**Done when:** A new contributor can diagnose a test delivery using the event timeline, logs, and traces.

## Week 6 Deliverables Checklist

- [ ] Durable event taxonomy and migration.
- [ ] Transactionally recorded delivery events.
- [ ] Correlation identifiers across services.
- [ ] Structured JSON logs and redaction.
- [ ] OpenTelemetry instrumentation.
- [ ] Local Jaeger/trace viewer integration.
- [ ] Protected message timeline API and UI.
- [ ] Observability-outage behavior tests.
- [ ] Troubleshooting and tracing documentation.

## What Comes Next — Week 7 Preview

Week 7 measures and improves the system under realistic load, scales worker concurrency, and adds PostgreSQL full-text search with query-plan and latency evidence.