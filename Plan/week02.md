# Week 2: Internal mail

**Exit check:** Two users exchange mail and cannot see anything else of each other's.

## Day 1: Data model
- **Build:** `threads`, `messages`, `recipients(message_id,address,role)`, `mailbox_entries(id,mailbox_id,message_id,kind,folder,previous_folder,is_read,is_starred,created_at)`, `drafts`, `idempotency_keys`.
- **How:** `UNIQUE(mailbox_id,message_id,kind)`; primary key `(user_id,key)` for idempotency with `request_hash` and `message_id`; index `(mailbox_id,folder,created_at DESC,id DESC)`.
- **Test:** Constraint tests.
- **Done when:** Schema ADR written.

## Day 2: Send
- **Build:** `POST /messages` with `Idempotency-Key`.
- **How:** One transaction: claim key, insert message, recipients, Sent entry and Inbox entries. Same key and hash returns the original; different hash returns 409. Unknown local address: 422.
- **Test:** 20 parallel identical requests make one message; forced failure leaves nothing.
- **Done when:** Send is atomic and idempotent.

## Day 3: List and read
- **Build:** `GET /messages`, `GET /messages/:entryId`, `PATCH` read and starred.
- **How:** Cursor on `(created_at,id)`. Hide Bcc from everyone but the sender and that Bcc recipient.
- **Test:** Foreign entry ID gives 404; new mail does not repeat rows across pages.
- **Done when:** Isolation tests pass.

## Day 4: Drafts
- **Build:** Draft CRUD and `POST /drafts/:id/send`.
- **How:** Updates carry `version`, stale returns 409. Sending deletes the draft in the same transaction.
- **Test:** Double send creates one message.
- **Done when:** Drafts cannot be silently overwritten.

## Day 5: Trash, reply, forward, threads
- **Build:** Trash, restore, delete own copy; reply, forward; `GET /threads/:id`.
- **How:** Reply keeps the thread and sets `In-Reply-To`; reply-all never includes hidden Bcc.
- **Test:** One user's delete does not affect the other.
- **Done when:** Thread view API is owner-scoped.

## Day 6: Web client
- **Build:** Folders, list, reading, thread view, compose, drafts, trash.
- **How:** One idempotency key per compose window, reused on retry. Loading, empty and error states.
- **Test:** Playwright: send, read, reply, delete.
- **Done when:** Two browsers can exchange mail.

## Day 7: Review
- **Build:** `docs/api.md`, `docs/data-model.md`.
- **How:** Run `EXPLAIN` on the list query.
- **Test:** Full suite.
- **Done when:** CI green and documents match code.
