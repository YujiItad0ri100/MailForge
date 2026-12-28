# Week 4: Reliable delivery

**Exit check:** Killing the relay or worker anywhere never loses accepted external mail.

## Day 1: State machine
- **Build:** `deliveries(id,message_id,recipient,state,attempts,next_attempt_at,lease_owner,lease_expires_at,last_enqueued_at,created_at)`, `outbox`, `delivery_events`.
- **How:** States queued, sending, delivered, bounced, dead. Put transitions in pure functions in `packages/core`. Unique `(message_id,recipient)`.
- **Test:** Table-driven tests of every allowed and forbidden transition.
- **Done when:** Only listed transitions exist.

## Day 2: Transactional outbox
- **Build:** Send transaction also writes deliveries, outbox rows and events.
- **How:** Allow external recipients on test domains only. Return success after commit.
- **Test:** Forced rollback leaves no rows.
- **Done when:** Accepted mail always has a delivery.

## Day 3: Relay
- **Build:** Publish outbox rows to RabbitMQ.
- **How:** `FOR UPDATE SKIP LOCKED`, durable quorum queue, persistent messages, confirm channel; set `published_at` after confirm. Hide the broker behind a `Queue` interface.
- **Test:** Stop RabbitMQ: rows wait, then drain.
- **Done when:** Duplicate publication is possible and harmless.

## Day 4: Worker
- **Build:** Claim, send, record, ack.
- **How:** Claim with one `UPDATE ... RETURNING` for a due `queued` row or an expired `sending` row; increment attempts. Reuse `Message-ID`. Save only `WHERE lease_owner=$me`. Ack after commit. Send deadline shorter than lease.
- **Test:** Two workers with the same job: one send while the lease is active.
- **Done when:** Worker depends only on `Clock`, `Queue`, `MailTransport` and the database.

## Day 5: Sweeper and retries
- **Build:** Every 15 s, re-enqueue due and expired deliveries.
- **How:** Skip those enqueued within 60 s. Temporary: exponential backoff with jitter. Permanent: bounced. At 8 attempts, including crashed ones: dead. Add a replay command. Unparsable jobs go to a dead-letter queue.
- **Test:** Kill a worker mid-send; purge the queue. Everything still finishes.
- **Done when:** No delivery can stay stuck.

## Day 6: Crash windows
- **Build:** `CRASH_AT`: after publish, before send, after send, before ack.
- **How:** Refuse to start with it outside test mode. An expired attempt with no result is logged `outcome_unknown`.
- **Test:** One test per point.
- **Done when:** You see the possible duplicate after send.

## Day 7: Document
- **Build:** ADRs for outbox, leases, at-least-once.
- **How:** Sequence diagrams; delivery state in Sent view.
- **Test:** Full suite.
- **Done when:** You can explain each crash window aloud.
