# Week 5: Chaos lab

**Exit check:** 20 seeded runs pass an automatic checker against real processes.

## Day 1: Invariants and harness
- **Build:** Define: accepted IDs exist; deliveries finish; delivered ones reach the sink; no duplicate entries.
- **How:** `pnpm chaos --seed N --scenario X` uses a separate Compose project, records accepted IDs and writes a JSON result.
- **Test:** No-fault run.
- **Done when:** Baseline passes.

## Day 2: Process faults
- **Build:** Kill relay and worker.
- **How:** `SIGKILL` at seeded moments and at `CRASH_AT` points, then restart.
- **Test:** Each fault logged.
- **Done when:** Recovery without manual work.

## Day 3: Infrastructure faults
- **Build:** Restart PostgreSQL and RabbitMQ under load.
- **How:** Add reconnect with backoff. Measure time to drain.
- **Test:** Repeat several times.
- **Done when:** All processes reconnect.

## Day 4: Network and SMTP faults
- **Build:** Toxiproxy and a hostile fake SMTP server.
- **How:** Latency, reset, cut; 451, 550, hang, disconnect after DATA.
- **Test:** One scenario per fault.
- **Done when:** Each ends in the documented state.

## Day 5: Checker
- **Build:** Compare accepted file, database and sink.
- **How:** Count external duplicates and report them.
- **Test:** Delete a row on purpose: checker must fail.
- **Done when:** Missing, stuck and duplicate cases are caught.

## Day 6: Seeded campaign
- **Build:** Run 20 seeds, then combined faults.
- **How:** A seed fixes the fault schedule, not exact timing. Keep a bug journal: symptom, cause, fix.
- **Test:** Regression test per bug.
- **Done when:** All pass.

## Day 7: Report
- **Build:** `docs/reports/chaos.md`.
- **How:** Include assumptions: the database disk survives.
- **Test:** Short chaos job in CI.
- **Done when:** Someone else can rerun it.
