# Week 12 — External Email Readiness and Final Acceptance

**Goal:** Harden the controlled external SMTP path and evaluate readiness for a limited real-world test. This week does not promise inbox placement or production deliverability; it establishes controls and evidence before broader exposure.

**Time budget:** ~20 hours, solo.

## Exit Criteria
- External SMTP is restricted to explicitly configured domains/accounts and cannot be abused as an open relay.
- DNS/MX lookup, SMTP TLS behavior, timeouts, and response classification are tested.
- SPF, DKIM, and DMARC configuration for a controlled domain is documented and validated where DNS access permits.
- Bounce and delivery-status processing is designed and tested with representative fixtures or a controlled provider.
- Rate limits, recipient restrictions, authentication, abuse logging, and alerts are reviewed.
- Security and dependency reviews have documented findings and remediation status.
- Final end-to-end and failure tests produce evidence for reliability claims.
- Documentation distinguishes remote SMTP acceptance, bounce, deferred, unknown outcome, and inbox placement.

## Intentionally Out of Scope
- Public multi-tenant email hosting or unrestricted outbound relay.
- Guaranteed inbox placement, reputation, or deliverability.
- Claiming SPF/DKIM/DMARC alone guarantees delivery.
- A custom spam classifier or cryptographic implementation.
- IMAP server implementation unless a later requirement justifies it.

## Day-by-Day Plan

### Day 1 — External SMTP Policy (~3 hours)
- Define who may send externally, from which verified domains, and under what limits.
- Define test-mode recipient/domain allowlists and production-mode safeguards.
- Review sender identity, envelope sender, From header, BCC, and bounce address handling.
- Define per-user/domain rate limits, message size limits, and concurrency bounds.
- Threat-model account takeover, spam bursts, recipient enumeration, open relay, and queue flooding.
**Done when:** External sending policy is documented and enforced by tests/configuration.

### Day 2 — DNS, MX, TLS, and SMTP Policy (~3 hours)
- Implement or verify MX lookup with bounded DNS timeouts and explicit failure classification.
- Validate SMTP connection, greeting, and socket timeouts and TLS certificate behavior.
- Define STARTTLS-required versus opportunistic TLS policy.
- Classify SMTP 2xx, 4xx, and 5xx responses without treating temporary failures as permanent bounces.
- Test malformed DNS, no MX, connection refusal, TLS failure, and slow servers.
**Done when:** Routing and failure classifications are deterministic and tested.

### Day 3 — SPF, DKIM, and DMARC (~3.5 hours)
- Document DNS records required for the controlled sending domain.
- Configure SPF to authorize only intended sending infrastructure/provider.
- Configure DKIM signing using a supported library or relay provider; keep private keys in a secret manager/environment.
- Publish a conservative DMARC policy appropriate to the test stage and define report handling.
- Validate alignment and record DNS evidence.
- Document reverse DNS and provider prerequisites outside application code.
**Done when:** Domain authentication is validated where DNS access exists; otherwise, blockers and exact setup steps are recorded.

### Day 4 — Bounce and Delivery-Status Processing (~3 hours)
- Study DSN/bounce formats and distinguish hard bounce, soft bounce, complaint, and delayed delivery.
- Define how inbound bounce messages map to deliveries using stable identifiers and envelope metadata.
- Add parsing fixtures and safe state transitions for bounce/deferred outcomes.
- Make repeated bounce events idempotent.
- Protect sensitive bounce content from unrelated mailbox users.
- Document provider webhook alternatives if direct DSN handling is not feasible.
**Done when:** Representative status events update the correct delivery state once and tests cover the flow.

### Day 5 — Abuse Controls and Security Review (~3 hours)
- Verify authenticated send authorization, recipient limits, per-account rate limits, and bounded queue admission.
- Verify inbound SMTP accepts only configured local recipients.
- Review session security, attachment authorization, validation, injection risks, and SQL parameterization.
- Check dependency vulnerabilities, container permissions, exposed ports, CORS/origin policy, and secret leakage.
- Add security events/alerts without logging message bodies.
- Record findings by severity and remediation status.
**Done when:** Critical/high findings are fixed or block release; abuse controls have automated tests.

### Day 6 — End-to-End and Failure Verification (~3 hours)
- Run register, authenticate, compose, attach (if enabled), internal delivery, search, notification, and event-timeline flows.
- Run controlled inbound/outbound SMTP tests with Mailpit and, only if permitted, a controlled external domain.
- Re-run worker/relay crash, broker outage, database restart, object-store failure, duplicate event, and SMTP outcome-unknown scenarios.
- Compare accepted IDs with database state and controlled sink/provider evidence.
- Re-run load tests and record P50/P95/P99, throughput, queue age, and error rates with environment details.
- Verify backup restore and deployment smoke tests.
**Done when:** Acceptance tests pass or each failure is documented with evidence, impact, and release-blocking decision.

### Day 7 — Documentation and Release Decision (~1.5 hours)
- Update README, technology guide, diagrams, API docs, ADRs, and runbooks.
- Publish test, chaos, security, and benchmark summaries with reproducible commands.
- State exact reliability guarantees and assumptions; retain at-least-once external SMTP semantics.
- Document limitations, deferred features, and production prerequisites.
- Review repository status, commit verified changes, and tag only if exit criteria are met.
- Write a retrospective covering architecture decisions, incidents, and next priorities.
**Done when:** A reviewer can run the project, reproduce key tests, understand architecture, and distinguish verified behavior from future work.

## Deliverables
- [ ] External SMTP policy and open-relay prevention tests.
- [ ] MX/DNS/TLS behavior and response-classification tests.
- [ ] SPF/DKIM/DMARC setup and validation notes.
- [ ] Bounce/DSN parsing and idempotent state updates.
- [ ] Rate limiting and abuse-control tests.
- [ ] Security review with remediation status.
- [ ] Final end-to-end, chaos, and performance evidence.
- [ ] Updated README, architecture, ADRs, and runbooks.
- [ ] Final limitations and release decision.

## Project Completion
MailForge is complete as a 12-week engineering prototype only when the implemented system—not merely these documents—passes its documented acceptance tests. PostgreSQL remains the source of truth for accepted work, internal effects are idempotent, and external SMTP delivery remains at-least-once. Remote SMTP acceptance does not prove inbox placement, and no exactly-once external delivery guarantee is claimed.
