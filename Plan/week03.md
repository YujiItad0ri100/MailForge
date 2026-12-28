# Week 3: SMTP in and out

**Exit check:** Mail arrives over SMTP, can be sent to Mailpit, and relaying is refused.

## Day 1: Protocol study
- **Build:** Send one message to Mailpit by hand with `nc localhost 1025`.
- **How:** Learn envelope versus headers and 2xx, 4xx, 5xx. ADR: domain, size limit, timeouts, no relay.
- **Test:** Save the transcript.
- **Done when:** You can explain Bcc.

## Day 2: Inbound server
- **Build:** `apps/smtp-inbound` using `smtp-server` on port 2525.
- **How:** Disable AUTH and STARTTLS locally. In `onRcptTo` accept only known local mailboxes, else 550. Limit size and clients.
- **Test:** Unknown and foreign recipients refused.
- **Done when:** No relaying is possible.

## Day 3: MIME parsing
- **Build:** Parse with `mailparser`.
- **How:** Route by envelope, never by the From header. Over size: 552.
- **Test:** Fixtures: multipart, encoded subject, non-English, missing headers, broken input.
- **Done when:** Server survives every fixture.

## Day 4: Durable acceptance
- **Build:** Store message, raw MIME (`bytea` for now) and entries, then reply 250.
- **How:** Database failure: 451. `inbound_receipts UNIQUE(mailbox_id, sha256(raw))` makes a retried transaction safe. Thread by `In-Reply-To` within that mailbox only.
- **Test:** Stop PostgreSQL: never 250. Repeat: one entry.
- **Done when:** 250 always means committed.

## Day 5: Safe HTML
- **Build:** Sanitize and display HTML.
- **How:** DOMPurify plus a sandboxed iframe without scripts; block remote images.
- **Test:** Test script tags, event handlers, `javascript:` links.
- **Done when:** Nothing executes.

## Day 6: Outbound adapter
- **Build:** `MailTransport.send(envelope,message)` in `packages/core`, implemented with Nodemailer.
- **How:** Set connection, greeting and socket timeouts plus an overall deadline that closes the connection. Return accepted, temporary, permanent or unknown.
- **Test:** Fake SMTP server for each result, including hang and refusal.
- **Done when:** All four results are tested.

## Day 7: End to end
- **Build:** Scripts for inbound and outbound.
- **How:** Inbound to the web inbox; outbound to Mailpit.
- **Test:** Run from a clean start.
- **Done when:** Commands documented.
