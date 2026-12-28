# Week 8: Flight recorder and tracing

**Exit check:** Any message's history can be explained.

## Day 1: Events
- **Build:** Define accepted, published, attempt_started, attempt_failed, retry_scheduled, outcome_unknown, delivered, bounced, dead, replayed.
- **How:** Safe metadata only; index `(delivery_id,id)`.
- **Test:** Schema test.
- **Done when:** `docs/events.md` written.

## Day 2: Record
- **Build:** Write events with each state change.
- **How:** Same transaction.
- **Test:** Rollback removes both.
- **Done when:** No state change without an event.

## Day 3: Logs
- **Build:** `pino` JSON logs.
- **How:** Request, message, delivery, attempt, instance IDs; redact secrets, addresses, bodies.
- **Test:** Redaction test.
- **Done when:** One ID finds the story.

## Day 4: Tracing
- **Build:** OpenTelemetry in all services.
- **How:** Store `traceparent` in the outbox row and forward it in queue headers.
- **Test:** Inspect spans.
- **Done when:** One trace spans API to worker.

## Day 5: Jaeger
- **Build:** Add to Compose.
- **How:** Keep export non-blocking.
- **Test:** Stop Jaeger while sending.
- **Done when:** Mail still flows.

## Day 6: Timeline
- **Build:** API and page, sender only.
- **How:** Say 'accepted by remote server', not 'in inbox'.
- **Test:** Authorization tests.
- **Done when:** Retries are visible.

## Day 7: Runbook
- **Build:** Stuck, dead, bounced, duplicate.
- **How:** Use event, log and trace IDs.
- **Test:** Diagnose an injected fault.
- **Done when:** The runbook works.
