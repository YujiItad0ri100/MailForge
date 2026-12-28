# Week 14: External email

**Exit check:** A controlled message goes to and from an outside provider.

## Day 1: Domain and policy
- **Build:** Get a domain; check port 25 or choose a relay provider.
- **How:** Invite-only, recipient allowlist, daily limits, outbound kill switch.
- **Test:** Limit tests.
- **Done when:** Cannot be abused easily.

## Day 2: DNS
- **Build:** A, MX, SPF, PTR where possible.
- **How:** Follow relay records if used.
- **Test:** Check with `dig`.
- **Done when:** Records resolve.

## Day 3: DKIM and DMARC
- **Build:** Sign mail; start DMARC at `p=none`.
- **How:** Nodemailer `dkim` or the relay's signing.
- **Test:** Inspect received headers.
- **Done when:** Checks pass.

## Day 4: Routing and TLS
- **Build:** MX by priority, address fallback when no MX, bounce on null MX, STARTTLS.
- **How:** Block private and loopback targets.
- **Test:** Fake resolver tests.
- **Done when:** Routing correct.

## Day 5: Inbound
- **Build:** Port 25 with certificate; SPF, DKIM, DMARC with `mailauth`.
- **How:** Store the results and warn the user in the UI on failure.
- **Test:** Send from outside; try relaying.
- **Done when:** Arrives; relay refused.

## Day 6: Bounces
- **Build:** Notify sender of bounced or dead mail; parse delivery reports.
- **How:** Never reply to a bounce; repeats are harmless.
- **Test:** Bad address.
- **Done when:** One notice.

## Day 7: Record
- **Build:** Delivered, spam or blocked.
- **How:** No deliverability promises.
- **Test:** Repeat a few sends.
- **Done when:** Report written.
