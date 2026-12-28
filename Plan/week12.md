# Week 12: Real-time updates

**Exit check:** Open inboxes update on all devices with several API instances.

## Day 1: Design
- **Build:** Events carry IDs; clients refetch.
- **How:** `notifications` rows written with the change.
- **Test:** Review.
- **Done when:** ADR written.

## Day 2: Publish
- **Build:** Relay to a fanout exchange.
- **How:** Each API instance has a temporary queue.
- **Test:** Two instances receive.
- **Done when:** Changes from worker and SMTP arrive.

## Day 3: Gateway
- **Build:** NestJS `ws` gateway.
- **How:** Cookie auth and `Origin` check at upgrade; heartbeat; limits; close on logout.
- **Test:** Unauthorized rejected.
- **Done when:** Only own events.

## Day 4: Client
- **Build:** Reconnect with backoff.
- **How:** Refetch folder and counts after reconnect.
- **Test:** Offline then online.
- **Done when:** Nothing missed visibly.

## Day 5: Sync
- **Build:** Read, star, folder, delivery state.
- **How:** Use it on the demo page too.
- **Test:** Two browsers.
- **Done when:** Consistent.

## Day 6: Failure
- **Build:** Kill an API instance, restart RabbitMQ.
- **How:** Load test many sockets.
- **Test:** Measure.
- **Done when:** Clients recover.

## Day 7: Document
- **Build:** Events are hints; database is truth.
- **How:** Update diagrams.
- **Test:** Suite.
- **Done when:** Committed.
