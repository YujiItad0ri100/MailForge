# Week 5 — Chaos Engineering and Reliability Verification

**Goal:** Turn MailForge's reliability claims into repeatable experiments. Introduce controlled fault injection and an invariant checker that compares accepted messages, database state, mailbox entries, and the Mailpit sink.

**Time budget:** ~20 hours, solo (about 3 hours/day across 6–7 days).

## Exit Criteria

- A `chaos/` test harness can run deterministic scenarios against isolated test infrastructure.
- Faults can be injected at important relay and worker crash boundaries.
- Toxiproxy or an equivalent controlled mechanism can add latency, reset connections, or cut network paths.
- Tests can restart PostgreSQL and RabbitMQ and verify recovery.
- A checker compares accepted message IDs against database state, final delivery states, and Mailpit observations.
- The checker detects missing accepted messages, duplicate internal mailbox entries, unresolved work, and external duplicate observations.
- At least 20 seeded fault-injection runs pass, with seeds and outcomes recorded.
- Test-only fault controls cannot accidentally be enabled in normal runtime configuration.

## Intentionally Out of Scope

- Random uncontrolled production fault injection.
- Kubernetes, multi-region recovery, and physical disk-loss guarantees.
- Hiding or suppressing duplicate external deliveries; report them explicitly.
- Claiming no loss if the database disk itself is permanently destroyed without backup/replication.

## Day-by-Day Plan

### Day 1 — Define Invariants and Build the Test Harness (~3 hours)

**Tasks:**
- Write machine-checkable invariants for accepted IDs, delivery states, mailbox uniqueness, and external sink observations.
- Create isolated test configuration and deterministic test-data generation.
- Create a command that starts a scenario, captures logs/results, and cleans up safely.
- Define a structured result format containing seed, scenario, timestamps, and failures.
- Ensure scenarios never target production resources.

**Done when:** A minimal chaos test can run against isolated services and report invariant results.

### Day 2 — Crash Injection in Relay and Worker (~3 hours)

**Tasks:**
- Add test-only crash points at the boundaries documented in Week 4.
- Include crashes before and after broker publication, before and after SMTP send, before database save, and before queue ACK.
- Gate crash hooks behind an explicit test environment flag.
- Add tests proving crash hooks are disabled in normal runtime mode.
- Capture the delivery ID and crash point for every injected failure.

**Done when:** Each critical process boundary can be failed deterministically without changing production behavior.

### Day 3 — Infrastructure Restart Scenarios (~3 hours)

**Tasks:**
- Add repeatable scenarios for RabbitMQ restart, PostgreSQL restart, relay restart, and worker restart.
- Verify outbox rows remain pending through broker outages.
- Verify unacknowledged work becomes available again after worker termination.
- Verify workers do not ACK work when PostgreSQL writes fail.
- Measure recovery time from service restoration to queue drain.

**Done when:** Independent infrastructure restarts recover without missing accepted database records.

### Day 4 — Network Fault Injection with Toxiproxy (~3 hours)

**Tasks:**
- Add Toxiproxy to the test-only Compose profile or an isolated test setup.
- Inject latency, connection reset, timeout, and temporary disconnection between relevant components.
- Use bounded timeouts and avoid tests that hang indefinitely.
- Verify timeout outcomes are classified correctly, including uncertain SMTP outcomes.
- Record fault parameters in test output.

**Done when:** Network faults are reproducible and the system recovers according to documented retry behavior.

### Day 5 — Invariant Checker (~3.5 hours)

**Tasks:**
- Build a checker that reads the scenario's accepted-ID log and compares it with PostgreSQL.
- Verify every accepted message exists and its deliveries reach delivered, bounced, or dead within the scenario time limit.
- Verify internal mailbox uniqueness and expected recipient visibility.
- Compare deliveries marked externally delivered with Mailpit's observed message IDs.
- Count duplicate sink observations rather than discarding them.
- Output actionable failure details.

**Done when:** The checker catches deliberately introduced missing records, duplicate mailbox entries, and inconsistent delivery states.

### Day 6 — Seeded Runs and Combined Faults (~3 hours)

**Tasks:**
- Run at least 20 seeded scenarios with one fault at a time.
- Add a smaller set of combined fault scenarios after isolated cases are stable.
- Store seeds and summarized outcomes so failures are reproducible.
- Fix reliability bugs, not checker expectations, when real invariants fail.
- Add regression tests for every discovered defect.

**Done when:** At least 20 seeded runs pass and any failure can be reproduced from its seed and scenario definition.

### Day 7 — Reliability Report and Runbook (~1.5 hours)

**Tasks:**
- Write a report with scenarios, seeds, pass/fail counts, recovery times, and known limitations.
- Explain which guarantees were tested and which assumptions remain (especially database disk survival).
- Document how to execute and safely disable chaos tests.
- Run the normal test suite after chaos testing.
- Commit the harness and report.

**Done when:** Another developer can run the chaos suite and understand what the results do—and do not—prove.

## Week 5 Deliverables Checklist

- [ ] Written, machine-checkable reliability invariants.
- [ ] Isolated chaos test harness.
- [ ] Test-only crash injection points.
- [ ] PostgreSQL and RabbitMQ restart scenarios.
- [ ] Toxiproxy network fault scenarios.
- [ ] Accepted-message and delivery invariant checker.
- [ ] External duplicate observation reporting.
- [ ] At least 20 reproducible seeded runs.
- [ ] Regression tests for discovered bugs.
- [ ] Reliability report and runbook.

## What Comes Next — Week 6 Preview

Week 6 makes each message's history explainable through a delivery event timeline, structured logs, and distributed traces using OpenTelemetry and Jaeger.