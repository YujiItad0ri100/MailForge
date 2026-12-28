# Week 6: Deterministic simulation testing

**Exit check:** Thousands of seeded schedules run, and any failure replays exactly.

## Day 1: Audit seams
- **Build:** Find every use of time, randomness, timers, network and queue in delivery code.
- **How:** Route them through interfaces. Add a lint rule against `Date.now`, `Math.random`, `setTimeout` and SQL `now()` there.
- **Test:** Lint in CI.
- **Done when:** No hidden source of randomness.

## Day 2: Fakes
- **Build:** `SimClock`, seeded random and IDs, `SimQueue`, `SimTransport` in `sim/`.
- **How:** The queue may reorder, duplicate or delay; the transport may accept then lose the reply. Keep a real PostgreSQL.
- **Test:** Unit tests of fakes.
- **Done when:** Same seed gives the same choices.

## Day 3: Scheduler
- **Build:** One controller runs relay, workers and sweeper in one process.
- **How:** Add `checkpoint(name)` calls between steps; only one actor advances at a time, chosen by the seed. Never pause while holding a lock another actor will wait for.
- **Test:** Print an event trace.
- **Done when:** Same seed gives an identical trace.

## Day 4: Faults
- **Build:** Crash an actor at any checkpoint; fail commits; lose messages.
- **How:** A crash discards that actor's memory and open transaction, then starts a new one.
- **Test:** Seeds covering each fault.
- **Done when:** All faults can occur.

## Day 5: Invariants
- **Build:** Check after every step and at the end.
- **How:** Safety: no duplicate entries, final states never change. Liveness: after faults stop, all deliveries finish within bounded simulated time.
- **Test:** Disable the sweeper: simulation must find stuck mail.
- **Done when:** The harness finds a planted bug.

## Day 6: Campaign and replay
- **Build:** `pnpm sim --runs 10000` and `--seed N`.
- **How:** Save failing seeds as regression tests.
- **Test:** Run many seeds.
- **Done when:** Failures replay exactly.

## Day 7: Document
- **Build:** `docs/simulation.md`.
- **How:** State limits: fakes are not real RabbitMQ; week 5 covers real processes.
- **Test:** Small seed set in CI.
- **Done when:** Run count and bugs recorded.
