# Week 4 — Reliable Asynchronous Delivery

**Goal:** Make accepted mail survive process and broker failures. PostgreSQL remains the source of truth; RabbitMQ transports work notifications. Internal processing is idempotent, while external SMTP delivery is honestly at-least-once.

**Time budget:** ~20 hours, solo (about 3 hours/day across 6–7 days).

## Exit Criteria

- A message and its delivery intent/outbox event are committed in one PostgreSQL transaction.
- The outbox relay publishes persistent messages to durable RabbitMQ queues and uses publisher confirms.
- The relay marks an outbox row published only after broker confirmation.
- Workers claim due deliveries safely using database state/leases and process duplicate jobs idempotently.
- Workers acknowledge queue messages only after the corresponding database outcome is committed.
- Temporary failures are retried with bounded exponential backoff and jitter; permanent failures are recorded as bounced/failed.
- Exhausted deliveries are moved to a dead-letter/manual-replay state with enough context to diagnose them.
- Crash tests demonstrate recovery after relay or worker restarts without losing accepted mail or duplicating internal mailbox effects.
- Documentation explicitly avoids claiming exactly-once external SMTP delivery.

## Core Reliability Invariants

1. Never acknowledge API/SMTP acceptance before the database transaction commits.
2. Never mark an outbox row published before RabbitMQ confirms publication.
3. Never ACK a worker message before its database outcome commits.
4. Use unique constraints and idempotency keys for business effects.
5. An SMTP timeout after transmission can mean the remote server accepted the mail; a retry may produce an external duplicate. Record this uncertainty honestly.

## Intentionally Out of Scope

- Distributed consensus, Kafka, Kubernetes, Redis, and multi-region replication.
- Exactly-once external delivery (not achievable by MailForge alone over ordinary SMTP).
- Sophisticated scheduling or operator dashboards (later weeks).

## Day-by-Day Plan

### Day 1 — Delivery State Machine and Outbox Schema (~3 hours)

**Tasks:**
- Define delivery states and allowed transitions: queued, processing/sending, delivered, retry scheduled, bounced/failed, and dead.
- Add outbox and delivery-attempt/event tables or equivalent structures.
- Add lease owner, lease expiration, attempt count, and next-attempt timestamp fields where appropriate.
- Add uniqueness constraints for one delivery per message/recipient and stable event identity.
- Write an ADR for the transactional outbox and state machine.

**Done when:** State transitions, invariants, and database constraints are documented and migrations pass.

### Day 2 — Transactional Outbox on Message Acceptance (~3 hours)

**Tasks:**
- Update message acceptance so messages, recipients, mailbox changes, deliveries, and outbox rows are written in one transaction.
- Ensure the API returns success only after commit.
- Make repeated client requests safe using the Week 2 idempotency contract.
- Add tests for rollback and process failure before/after commit.
- Verify internal recipients still get mailbox entries transactionally.

**Done when:** A committed accepted message always has its corresponding delivery intent in PostgreSQL.

### Day 3 — Outbox Relay and Publisher Confirms (~3 hours)

**Tasks:**
- Implement `apps/outbox-relay` to claim unpublished rows with `FOR UPDATE SKIP LOCKED`.
- Publish persistent messages to a durable exchange/queue using stable event IDs.
- Enable publisher confirms and mark rows published only after confirmation.
- Handle duplicate publish after a crash between broker confirmation and database update.
- Add integration tests for RabbitMQ restart and relay crash at each boundary.

**Done when:** Pending outbox rows are eventually published, and duplicate publication is safe.

### Day 4 — Worker Claiming, Leases, and Acknowledgements (~3.5 hours)

**Tasks:**
- Implement `apps/worker` as a separately runnable process.
- Claim a delivery with an atomic conditional update so only one valid worker owns the lease.
- Configure prefetch and manual acknowledgements.
- Record attempt-start events before the external side effect.
- Save the result only when the worker still owns the lease.
- ACK only after the database commit; reject/requeue according to explicit failure policy.

**Done when:** Duplicate jobs and competing workers cannot create duplicate internal mailbox entries, and uncommitted work is not acknowledged.

### Day 5 — Retry Scheduling and Dead-Letter Handling (~3 hours)

**Tasks:**
- Classify temporary failures (network issues and SMTP 4xx) versus permanent failures (SMTP 5xx and validation errors).
- Implement bounded exponential backoff with jitter and maximum attempts.
- Schedule due retries via database state and outbox events.
- Move exhausted attempts to a dead-letter/manual-replay state.
- Preserve the same Message-ID across retries.
- Test backoff calculation, retry limits, permanent failure, and replay.

**Done when:** Transient failures retry safely, permanent failures stop retrying, and exhausted work remains inspectable.

### Day 6 — Crash Windows and Outcome-Unknown Semantics (~3 hours)

**Tasks:**
- Add test-only crash injection points before publish, after publish-before-mark, before send, after send-before-save, and before ACK.
- Simulate a worker dying after a remote SMTP server accepts a message but before MailForge records success.
- Record the uncertain outcome and define the retry behavior.
- Ensure database leases expire and stale workers cannot overwrite newer state.
- Verify external duplicate risk is surfaced rather than hidden.

**Done when:** Each critical crash window has a reproducible test and an explicit recovery explanation.

### Day 7 — Recovery Verification and Documentation (~1.5 hours)

**Tasks:**
- Restart PostgreSQL, RabbitMQ, relay, and worker independently during test runs.
- Verify accepted messages remain represented by database rows and are eventually delivered, bounced, or dead-lettered.
- Verify internal mailbox items remain unique.
- Run all tests and inspect delivery event history.
- Document durability assumptions, retry policy, queue configuration, and external at-least-once semantics.

**Done when:** Reliability tests pass and the recovery model can be explained from the database and queue behavior.

## Week 4 Deliverables Checklist

- [ ] Delivery state machine and migrations.
- [ ] Transactional outbox.
- [ ] Outbox relay with `SKIP LOCKED` and publisher confirms.
- [ ] Durable RabbitMQ exchange/queue configuration.
- [ ] Worker with atomic claims, leases, and manual ACK.
- [ ] Idempotent internal processing.
- [ ] Retry scheduler with bounded backoff and jitter.
- [ ] Dead-letter/manual replay support.
- [ ] Crash injection tests for critical failure windows.
- [ ] Documentation of outcome-unknown and at-least-once external delivery.

## What Comes Next — Week 5 Preview

Week 5 builds a chaos lab that deliberately kills processes, restarts infrastructure, and injects network faults, then checks whether accepted messages and mailbox invariants survive.