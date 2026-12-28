# Week 2 — Internal Mail and Mailbox

**Goal:** Extend the authenticated foundation into a working internal email system. Two MailForge users can send messages to each other, and each user sees the correct inbox, sent items, drafts, and trash without cross-account data leakage.

**Time budget:** ~20 hours, solo (about 3 hours/day across 6–7 days).

## Exit Criteria

- Database migrations create the mailbox, message, recipient, mailbox-entry, and thread structures with appropriate foreign keys, unique constraints, and indexes.
- An authenticated user can compose and send a message to one or more existing MailForge users.
- Sender and recipient mailbox views are created consistently; internal messages do not require SMTP.
- Inbox, Sent, Drafts, and Trash views return only records the authenticated user is allowed to access.
- Read/unread and starred state are persisted per mailbox entry.
- Listing endpoints use stable cursor pagination and do not duplicate or skip records under normal concurrent inserts.
- Repeating a send request with the same idempotency key does not create another message or mailbox copy.
- API and database tests cover authorization, validation, recipient resolution, pagination, and duplicate requests.

## Intentionally Out of Scope

- External SMTP sending or receiving (Week 3).
- RabbitMQ-based asynchronous delivery, transactional outbox, retries, and worker processes (Week 4).
- Attachments, object storage, Redis, OpenSearch, IMAP, and Kubernetes.
- Complex spam classification or public email-provider functionality.

## Daily Workflow

Repeat this loop for every task:

1. Write the expected behavior and invariants before coding.
2. Add a failing unit, API, or database integration test.
3. Implement the smallest correct change.
4. Test invalid input, authorization boundaries, duplicate requests, and relevant race conditions.
5. Commit the change and document important trade-offs in `docs/adr/` or the relevant plan note.

## Day-by-Day Plan

### Day 1 — Mailbox and Message Data Model (~3 hours)

**Tasks:**
- Inspect the Week 1 schema and migrations before changing anything.
- Design the tables/entities for mailboxes, messages, recipients, mailbox entries, and threads.
- Define ownership rules: a message is a shared logical record; each user's mailbox entry represents that user's view of it.
- Decide how To, Cc, and Bcc recipients are represented without leaking Bcc data.
- Add constraints for valid ownership and duplicate mailbox entries.
- Write an ADR or data-model note explaining the decisions.

**Done when:** The schema and invariants are reviewed and the first migration design is ready to implement.

### Day 2 — Migrations, Constraints, and Database Tests (~3 hours)

**Tasks:**
- Implement forward and rollback migrations for the Week 2 data model.
- Add foreign keys, uniqueness constraints, non-null constraints, and indexes based on query patterns.
- Add database tests for valid message creation, invalid references, duplicate mailbox entries, and rollback behavior.
- Verify migrations work from an empty database and from the current Week 1 schema.
- Avoid adding speculative indexes without a corresponding query.

**Done when:** Migrations run cleanly and database constraints prevent invalid relationships and duplicate mailbox views.

### Day 3 — Send Internal Message (~3 hours)

**Tasks:**
- Define the message-send API contract and validation rules.
- Implement recipient normalization and lookup against registered MailForge users.
- Implement sending within a database transaction: persist the message, recipients, sender's Sent entry, and recipient Inbox entries.
- Ensure the transaction either commits all required records or none.
- Return a stable message identifier and appropriate status.
- Add tests for one recipient, multiple recipients, unknown recipients, sender/recipient overlap, and transaction rollback.

**Done when:** User A can send an internal message to User B and both mailbox views reflect the same committed message correctly.

### Day 4 — Inbox, Sent, and Message Read APIs (~3 hours)

**Tasks:**
- Implement authenticated inbox and sent-list endpoints.
- Implement message-detail retrieval with authorization checks.
- Add per-mailbox read/unread and starred updates.
- Ensure Bcc visibility is restricted to the sender and the relevant recipient rules.
- Add tests proving User A cannot read or modify User B's mailbox entries.
- Check query plans for the most common mailbox reads.

**Done when:** Users can list and open their own messages, update their mailbox state, and cannot access another user's data.

### Day 5 — Drafts, Trash, Reply, and Forward (~3 hours)

**Tasks:**
- Implement draft creation, update, and retrieval without creating delivery/inbox entries prematurely.
- Implement trash as a mailbox-level state transition or folder move; document whether deletion is reversible.
- Implement reply and forward using clear message/thread relationships.
- Preserve sender/recipient semantics and avoid copying hidden Bcc recipients into replies or forwards.
- Add tests for editing drafts, sending a draft, restoring or permanently deleting according to the chosen policy, reply, and forward.

**Done when:** Drafts and basic message lifecycle operations work without corrupting the original message or another user's mailbox view.

### Day 6 — Idempotent Send and Cursor Pagination (~3 hours)

**Tasks:**
- Define an idempotency-key contract for message creation/send requests.
- Add a uniqueness constraint scoped to the authenticated sender and key.
- Make retries return the original result rather than inserting another message or mailbox entry.
- Implement cursor pagination using a deterministic order such as `created_at, id`.
- Validate malformed, stale, and tampered cursors.
- Test repeated requests, simultaneous requests with the same key, and inserts between page requests.

**Done when:** Retrying the same send operation is safe and mailbox pagination is stable under the documented ordering contract.

### Day 7 — Integration, UI, Documentation, and Review (~2 hours)

**Tasks:**
- Connect the Next.js client to compose, inbox, sent, drafts, and message-detail APIs.
- Add useful loading, empty, and error states; keep UI scope minimal.
- Run all lint, typecheck, unit, API, and database integration tests.
- Verify the complete User A → User B → reply flow using two separate accounts.
- Update README/quickstart and document API contracts and schema decisions.
- Review authorization and idempotency behavior before committing the milestone.

**Done when:** Two users can exchange internal mail through the application, and the Week 2 test suite passes.

## Week 2 Deliverables Checklist

- [ ] Mailbox/message/recipient/thread schema and migrations.
- [ ] Database constraints and indexes for mailbox integrity.
- [ ] Transactional internal-send operation.
- [ ] Inbox, Sent, Drafts, Trash, and message-detail APIs.
- [ ] Read/unread and starred mailbox state.
- [ ] Reply and forward support.
- [ ] Idempotency-key handling for send requests.
- [ ] Cursor pagination with deterministic ordering.
- [ ] Authorization tests proving mailbox isolation.
- [ ] Minimal working internal-mail UI.
- [ ] Updated README and design notes.

## What Comes Next — Week 3 Preview

Week 3 introduces SMTP interoperability in a controlled local environment: parse inbound SMTP messages, validate recipients, submit outbound messages to Mailpit, and learn the difference between SMTP envelope data and message headers.