# Week 10 — Real-Time Mailbox Notifications

**Goal:** Deliver low-latency mailbox notifications without making WebSockets a source of truth. Reconnecting clients recover by fetching authoritative state from the API.

**Time budget:** ~20 hours, solo.

## Exit Criteria
- WebSocket connections authenticate using the established session/token mechanism.
- A connection subscribes only to mailboxes the authenticated user may access.
- Notifications are emitted only after the relevant database transaction commits.
- Events contain minimal metadata and do not leak message bodies, BCC recipients, or private mailbox details.
- Clients reconnect with bounded backoff and refetch authoritative state.
- Duplicate, delayed, and missed notifications cannot corrupt mailbox state.
- Tests cover authorization, disconnects, reconnects, ordering, and multiple sessions.

## Intentionally Out of Scope
- Durable or exactly-once WebSocket delivery.
- A large-scale distributed pub/sub platform.
- Redis Pub/Sub unless multi-instance deployment proves it necessary and loss semantics are handled.
- Presence and typing indicators.

## Day-by-Day Plan

### Day 1 — Event Contract (~3 hours)
- Define events such as message_created, message_updated, message_moved, and delivery_state_changed.
- Define stable event IDs, schema version, mailbox ID, aggregate ID, and committed timestamp.
- Specify privacy rules for sender and recipient events.
- Define notifications as hints; REST/API reads remain authoritative.
- Choose reconnect recovery: cursor-based replay if durable events exist, otherwise refetch mailbox state.
**Done when:** Event schemas, privacy rules, and consistency behavior are documented.

### Day 2 — Authenticated Gateway (~3 hours)
- Add a NestJS WebSocket gateway.
- Authenticate during connection establishment; reject invalid, expired, or revoked credentials.
- Validate origin and configure connection limits/timeouts.
- Associate connections with authenticated principals, not client-supplied user IDs.
- Log lifecycle events without recording tokens or sensitive payloads.
**Done when:** Authenticated clients connect and unauthenticated clients are rejected by tests.

### Day 3 — Subscription Authorization (~3 hours)
- Implement subscribe/unsubscribe operations for mailbox channels.
- Derive allowed mailbox IDs from the authenticated principal and database checks.
- Reject subscriptions to another user's mailbox.
- Handle session expiry and authorization changes for active connections.
- Test multiple users, tabs, and revoked access.
**Done when:** Users receive events only for authorized mailboxes.

### Day 4 — Publish After Commit (~3.5 hours)
- Identify transaction boundaries that create or update mailbox state.
- Publish only after commit.
- Use an after-commit mechanism or durable event/outbox integration where a crash must not silently suppress an important notification.
- Ensure notification failure does not roll back committed mail.
- Define recovery when a notification is missed.
**Done when:** Rolled-back data emits no event and committed state remains discoverable after notification failure.

### Day 5 — Frontend Reconnect (~3 hours)
- Add a WebSocket client lifecycle to Next.js.
- Implement bounded exponential reconnect backoff and connection status.
- On reconnect, refetch inbox counts and the active mailbox page.
- Deduplicate repeated event IDs; do not rely on event arrival order for correctness.
- Close connections on logout, token expiry, and tab teardown.
**Done when:** Clients recover correct mailbox state after network interruption without a manual page reload.

### Day 6 — Integration and Adversarial Tests (~3 hours)
- Test rollback, disconnect, missed event, duplicate event, delayed event, and reconnect.
- Test multiple users and concurrent sessions.
- Verify no message body or BCC data leaks in payloads.
- Test server restart and document reconnect/refetch behavior.
- Measure notification latency under a repeatable modest workload.
**Done when:** Realtime tests pass and state remains correct when notifications are delayed or lost.

### Day 7 — Documentation and Verification (~1.5 hours)
- Document event schemas, authorization, reconnect, and consistency guarantees.
- Update architecture and sequence diagrams.
- Run lint, typecheck, unit, API, and browser tests.
- Record measured latency and workload.
- Commit implementation and known limitations.
**Done when:** Another developer can explain why WebSockets are not durable mailbox state and reproduce the tests.

## Deliverables
- [ ] WebSocket event contract and privacy rules.
- [ ] Authenticated NestJS gateway.
- [ ] Mailbox subscription authorization.
- [ ] Publish-after-commit integration.
- [ ] Frontend reconnect and refetch behavior.
- [ ] Duplicate/missed/delayed event tests.
- [ ] Updated diagrams and operational notes.

## Week 11 Preview
Make MailForge deployable with hardened containers, NGINX, CI/CD, health checks, secrets, backups, and recovery procedures.
